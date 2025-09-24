# Vue3 + PDF.js 集成示例

本示例演示了如何在Vue3项目中集成和使用PDF.js库来显示和操作PDF文档。

## 目录结构

```
vue3/
├── pdf-viewer.vue           # 基础PDF查看器组件
├── enhanced-pdf-viewer.vue  # 增强版PDF查看器（支持注释）
├── app.vue                  # 主应用组件
├── index.html               # 入口HTML文件（使用模块导入）
├── simple-index.html        # 简化版入口HTML文件（推荐使用）
└── README.md                # 说明文档
```

## 安装和运行

### 1. 安装依赖

确保您已在项目根目录运行过：

```bash
npx gulp dist-install
```

### 2. 启动服务器

```bash
npx gulp server
```

### 3. 访问示例

访问以下URL查看示例：

- http://localhost:8888/examples/vue3/simple-index.html (推荐)
- http://localhost:8888/examples/vue3/

## 组件说明

### 1. 基础PDF查看器 (pdf-viewer.vue)

基础PDF查看器组件提供以下功能：
- PDF文档加载和渲染
- 页面导航（上一页/下一页）
- 缩放控制（放大/缩小）
- 页面跳转
- **滚动翻页模式** - 可以在单页视图和连续滚动视图之间切换
- **懒加载优化** - 大文件滚动时只加载可见页面附近的页面

#### 使用方法

```vue
<template>
  <pdf-viewer src="./path/to/document.pdf"></pdf-viewer>
</template>

<script>
import PdfViewer from './pdf-viewer.vue';

export default {
  components: {
    PdfViewer
  }
};
</script>
```

### 2. 增强版PDF查看器 (enhanced-pdf-viewer.vue)

增强版PDF查看器在基础功能上增加了注释支持：
- 手形工具（用于拖动页面）
- 文本选择工具
- 高亮注释工具
- 自由文本注释工具
- 注释编辑面板

#### 使用方法

```vue
<template>
  <enhanced-pdf-viewer src="./path/to/document.pdf"></enhanced-pdf-viewer>
</template>

<script>
import EnhancedPdfViewer from './enhanced-pdf-viewer.vue';

export default {
  components: {
    EnhancedPdfViewer
  }
};
</script>
```

## 滚动翻页和懒加载功能说明

### 滚动翻页功能

新的滚动翻页功能允许用户在两种视图模式之间切换：

1. **单页模式**（默认）- 一次只显示一个页面，通过按钮或输入框切换页面
2. **滚动模式** - 显示所有页面，可以通过滚动浏览所有页面

### 懒加载优化

对于大文件，我们实现了懒加载优化：

- 在滚动模式下，初始只加载前几页
- 当用户滚动时，动态检测并加载可见区域附近的页面
- 未滚动到的页面显示占位符，减少初始加载时间
- 提供页面加载状态提示（加载中/待加载）

### 使用方法

- 勾选"滚动模式"复选框启用连续滚动视图
- 在滚动模式下，仍然可以使用导航按钮或输入框跳转到特定页面
- 当在滚动视图中浏览时，当前页面编号会自动更新
- 大文件在滚动时会自动按需加载页面

## 在现有Vue3项目中集成PDF.js

### 1. 安装PDF.js

在您的Vue3项目中安装PDF.js：

```bash
npm install pdfjs-dist
```

### 2. 配置Webpack别名（可选）

如果您使用Webpack，可以在`vue.config.js`中添加别名：

```javascript
const { defineConfig } = require('@vue/cli-service');

module.exports = defineConfig({
  configureWebpack: {
    resolve: {
      alias: {
        'pdfjs-dist': 'pdfjs-dist/es5/build/pdf.js'
      }
    }
  }
});
```

### 3. 创建PDF查看器组件

创建一个类似[pdf-viewer.vue](file:///d:/work/lingma/study/pdf.js/examples/vue3/pdf-viewer.vue)的组件：

```vue
<template>
  <div class="pdf-viewer">
    <div class="toolbar">
      <button @click="prevPage" :disabled="currentPage <= 1">上一页</button>
      <span>{{ currentPage }} / {{ pageCount }}</span>
      <button @click="nextPage" :disabled="currentPage >= pageCount">下一页</button>
      <label>
        <input 
          type="checkbox" 
          v-model="scrollMode" 
        /> 滚动模式
      </label>
    </div>
    
    <div 
      class="pdf-container" 
      ref="container"
      @scroll="handleScroll"
    >
      <div class="pdf-pages-container">
        <div
          v-for="page in renderedPages"
          :key="page"
          class="pdf-page-wrapper"
        >
          <div v-if="renderedPageStatus[page] === 'loading'">
            正在加载第 {{ page }} 页...
          </div>
          <div v-else-if="renderedPageStatus[page] === 'pending'">
            第 {{ page }} 页 (滚动到附近时加载)
          </div>
          <canvas 
            v-else
            ref="canvasRefs" 
            class="pdf-canvas"
          ></canvas>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import * as pdfjsLib from 'pdfjs-dist';

// 设置worker路径
pdfjsLib.GlobalWorkerOptions.workerSrc = 'pdfjs-dist/build/pdf.worker.js';

export default {
  props: {
    src: {
      type: String,
      required: true
    }
  },
  setup(props) {
    const container = ref(null);
    const canvasRefs = ref([]);
    
    const currentPage = ref(1);
    const pageCount = ref(0);
    const scale = ref(1.0);
    const scrollMode = ref(false);
    const renderedPages = ref([]);
    const renderedPageStatus = ref({});
    
    const loadPdf = async () => {
      const loadingTask = pdfjsLib.getDocument(props.src);
      const pdf = await loadingTask.promise;
      pageCount.value = pdf.numPages;
      
      if (scrollMode.value) {
        renderedPages.value = Array.from({ length: pageCount.value }, (_, i) => i + 1);
        // 初始化页面状态
      } else {
        renderedPages.value = [currentPage.value];
      }
    };
    
    onMounted(() => {
      loadPdf();
    });
    
    return {
      container,
      canvasRefs,
      currentPage,
      pageCount,
      scale,
      scrollMode,
      renderedPages,
      renderedPageStatus
    };
  }
};
</script>
```

### 4. 使用组件

在您的应用中使用PDF查看器组件：

```vue
<template>
  <div id="app">
    <h1>我的PDF查看器</h1>
    <pdf-viewer src="/path/to/my-document.pdf" />
  </div>
</template>

<script>
import PdfViewer from './components/PdfViewer.vue';

export default {
  name: 'App',
  components: {
    PdfViewer
  }
};
</script>
```

## 注意事项

1. **Worker路径配置**：必须正确设置`pdfjsLib.GlobalWorkerOptions.workerSrc`，否则PDF解析将无法工作。

2. **CORS限制**：如果从远程服务器加载PDF，需要确保服务器支持CORS。

3. **Tree Shaking**：PDF.js库较大，建议只导入需要的功能以减小打包体积。

4. **响应式设计**：示例中的组件已经考虑了响应式设计，可以根据需要进一步调整。

5. **内存管理**：在处理大型PDF文件时，注意及时释放资源以避免内存泄漏。

6. **模块导入问题**：在浏览器环境中使用ES模块时，需要注意路径问题。建议使用我们提供的[simple-index.html](file:///d:/work/lingma/study/pdf.js/examples/vue3/simple-index.html)作为参考。

## 进一步优化

1. **虚拟滚动**：对于超多页PDF文档，可以实现虚拟滚动以进一步提高性能。

2. **搜索功能**：添加文档内文本搜索功能。

3. **注释持久化**：将注释数据保存到服务器或本地存储。

4. **移动端适配**：增加对触摸操作的支持。

通过这些示例，您可以快速在Vue3项目中集成PDF.js，并根据需要扩展功能。