
<template>
  <!-- Thẻ hiển thị kết quả dự đoán của một mô hình -->
  <article
    class="prediction-card"
    :class="danger ? 'prediction-danger' : 'prediction-safe'"
  >
    <!-- Tiêu đề và trạng thái dự đoán của mô hình -->
    <div class="prediction-card-header">
      <h3>
        MODEL {{ index + 1 }}: {{ item.modelName }}
      </h3>

      <!-- Hiển thị nhãn PHISHING hoặc SAFE -->
      <span class="prediction-state">
        {{ danger ? 'PHISHING' : 'SAFE' }}
      </span>
    </div>

    <!-- Hiển thị URL được đưa vào dự đoán -->
    <!-- <div class="prediction-url">
      <span class="prediction-link-icon">
        <Link2 :size="20" />
      </span>

      <span>{{ url }}</span>
    </div> -->

    <!-- Hiển thị độ tin cậy của kết quả dự đoán -->
    <div class="prediction-confidence">
      <span>
        Confidence:
        {{ item.confidence === null ? 'N/A' : `${item.confidence}%` }}
      </span>

      <!-- Thanh tiến trình thể hiện phần trăm confidence -->
      <div class="progress-track">
        <span
          :style="{
            width: `${Math.min(item.confidence ?? 0, 100)}%`
          }"
        ></span>
      </div>
    </div>
  </article>
</template>

<script setup>
import { computed } from 'vue'
import { Link2 } from 'lucide-vue-next'
import { isMalicious } from '../utils/analysis'

// Khai báo dữ liệu đầu vào từ component cha
const props = defineProps({
  item: {
    type: Object,
    required: true
  },
  index: {
    type: Number,
    required: true
  },
  url: {
    type: String,
    required: true
  },
})

// Xác định kết quả dự đoán có phải URL độc hại hay không
const danger = computed(() => isMalicious(props.item.label))
</script>
