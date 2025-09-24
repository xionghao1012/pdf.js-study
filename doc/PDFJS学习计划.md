# PDF.js 学习计划

## 第一阶段：基础知识学习 (3-5天)

### 1. 了解PDF.js项目结构
PDF.js项目包含以下几个主要部分：
- `src/` - 核心源代码
- `web/` - 官方viewer实现
- `examples/` - 各种使用示例
- `test/` - 测试文件

### 2. 学习基本概念
- PDF文件格式基础
- HTML5 Canvas渲染原理
- Web Workers的使用
- PDF.js的架构设计

### 3. 运行官方示例
```bash
npm install
npx gulp server
```
访问 http://localhost:8888/web/viewer.html 查看官方PDF查看器

## 第二阶段：核心功能学习 (5-7天)

### 1. PDF渲染机制
- 学习 [src/pdf.js](file:///d:/work/lingma/study/pdf.js/src/pdf.js) 入口文件
- 理解 [getDocument](file:///d:/work/lingma/study/pdf.js/src/display/api.js#L315-L557) API的使用
- 掌握 [PDFPageProxy](file:///d:/work/lingma/study/pdf.js/src/display/api.js#L1333-L1724) 对象的渲染方法
- 学习文本层和注释层的渲染

### 2. 查看examples目录中的示例
重点关注：
- [examples/components/](file:///d:/work/lingma/study/pdf.js/examples/components/) - 组件使用示例
- [examples/learning/](file:///d:/work/lingma/study/pdf.js/examples/learning/) - 基础学习示例

### 3. 学习viewer.html和viewer.js
- 查看 [web/viewer.html](file:///d:/work/lingma/study/pdf.js/web/viewer.html) 结构
- 理解 [web/viewer.js](file:///d:/work/lingma/study/pdf.js/web/viewer.js) 初始化过程
- 学习 [web/app.js](file:///d:/work/lingma/study/pdf.js/web/app.js) 中的PDFViewerApplication实现

## 第三阶段：标注功能学习 (7-10天)

### 1. 注释编辑器架构
PDF.js中的注释编辑功能主要在 [src/display/editor/](file:///d:/work/lingma/study/pdf.js/src/display/editor/) 目录中实现：
- [tools.js](file:///d:/work/lingma/study/pdf.js/src/display/editor/tools.js) - 核心管理工具
- [highlight.js](file:///d:/work/lingma/study/pdf.js/src/display/editor/highlight.js) - 高亮标注功能
- [freetext.js](file:///d:/work/lingma/study/pdf.js/src/display/editor/freetext.js) - 自由文本注释
- [ink.js](file:///d:/work/lingma/study/pdf.js/src/display/editor/ink.js) - 手写注释

### 2. 标注功能实现原理
- 学习 [AnnotationEditorUIManager](file:///d:/work/lingma/study/pdf.js/src/display/editor/tools.js#L326-L1251) 类
- 理解 [HighlightEditor](file:///d:/work/lingma/study/pdf.js/src/display/editor/highlight.js#L38-L1100) 类的实现
- 掌握 [AnnotationEditorLayer](file:///d:/work/lingma/study/pdf.js/src/display/editor/annotation_editor_layer.js#L23-L851) 的工作原理

### 3. 实践练习
- 尝试添加自定义注释类型
- 学习如何保存和加载注释数据
- 理解注释的序列化和反序列化

## 第四阶段：系统开发 (10-14天)

### 1. 搭建基础预览系统
- 使用pdfjs-dist包构建基本PDF查看器
- 实现基本的导航功能（上一页/下一页、缩放等）
- 添加搜索功能

### 2. 实现标注功能
- 集成PDF.js的注释编辑器
- 实现高亮、自由文本、手写等标注功能
- 开发标注数据的保存和加载机制

### 3. 优化和完善
- 性能优化
- 用户界面改进
- 移动端适配
- 错误处理和边界情况处理

## 学习资源推荐

1. 官方文档和示例：https://mozilla.github.io/pdf.js/
2. API文档：https://mozilla.github.io/pdf.js/api/draft/
3. GitHub仓库：https://github.com/mozilla/pdf.js
4. 在线演示：https://mozilla.github.io/pdf.js/web/viewer.html

## 学习建议

1. **动手实践**：每个阶段都要编写代码进行实践，不要只看不练
2. **循序渐进**：按照计划逐步深入，不要急于求成
3. **参考示例**：多查看官方提供的examples目录中的代码
4. **查阅源码**：遇到问题时直接查看PDF.js源码，理解其实现原理
5. **社区交流**：可以加入相关社区或论坛，与其他开发者交流经验

完成这个学习计划后，您将能够熟练使用PDF.js构建具备PDF在线预览和文档标注功能的系统。整个学习过程预计需要4-6周时间，具体时间取决于您的编程基础和投入时间。