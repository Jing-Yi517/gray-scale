<script setup>
import { ref, onMounted, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { Plus } from '@element-plus/icons-vue'

const imageUrl = ref('') // 上传图片预览
const canvasRef = ref(null)
let context = null
const grayModel = ref('default') // 灰度算法模式切换

let originalImageData = null // 保存原始画布像素数据

onMounted(() => {
  const canvas = canvasRef.value
  context = canvas.getContext('2d') // 获取canvas上下文
})

// 上传图片本地预览并绘制到 canvas，同时保存原始像素
const handleAvatarChange = (uploadFile) => {
  const url = URL.createObjectURL(uploadFile.raw)
  imageUrl.value = url

  const img = new Image()
  img.src = url
  img.onload = () => {
    context.clearRect(0, 0, 350, 350)
    context.drawImage(img, 0, 0, 350, 350)
    // 保存原始像素数据
    originalImageData = context.getImageData(0, 0, 350, 350)
  }
}

// 上传前校验： 必须是图片，大小不超过2MB
const beforeAvatarUpload = (rawFile) => {
  if (!rawFile.type.startsWith('image/')) {
    ElMessage.error('Uploaded file must be an image!')
    return false
  } else if (rawFile.size / 1024 / 1024 > 2) {
    ElMessage.error('Image size cannot exceed 2MB!')
    return false
  }
  return true
}

// 灰度转换
const grayScaleTrans = () => {
  if (!originalImageData) {
    ElMessage.warning('请先上传图片')
    return
  }

  // 克隆原始数据，避免覆盖原图
  const width = originalImageData.width
  const height = originalImageData.height
  const imageData = context.createImageData(width, height)
  imageData.data.set(originalImageData.data)
  const data = imageData.data

  for (let i = 0; i < data.length; i += 4) {
    const r = data[i]
    const g = data[i + 1]
    const b = data[i + 2]
    let gray = 0

    switch (grayModel.value) {
      case 'average': // 平均值算法
        gray = (r + g + b) / 3
        break
      case 'max': // 最大值算法
        gray = Math.max(r, g, b)
        break
      case 'min': // 最小值算法
        gray = Math.min(r, g, b)
        break
      default: // 加权平均算法
        gray = r * 0.299 + g * 0.587 + b * 0.114
    }

    data[i] = data[i + 1] = data[i + 2] = gray
  }

  context.putImageData(imageData, 0, 0)
}

// 切换灰度模式时，恢复原图
watch(grayModel, () => {
  if (!originalImageData) return
  context.clearRect(0, 0, 350, 350)
  context.putImageData(originalImageData, 0, 0)
})
</script>

<template>
  <div style="text-align: center">
    <h2>灰度图像转换</h2>
    <h4>请先点击下面上传图片，选择灰度算法模式后，点击开始转换即可</h4>
  </div>
  <el-row>
    <el-col :span="16" :offset="4" style="display: flex; justify-content: space-around">
      <el-upload
        class="avatar-uploader"
        action=""
        :auto-upload="false"
        :show-file-list="false"
        :before-upload="beforeAvatarUpload"
        :on-change="handleAvatarChange"
      >
        <img v-if="imageUrl" :src="imageUrl" class="avatar" />
        <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
      </el-upload>
      <canvas id="canvas" width="350" height="350" ref="canvasRef"></canvas>
    </el-col>
  </el-row>
  <el-row style="margin-top: 16px">
    <el-col :span="6" :offset="9" style="display: flex; gap: 10px; align-items: center">
      <el-button type="primary" @click="grayScaleTrans">灰度图转换</el-button>
      <el-select v-model="grayModel" placeholder="请选择灰度算法" style="width: 180px">
        <el-option value="default" label="加权平均算法" />
        <el-option value="average" label="平均值算法" />
        <el-option value="max" label="最大值算法" />
        <el-option value="min" label="最小值算法" />
      </el-select>
    </el-col>
  </el-row>
</template>

<style scoped>
.avatar-uploader {
  width: 350px;
  height: 350px;
  border: 1px solid #000;
}
.avatar-uploader .el-upload {
  border: 1px dashed var(--el-border-color);
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: var(--el-transition-duration-fast);
}
.avatar-uploader .el-upload:hover {
  border-color: var(--el-color-primary);
}
.el-icon.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 350px;
  height: 350px;
  text-align: center;
}
</style>
