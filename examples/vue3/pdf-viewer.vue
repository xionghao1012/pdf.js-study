<template>
  <div class="pdf-viewer">
    <div class="toolbar">
      <button @click="prevPage" :disabled="currentPage <= 1">上一页</button>
      <span>{{ currentPage }} / {{ pageCount }}</span>
      <button @click="nextPage" :disabled="currentPage >= pageCount">下一页</button>
      <input 
        type="number" 
        v-model.number="currentPage" 
        min="1" 
        :max="pageCount"
        @change="goToPage"
      />
      <button @click="zoomIn">放大</button>
      <button @click="zoomOut">缩小</button>
      <span>缩放: {{ Math.round(scale * 100) }}%</span>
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
      <div 
        class="pdf-pages-container" 
        ref="pagesContainer"
      >
        <div
          v-for="page in renderedPages"
          :key="page"
          class="pdf-page-wrapper"
          :ref="el => { if (el) pageRefs[page] = el; }"
        >
          <div v-if="getPageStatus(page) === 'loading'" class="loading-placeholder">
            正在加载第 {{ page }} 页...
          </div>
          <div v-else-if="getPageStatus(page) === 'pending'" class="pending-placeholder">
            第 {{ page }} 页 (滚动到附近时加载)
          </div>
          <canvas 
            v-else
            :data-page="page"
            class="pdf-canvas"
          ></canvas>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, watch, nextTick } from 'vue';

export default {
  name: 'PdfViewer',
  props: {
    src: {
      type: String,
      required: true
    }
  },
  setup(props) {
    const container = ref(null);
    const pagesContainer = ref(null);
    const pageRefs = {};
    
    const pdfDoc = ref(null);
    const currentPage = ref(1);
    const pageCount = ref(0);
    const scale = ref(1.0);
    const scrollMode = ref(false);
    const renderedPages = ref([]);
    const renderedPageStatus = ref({}); // 页面渲染状态: 'pending', 'loading', 'rendered'
    
    let currentPdf = null;
    let isScrolling = false;
    let scrollTimeout = null;
    let visiblePageMargin = 3; // 预加载页面数量
    
    // 获取页面状态的计算方法
    const getPageStatus = (pageNum) => {
      return renderedPageStatus.value[pageNum] || 'pending';
    };
    
    // 加载PDF文档
    const loadPdf = async () => {
      try {
        // 使用本地构建的PDF.js版本
        const pdfjsLib = await import('../../build/generic/build/pdf.mjs');
        
        // 设置PDF.js worker路径
        pdfjsLib.GlobalWorkerOptions.workerSrc = '../../build/generic/build/pdf.worker.mjs';
        
        const loadingTask = pdfjsLib.getDocument(props.src);
        currentPdf = await loadingTask.promise;
        pdfDoc.value = currentPdf;
        pageCount.value = currentPdf.numPages;
        
        // 初始化渲染页面
        await initializePages();
      } catch (error) {
        console.error('加载PDF失败:', error);
      }
    };
    
    // 初始化页面
    const initializePages = async () => {
      if (scrollMode.value) {
        // 滚动模式下初始化所有页面为待加载状态
        renderedPages.value = Array.from({ length: pageCount.value }, (_, i) => i + 1);
        const status = {};
        for (let i = 1; i <= pageCount.value; i++) {
          // 初始只加载前几页
          status[i] = i <= Math.min(5, pageCount.value) ? 'loading' : 'pending';
        }
        renderedPageStatus.value = status;
        
        await nextTick();
        
        // 加载初始页面
        for (let i = 1; i <= Math.min(5, pageCount.value); i++) {
          await renderPage(i);
        }
      } else {
        // 单页模式下只渲染当前页面
        renderedPages.value = [currentPage.value];
        const status = { ...renderedPageStatus.value };
        status[currentPage.value] = 'loading';
        renderedPageStatus.value = status;
        await nextTick();
        await renderPage(currentPage.value);
      }
    };
    
    // 渲染指定页面
    const renderPage = async (pageNum) => {
      if (!currentPdf) return;
      
      // 更新状态为加载中
      const status = { ...renderedPageStatus.value };
      status[pageNum] = 'loading';
      renderedPageStatus.value = status;
      
      try {
        const page = await currentPdf.getPage(pageNum);
        const viewport = page.getViewport({ scale: scale.value });
        
        // 等待DOM更新后再获取canvas
        await nextTick();
        
        // 通过data属性查找canvas元素
        let canvasElement = null;
        if (container.value) {
          canvasElement = container.value.querySelector(`canvas[data-page="${pageNum}"]`);
        }
        
        if (!canvasElement) {
          console.warn('Canvas element not found for page:', pageNum);
          // 更新状态为待加载，以便稍后重试
          const status = { ...renderedPageStatus.value };
          status[pageNum] = 'pending';
          renderedPageStatus.value = status;
          return;
        }
        
        const context = canvasElement.getContext('2d');
        
        canvasElement.height = viewport.height;
        canvasElement.width = viewport.width;
        
        // 渲染页面
        const renderContext = {
          canvasContext: context,
          viewport: viewport
        };
        
        const renderTask = page.render(renderContext);
        await renderTask.promise;
        
        // 更新状态为已渲染
        const status = { ...renderedPageStatus.value };
        status[pageNum] = 'rendered';
        renderedPageStatus.value = status;
      } catch (error) {
        console.error('渲染页面 ' + pageNum + ' 失败:', error);
        // 渲染失败，更新状态
        const status = { ...renderedPageStatus.value };
        status[pageNum] = 'pending';
        renderedPageStatus.value = status;
      }
    };
    
    // 上一页
    const prevPage = () => {
      if (currentPage.value <= 1) return;
      currentPage.value--;
    };
    
    // 下一页
    const nextPage = () => {
      if (currentPage.value >= pageCount.value) return;
      currentPage.value++;
    };
    
    // 跳转到指定页面
    const goToPage = () => {
      if (currentPage.value < 1) currentPage.value = 1;
      if (currentPage.value > pageCount.value) currentPage.value = pageCount.value;
    };
    
    // 放大
    const zoomIn = () => {
      scale.value *= 1.1;
    };
    
    // 缩小
    const zoomOut = () => {
      if (scale.value > 0.2) {
        scale.value *= 0.9;
      }
    };
    
    // 处理滚动事件
    const handleScroll = () => {
      if (!scrollMode.value || !container.value) return;
      
      // 清除之前的定时器
      if (scrollTimeout) {
        clearTimeout(scrollTimeout);
      }
      
      // 设置新的定时器
      scrollTimeout = setTimeout(() => {
        updateCurrentPageOnScroll();
        loadVisiblePages();
      }, 100);
    };
    
    // 根据滚动位置更新当前页面
    const updateCurrentPageOnScroll = () => {
      if (!container.value || !pageRefs) return;
      
      const containerRect = container.value.getBoundingClientRect();
      const scrollTop = container.value.scrollTop;
      
      // 查找当前可见的页面
      for (let i = 1; i <= pageCount.value; i++) {
        const pageElement = pageRefs[i];
        if (pageElement) {
          const pageRect = pageElement.getBoundingClientRect();
          const pageTop = pageRect.top - containerRect.top + scrollTop;
          const pageBottom = pageTop + pageRect.height;
          
          // 如果页面在视口中，则设置为当前页面
          if (scrollTop >= pageTop - containerRect.height / 2 && 
              scrollTop < pageBottom - containerRect.height / 2) {
            currentPage.value = i;
            break;
          }
        }
      }
    };
    
    // 加载可见页面
    const loadVisiblePages = async () => {
      if (!scrollMode.value || !container.value || !pageRefs) return;
      
      const containerRect = container.value.getBoundingClientRect();
      const scrollTop = container.value.scrollTop;
      const containerHeight = containerRect.height;
      
      // 确定需要加载的页面范围
      const visibleStart = scrollTop;
      const visibleEnd = scrollTop + containerHeight;
      
      // 扩大加载范围
      const loadStart = Math.max(0, visibleStart - containerHeight * visiblePageMargin);
      const loadEnd = visibleEnd + containerHeight * visiblePageMargin;
      
      // 查找需要加载的页面
      const pagesToLoad = [];
      for (let i = 1; i <= pageCount.value; i++) {
        const pageElement = pageRefs[i];
        if (pageElement) {
          const pageRect = pageElement.getBoundingClientRect();
          const pageTop = pageRect.top - containerRect.top + scrollTop;
          const pageBottom = pageTop + pageRect.height;
          
          // 检查页面是否在加载范围内
          if (pageBottom >= loadStart && pageTop <= loadEnd) {
            // 如果页面处于待加载状态，则加入加载队列
            if (renderedPageStatus.value[i] === 'pending') {
              pagesToLoad.push(i);
            }
          }
        }
      }
      
      // 更新待加载页面状态为加载中
      if (pagesToLoad.length > 0) {
        const status = { ...renderedPageStatus.value };
        pagesToLoad.forEach(pageNum => {
          status[pageNum] = 'loading';
        });
        renderedPageStatus.value = status;
        
        // 触发页面加载
        await nextTick();
        for (const pageNum of pagesToLoad) {
          await renderPage(pageNum);
        }
      }
    };
    
    // 滚动到指定页面
    const scrollToPage = (pageNum) => {
      if (!scrollMode.value || !pageRefs[pageNum]) return;
      
      isScrolling = true;
      const pageElement = pageRefs[pageNum];
      const containerElement = container.value;
      
      if (pageElement && containerElement) {
        const offsetTop = pageElement.offsetTop;
        containerElement.scrollTo({
          top: offsetTop,
          behavior: 'smooth'
        });
      }
      
      // 重置滚动标志
      setTimeout(() => {
        isScrolling = false;
      }, 1000);
    };
    
    // 监听页面变化
    watch(currentPage, async (newPage, oldPage) => {
      if (scrollMode.value) {
        // 滚动模式下滚动到页面
        scrollToPage(newPage);
      } else {
        // 单页模式下重新渲染页面
        if (newPage !== oldPage) {
          renderedPages.value = [newPage];
          const status = { ...renderedPageStatus.value };
          status[newPage] = 'loading';
          renderedPageStatus.value = status;
          await nextTick();
          await renderPage(newPage);
        }
      }
    });
    
    // 监听缩放变化
    watch(scale, async () => {
      // 重新渲染所有已渲染的页面
      for (const pageNum in renderedPageStatus.value) {
        if (renderedPageStatus.value[pageNum] === 'rendered') {
          await renderPage(parseInt(pageNum));
        }
      }
    });
    
    // 监听PDF源变化
    watch(() => props.src, async () => {
      await loadPdf();
    });
    
    // 监听滚动模式变化
    watch(scrollMode, async (newMode) => {
      if (newMode) {
        // 切换到滚动模式
        renderedPages.value = Array.from({ length: pageCount.value }, (_, i) => i + 1);
        const status = {};
        for (let i = 1; i <= pageCount.value; i++) {
          // 初始只加载前几页
          status[i] = i <= Math.min(5, pageCount.value) ? 'loading' : 'pending';
        }
        renderedPageStatus.value = status;
        
        await nextTick();
        
        // 加载初始页面
        for (let i = 1; i <= Math.min(5, pageCount.value); i++) {
          await renderPage(i);
        }
      } else {
        // 切换到单页模式
        renderedPages.value = [currentPage.value];
        const status = { ...renderedPageStatus.value };
        status[currentPage.value] = 'loading';
        renderedPageStatus.value = status;
        await nextTick();
        await renderPage(currentPage.value);
      }
    });
    
    onMounted(async () => {
      await loadPdf();
    });
    
    return {
      container,
      pagesContainer,
      currentPage,
      pageCount,
      scale,
      scrollMode,
      renderedPages,
      renderedPageStatus,
      getPageStatus, // 暴露getPageStatus方法
      prevPage,
      nextPage,
      goToPage,
      zoomIn,
      zoomOut,
      handleScroll,
      Math
    };
  }
};
</script>

<style scoped>
.pdf-viewer {
  display: flex;
  flex-direction: column;
  height: 100%;
}

.toolbar {
  padding: 10px;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.toolbar button {
  padding: 5px 10px;
  cursor: pointer;
}

.toolbar button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.toolbar input[type="number"] {
  width: 60px;
  padding: 3px;
}

.toolbar label {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-left: 10px;
  user-select: none;
}

.pdf-container {
  flex: 1;
  overflow: auto;
  padding: 10px;
  background-color: #e9ecef;
}

.pdf-pages-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.pdf-page-wrapper {
  display: flex;
  justify-content: center;
  width: 100%;
}

.pdf-canvas {
  border: 1px solid #ccc;
  box-shadow: 0 0 5px rgba(0,0,0,0.1);
  background-color: white;
}

.loading-placeholder, .pending-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  min-height: 100px;
  background-color: #f8f9fa;
  border: 1px dashed #ccc;
  color: #666;
}

.loading-placeholder {
  background-color: #e9ecef;
}
</style>