<template>
  <div
    class="header-item"
    :class="{ 'is-container': field.isContainer }"
    draggable="true"
    @dragstart="$emit('drag-start', $event, field, parentField)"
    @dragover.prevent="handleDragOver"
    @dragleave="handleDragLeave"
    @drop.stop="handleDrop"
    @click.stop="$emit('select-field', field)"
  >
    <el-icon><Document /></el-icon>
    <span>{{ field.label }}</span>
    <div v-if="field.isQueryField" class="query-badge">
      <el-icon><Search /></el-icon>
    </div>
    <el-button
      type="danger"
      size="small"
      @click.stop="$emit('remove-field', field, parentField)"
    >
      <el-icon><Delete /></el-icon>
    </el-button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { Document, Delete, Search } from '@element-plus/icons-vue'

const props = defineProps({
  field: {
    type: Object,
    required: true
  },
  parentField: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['drag-start', 'drop', 'select-field', 'remove-field', 'drag-over', 'drag-leave'])

const handleDragOver = (event) => {
  event.stopPropagation()
  const rect = event.currentTarget.getBoundingClientRect()
  const x = event.clientX - rect.left
  const width = rect.width
  const y = event.clientY - rect.top
  const height = rect.height
  
  let position = null
  
  if (y > height * 0.6) {
    position = 'bottom'
  } else {
    if (x < width * 0.3) {
      position = 'left'
    } else if (x > width * 0.7) {
      position = 'right'
    }
  }
  
  emit('drag-over', event, props.field, position)
}

const handleDragLeave = () => {
  emit('drag-leave', props.field)
}

const handleDrop = (event) => {
  emit('drop', event, props.field)
}
</script>

<style scoped lang="scss">
.header-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  width: 100%;
  min-width: 120px;
  min-height: 48px;
  box-sizing: border-box;
  flex-shrink: 0;

  background-color: transparent;
  border: none;
  border-radius: 0;
  cursor: move;
  position: relative;

  font-weight: 500;
  color: #303133;
  transition: all 0.3s ease;

  /* 容器表头 */
  &.is-container {
    font-weight: 600;
  }

  /* 查询角标 */
  .query-badge {
    position: absolute;
    top: 0;
    right: 0;
    width: 20px;
    height: 20px;
    background-color: #faad14;
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    cursor: help;
    z-index: 10;

    .el-icon {
      font-size: 12px;
    }
  }

  /* Element Plus 按钮 */
  .el-button {
    margin-left: auto;
    padding: 4px;
    height: auto;
    min-width: auto;
    opacity: 0;
    transition: opacity 0.2s;
  }

  &:hover .el-button {
    opacity: 1;
  }

  /* 可拖拽状态 */
  &[draggable='true'] {
    cursor: grab;

    &:active {
      cursor: grabbing;
      opacity: 0.8;
      transform: scale(0.98);
    }
  }
}

</style>