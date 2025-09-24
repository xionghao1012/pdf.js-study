<template>
  <div class="enhanced-pdf-viewer">
    <div class="toolbar">
      <button 
        @click="setEditMode('hand')" 
        :class="{ active: editMode === 'hand' }"
      >
        手形工具
      </button>
      <button 
        @click="setEditMode('text')" 
        :class="{ active: editMode === 'text' }"
      >
        文本选择
      </button>
      <button 
        @click="setEditMode('highlight')" 
        :class="{ active: editMode === 'highlight' }"
      >
        高亮工具
      </button>
      <button 
        @click="setEditMode('freetext')" 
        :class="{ active: editMode === 'freetext' }"
      >
        文本注释
      </button>
      
      <div class="spacer"></div>
      
      <button @click="prevPage" :disabled="currentPage <= 1">上一页</button>
      <span>{{ currentPage }} / {{ pageCount }}</span>
      <button @click="nextPage" :disabled="currentPage >= pageCount">下一页</button>
      
      <div class="spacer"></div>
      
      <button @click="zoomOut">-</button>
      <span>{{ Math.round(scale * 100) }}%</span>
      <button @click="zoomIn">+</button>
      
      <button @click="resetView">重置视图</button>
    </div>
    
    <div 
      class="pdf-container" 
      ref="container"
      @mousedown="handleMouseDown"
      @mousemove="handleMouseMove"
      @mouseup="handleMouseUp"
    >
      <canvas 
        ref="canvas" 
        class="pdf-canvas"
        @click="handleCanvasClick"
      ></canvas>
      
      <!-- 注释层 -->
      <div 
        ref="annotationsLayer" 
        class="annotations-layer"
        :style="{ transform: `scale(${scale})`, transformOrigin: 'top left' }"
      >
        <div
          v-for="annotation in annotations"
          :key="annotation.id"
          :class="['annotation', annotation.type]"
          :style="getAnnotationStyle(annotation)"
          @click="selectAnnotation(annotation)"
        >
          <div v-if="annotation.type === 'highlight'" class="highlight-content">
            <!-- 高亮注释 -->
          </div>
          <div v-else-if="annotation.type === 'freetext'" class="freetext-content">
            {{ annotation.content }}
          </div>
        </div>
      </div>
    </div>
    
    <!-- 注释编辑面板 -->
    <div v-if="selectedAnnotation" class="annotation-panel">
      <h3>注释属性</h3>
      <div v-if="selectedAnnotation.type === 'freetext'">
        <label>文本内容:</label>
        <textarea v-model="selectedAnnotation.content"></textarea>
      </div>
      <div>
        <label>颜色:</label>
        <input type="color" v-model="selectedAnnotation.color" />
      </div>
      <button @click="deleteAnnotation">删除注释</button>
      <button @click="deselectAnnotation">关闭</button>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, watch, reactive } from 'vue';

export default {
  name: 'EnhancedPdfViewer',
  props: {
    src: {
      type: String,
      required: true
    }
  },
  setup(props) {
    // DOM 引用
    const container = ref(null);
    const canvas = ref(null);
    const annotationsLayer = ref(null);
    
    // 状态管理
    const pdfDoc = ref(null);
    const currentPage = ref(1);
    const pageCount = ref(0);
    const scale = ref(1.0);
    const editMode = ref('hand'); // hand, text, highlight, freetext
    const loading = ref(false);
    const error = ref(null);
    
    // 注释相关
    const annotations = ref([]);
    const selectedAnnotation = ref(null);
    const isDrawing = ref(false);
    const startPoint = reactive({ x: 0, y: 0 });
    const currentPoint = reactive({ x: 0, y: 0 });
    
    let currentPdf = null;
    let renderTask = null;
    
    // 加载PDF文档
    const loadPdf = async () => {
      if (!props.src) return;
      
      loading.value = true;
      error.value = null;
      
      try {
        // 动态导入PDF.js
        const pdfjsLib = await import('pdfjs-dist');
        pdfjsLib.GlobalWorkerOptions.workerSrc = '../../node_modules/pdfjs-dist/build/pdf.worker.mjs';
        
        const loadingTask = pdfjsLib.getDocument(props.src);
        currentPdf = await loadingTask.promise;
        pdfDoc.value = currentPdf;
        pageCount.value = currentPdf.numPages;
        
        await renderPage(currentPage.value);
      } catch (err) {
        error.value = err.message;
        console.error('加载PDF失败:', err);
      } finally {
        loading.value = false;
      }
    };
    
    // 渲染指定页面
    const renderPage = async (pageNum) => {
      if (!currentPdf || renderTask) {
        // 如果有正在进行的渲染任务，取消它
        if (renderTask && renderTask.cancel) {
          try {
            await renderTask.cancel();
          } catch (e) {
            // 忽略取消错误
          }
        }
      }
      
      try {
        const page = await currentPdf.getPage(pageNum);
        const viewport = page.getViewport({ scale: scale.value });
        
        const canvasElement = canvas.value;
        const context = canvasElement.getContext('2d');
        
        // 设置canvas尺寸
        canvasElement.height = viewport.height;
        canvasElement.width = viewport.width;
        
        // 设置容器尺寸
        if (container.value) {
          container.value.style.height = `${viewport.height * scale.value}px`;
          container.value.style.width = `${viewport.width * scale.value}px`;
        }
        
        // 渲染页面
        const renderContext = {
          canvasContext: context,
          viewport: viewport
        };
        
        renderTask = page.render(renderContext);
        await renderTask.promise;
        renderTask = null;
      } catch (err) {
        if (err.name !== 'RenderingCancelledException') {
          console.error('渲染页面失败:', err);
        }
      }
    };
    
    // 页面导航
    const prevPage = () => {
      if (currentPage.value <= 1) return;
      currentPage.value--;
    };
    
    const nextPage = () => {
      if (currentPage.value >= pageCount.value) return;
      currentPage.value++;
    };
    
    const goToPage = (pageNum) => {
      if (pageNum >= 1 && pageNum <= pageCount.value) {
        currentPage.value = pageNum;
      }
    };
    
    // 缩放控制
    const zoomIn = () => {
      scale.value = Math.min(scale.value * 1.2, 3);
    };
    
    const zoomOut = () => {
      scale.value = Math.max(scale.value / 1.2, 0.3);
    };
    
    const resetView = () => {
      scale.value = 1.0;
      currentPage.value = 1;
    };
    
    // 编辑模式
    const setEditMode = (mode) => {
      editMode.value = mode;
      selectedAnnotation.value = null;
    };
    
    // 鼠标事件处理
    const handleMouseDown = (e) => {
      if (editMode.value === 'hand') return;
      
      const rect = canvas.value.getBoundingClientRect();
      startPoint.x = (e.clientX - rect.left) / scale.value;
      startPoint.y = (e.clientY - rect.top) / scale.value;
      
      if (editMode.value === 'highlight' || editMode.value === 'freetext') {
        isDrawing.value = true;
      }
    };
    
    const handleMouseMove = (e) => {
      if (!isDrawing.value) return;
      
      const rect = canvas.value.getBoundingClientRect();
      currentPoint.x = (e.clientX - rect.left) / scale.value;
      currentPoint.y = (e.clientY - rect.top) / scale.value;
    };
    
    const handleMouseUp = () => {
      if (!isDrawing.value) return;
      
      isDrawing.value = false;
      
      if (editMode.value === 'highlight') {
        createHighlightAnnotation();
      } else if (editMode.value === 'freetext') {
        createFreeTextAnnotation();
      }
    };
    
    const handleCanvasClick = (e) => {
      if (editMode.value !== 'text') {
        selectedAnnotation.value = null;
      }
    };
    
    // 注释操作
    const createHighlightAnnotation = () => {
      const id = `highlight_${Date.now()}`;
      const annotation = {
        id,
        type: 'highlight',
        page: currentPage.value,
        x: Math.min(startPoint.x, currentPoint.x),
        y: Math.min(startPoint.y, currentPoint.y),
        width: Math.abs(currentPoint.x - startPoint.x),
        height: Math.abs(currentPoint.y - startPoint.y),
        color: '#ffff00',
        opacity: 0.5
      };
      
      annotations.value.push(annotation);
    };
    
    const createFreeTextAnnotation = () => {
      const id = `freetext_${Date.now()}`;
      const annotation = {
        id,
        type: 'freetext',
        page: currentPage.value,
        x: startPoint.x,
        y: startPoint.y,
        width: 120,
        height: 40,
        color: '#ffffff',
        borderColor: '#000000',
        content: '双击编辑文本',
        fontSize: 12
      };
      
      annotations.value.push(annotation);
    };
    
    const selectAnnotation = (annotation) => {
      if (editMode.value === 'hand') return;
      selectedAnnotation.value = annotation;
    };
    
    const deselectAnnotation = () => {
      selectedAnnotation.value = null;
    };
    
    const deleteAnnotation = () => {
      if (selectedAnnotation.value) {
        annotations.value = annotations.value.filter(
          ann => ann.id !== selectedAnnotation.value.id
        );
        selectedAnnotation.value = null;
      }
    };
    
    const getAnnotationStyle = (annotation) => {
      if (annotation.page !== currentPage.value) {
        return { display: 'none' };
      }
      
      const style = {
        position: 'absolute',
        left: `${annotation.x}px`,
        top: `${annotation.y}px`,
        width: `${annotation.width}px`,
        height: `${annotation.height}px`
      };
      
      if (annotation.type === 'highlight') {
        style.backgroundColor = annotation.color;
        style.opacity = annotation.opacity;
      } else if (annotation.type === 'freetext') {
        style.backgroundColor = annotation.color;
        style.border = `1px solid ${annotation.borderColor}`;
        style.display = 'flex';
        style.alignItems = 'center';
        style.justifyContent = 'center';
        style.fontSize = `${annotation.fontSize}px`;
        style.padding = '5px';
        style.wordBreak = 'break-all';
      }
      
      return style;
    };
    
    // 监听器
    watch(currentPage, async (newPage) => {
      await renderPage(newPage);
    });
    
    watch(scale, async () => {
      await renderPage(currentPage.value);
    });
    
    watch(() => props.src, async (newSrc) => {
      if (newSrc) {
        await loadPdf();
      }
    });
    
    onMounted(async () => {
      await loadPdf();
    });
    
    return {
      // DOM 引用
      container,
      canvas,
      annotationsLayer,
      
      // 状态
      currentPage,
      pageCount,
      scale,
      editMode,
      loading,
      error,
      
      // 注释
      annotations,
      selectedAnnotation,
      
      // 方法
      prevPage,
      nextPage,
      goToPage,
      zoomIn,
      zoomOut,
      resetView,
      setEditMode,
      handleMouseDown,
      handleMouseMove,
      handleMouseUp,
      handleCanvasClick,
      selectAnnotation,
      deselectAnnotation,
      deleteAnnotation,
      getAnnotationStyle,
      
      // 工具
      Math
    };
  }
};
</script>

<style scoped>
.enhanced-pdf-viewer {
  display: flex;
  flex-direction: column;
  height: 100%;
  border: 1px solid #ddd;
  font-family: Arial, sans-serif;
}

.toolbar {
  display: flex;
  align-items: center;
  padding: 10px;
  background-color: #f8f9fa;
  border-bottom: 1px solid #ddd;
  gap: 10px;
  flex-wrap: wrap;
}

.toolbar button {
  padding: 6px 12px;
  border: 1px solid #ddd;
  background-color: white;
  cursor: pointer;
  border-radius: 4px;
  font-size: 14px;
}

.toolbar button:hover {
  background-color: #e9ecef;
}

.toolbar button.active {
  background-color: #007bff;
  color: white;
  border-color: #007bff;
}

.toolbar button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.spacer {
  flex: 1;
}

.pdf-container {
  position: relative;
  overflow: auto;
  flex: 1;
  background-color: #e9ecef;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 20px;
}

.pdf-canvas {
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
  background-color: white;
}

.annotations-layer {
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
}

.annotations-layer .annotation {
  pointer-events: auto;
  cursor: pointer;
  position: absolute;
}

.annotations-layer .annotation:hover {
  outline: 1px solid #007bff;
}

.annotation-panel {
  position: absolute;
  top: 60px;
  right: 20px;
  width: 300px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 15px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  z-index: 100;
}

.annotation-panel h3 {
  margin-top: 0;
  margin-bottom: 15px;
}

.annotation-panel label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.annotation-panel textarea,
.annotation-panel input {
  width: 100%;
  margin-bottom: 10px;
  padding: 5px;
}

.annotation-panel button {
  margin-right: 5px;
  padding: 5px 10px;
  border: 1px solid #ddd;
  background-color: #f8f9fa;
  cursor: pointer;
  border-radius: 3px;
}

.annotation-panel button:hover {
  background-color: #e9ecef;
}
</style>