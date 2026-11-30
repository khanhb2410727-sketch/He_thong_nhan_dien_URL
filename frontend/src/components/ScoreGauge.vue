
<template>
  <div class="gauge-wrap">
    <!-- SVG hiển thị biểu đồ dạng đồng hồ đo điểm an toàn -->
    <svg
      viewBox="0 0 220 130"
      class="gauge"
      role="img"
      :aria-label="`Safety score ${score ?? 'unknown'}`"
    >
      <!-- Đường nền của đồng hồ -->
      <path
        d="M 25 105 A 85 85 0 0 1 195 105"
        pathLength="100"
        class="gauge-track"
      />

      <!-- Đường thể hiện điểm số, độ dài thay đổi theo score -->
      <path
        d="M 25 105 A 85 85 0 0 1 195 105"
        pathLength="100"
        class="gauge-value"
        :class="tone"
        :style="{ strokeDasharray: `${score ?? 0}, 100` }"
      />

      <!-- Chấm tròn trang trí tại tâm đồng hồ -->
      <circle
        cx="110"
        cy="105"
        r="7"
        class="gauge-dot"
      />
    </svg>

    <!-- Hiển thị điểm an toàn, mặc định dấu gạch nếu chưa có dữ liệu -->
    <div class="gauge-number">
      {{ score === null ? '—' : score.toFixed(1) }}
      <small>/100</small>
    </div>

    <!-- Nhãn mô tả chỉ số -->
    <div class="gauge-caption">
      Safety score
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Khai báo props nhận điểm an toàn từ component cha
const props = defineProps({
  score: {
    type: Number,
    default: null
  }
})

// Xác định màu sắc đồng hồ dựa trên mức độ an toàn
const tone = computed(() =>
  props.score >= 70
    ? 'safe'
    : props.score >= 40
      ? 'warning'
      : 'danger'
)
</script>
