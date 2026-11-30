
<template>
  <div class="model-grid">
    <!-- Hiển thị danh sách mô hình có thể lựa chọn -->
    <label
      v-for="model in availableModels"
      :key="model.id"
      class="model-option"
      :class="{
        selected: selected.includes(model.id),
        disabled: !selected.includes(model.id) && selected.length >= 3
      }"
    >
      <!-- Checkbox lựa chọn mô hình, giới hạn tối đa 3 mô hình -->
      <input
        type="checkbox"
        :value="model.id"
        :checked="selected.includes(model.id)"
        :disabled="!selected.includes(model.id) && selected.length >= 3"
        @change="toggle(model.id)"
      />

      <!-- Icon hiển thị trạng thái được chọn -->
      <span class="fake-check">
        <Check :size="13" />
      </span>

      <!-- Thông tin cơ bản của mô hình -->
      <span class="model-content">
        <strong>{{ model.name }}</strong>

        <!--
        <small>{{ model.description }}</small>
        <code>{{ model.file }}</code>
        -->
      </span>

      <!-- Số thứ tự của mô hình trong danh sách -->
      <span class="model-number">
        0{{ availableModels.indexOf(model) + 1 }}
      </span>
    </label>
  </div>

  <!-- Hiển thị số lượng mô hình đã chọn và hướng dẫn người dùng -->
  <div class="selection-meta">
    <span>{{ selected.length }}/3 mô hình được chọn</span>
    <span>Chọn ít nhất 1 mô hình</span>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Check } from 'lucide-vue-next'
import { MODEL_OPTIONS as models } from '../utils/analysis'

// Khai báo props nhận danh sách model được chọn và dữ liệu từ API
const props = defineProps({
  selected: {
    type: Array,
    required: true
  },
  apiModels: {
    type: Array,
    default: () => []
  },
})

// Khai báo sự kiện cập nhật danh sách model được chọn
const emit = defineEmits(['update:selected'])

// Xác định danh sách mô hình hiển thị:
// Ưu tiên dữ liệu từ API, nếu không có thì sử dụng danh sách mặc định
const availableModels = computed(() => {
  if (!props.apiModels.length) return models

  return props.apiModels.map(apiModel => ({
    ...apiModel,
    available: apiModel.available !== false,
  }))
})

// Xử lý chọn hoặc bỏ chọn mô hình, giới hạn tối đa 3 mô hình
function toggle(id) {
  // Không cho phép chọn thêm nếu đã đạt giới hạn
  if (!props.selected.includes(id) && props.selected.length >= 3) {
    return
  }

  // Tạo danh sách mới dựa trên trạng thái checkbox
  const next = props.selected.includes(id)
    ? props.selected.filter(x => x !== id)
    : [...props.selected, id]

  // Gửi danh sách mới về component cha
  emit('update:selected', next)
}
</script>
