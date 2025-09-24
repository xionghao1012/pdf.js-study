<template>
  <div id="app">
    <h1>PDF.js Vue3 集成示例</h1>
    
    <div class="pdf-controls">
      <label for="pdf-url">PDF文件URL:</label>
      <input 
        id="pdf-url" 
        v-model="pdfUrl" 
        placeholder="输入PDF文件路径"
        style="width: 300px; margin-right: 10px;"
      />
      <button @click="loadPdf">加载PDF</button>
    </div>
    
    <div v-if="loading" class="loading">
      正在加载PDF...
    </div>
    
    <div v-else-if="error" class="error">
      错误: {{ error }}
    </div>
    
    <pdf-viewer 
      v-else-if="pdfUrl" 
      :src="pdfUrl"
      style="height: 80vh; border: 1px solid #ccc; margin-top: 20px;"
    ></pdf-viewer>
    
    <div v-else class="instructions">
      <p>请输入PDF文件的URL并点击"加载PDF"按钮</p>
      <p>示例PDF文件: ./helloworld.pdf</p>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue';
import PdfViewer from './pdf-viewer.vue';

export default {
  name: 'App',
  components: {
    PdfViewer
  },
  setup() {
    const pdfUrl = ref('./helloworld.pdf');
    const loading = ref(false);
    const error = ref(null);
    
    const loadPdf = () => {
      // 重置状态
      loading.value = true;
      error.value = null;
      
      // 模拟加载过程
      setTimeout(() => {
        loading.value = false;
      }, 500);
    };
    
    return {
      pdfUrl,
      loading,
      error,
      loadPdf
    };
  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.pdf-controls {
  margin-bottom: 20px;
  padding: 15px;
  background-color: #f5f5f5;
  border-radius: 4px;
}

.pdf-controls input {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.pdf-controls button {
  padding: 8px 16px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.pdf-controls button:hover {
  background-color: #359c6d;
}

.loading, .error, .instructions {
  text-align: center;
  padding: 40px;
  font-size: 18px;
}

.loading {
  color: #666;
}

.error {
  color: #e74c3c;
  background-color: #fdf2f2;
  border: 1px solid #f5c6cb;
  border-radius: 4px;
}

.instructions {
  color: #666;
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 4px;
}
</style>