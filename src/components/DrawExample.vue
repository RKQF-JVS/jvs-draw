<template>
  <div class="whiteboard-container">
    <div class="header">
      <h2>JVS-Draw 示例</h2>
      <div class="actions">
        <el-button type="primary" @click="handleGetData">控制台打印数据</el-button>
        <el-button type="success" @click="handleClearData">清空画布</el-button>
        <el-button type="warning" @click="handleToggleEdit">{{ editable ? '只读模式' : '编辑模式' }}</el-button>
      </div>
    </div>
    <div class="draw-wrapper">
      <JvsDraw ref="drawRef" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { JvsDraw } from 'jvs-draw';
import { ElMessage } from 'element-plus';

const drawRef = ref();
const editable = ref(true);

// 获取画布数据
const handleGetData = () => {
  if (drawRef.value) {
    const data = drawRef.value.getCanvasData();
    console.log("当前画布数据:", data);
    ElMessage.success('已获取画布数据，见控制台');
  }
};

// 清空画板
const handleClearData = () => {
  if (drawRef.value) {
    drawRef.value.setCanvasData({ elements: [], appState: {} });
    ElMessage.info('画布已清空');
  }
};

// 切换编辑模式
const handleToggleEdit = () => {
  editable.value = !editable.value;
  if (drawRef.value) {
    drawRef.value.setConfig({
      editable: editable.value
    });
    ElMessage.info(`已切换至 ${editable.value ? '编辑' : '只读'} 模式`);
  }
};

onMounted(() => {
  if (drawRef.value) {
    // 默认开启图片上传
    drawRef.value.setConfig({
      enableImageUpload: true,
      uploadImageFn: async (file: File) => {
        return URL.createObjectURL(file);
      }
    });
  }
});
</script>

<style scoped>
.whiteboard-container {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.header {
  padding: 10px 20px;
  background-color: #f5f7fa;
  border-bottom: 1px solid #dcdfe6;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 10;
}

.header h2 {
  margin: 0;
  font-size: 18px;
  color: #303133;
}

.draw-wrapper {
  flex: 1;
  position: relative;
  overflow: hidden;
  height: 0; /* Important in flex-column for filling remaining space correctly in some browsers */
}

.draw-wrapper > * {
  height: 100%;
  width: 100%;
}

.actions {
  display: flex;
  gap: 10px;
}
</style>
