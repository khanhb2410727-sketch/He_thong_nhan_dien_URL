# 🔍 Hệ thống nhận diện URL độc hại (Malicious URL Detection)

## 1. Giới thiệu

Hệ thống nhận diện URL độc hại là ứng dụng hỗ trợ phân tích và đánh giá mức độ an toàn của một URL thông qua các mô hình Machine Learning và Deep Learning.

Người dùng có thể nhập URL cần kiểm tra và chủ động lựa chọn từ 1 đến tối đa 3 mô hình để thực hiện dự đoán. Sau khi quá trình phân tích hoàn tất, hệ thống chuyển đến trang Dashboard để hiển thị kết quả dự đoán của từng mô hình cùng với các thông tin phân tích bổ sung được trích xuất thông qua API và các thư viện hỗ trợ.

### Mục tiêu

- Phát hiện và phân loại các URL có dấu hiệu độc hại.
- Cho phép sử dụng nhiều mô hình để đánh giá cùng một URL.
- Hỗ trợ so sánh kết quả dự đoán giữa các mô hình.
- Cung cấp thêm thông tin về URL và domain nhằm giúp người dùng hiểu rõ hơn về kết quả phân tích.
- Trực quan hóa kết quả thông qua giao diện Dashboard.

## 2. Chức năng chính

### 2.1. Trang chủ – URL Analysis

Người dùng thực hiện các thao tác:

- Nhập URL cần kiểm tra.
- Lựa chọn mô hình dự đoán.
- Cho phép chọn tối thiểu 1 và tối đa 3 mô hình.
- Bắt đầu quá trình phân tích URL.

Các mô hình hiện tại:

| Mô hình | File |
|---|---|
| Bayesian BERT | `bayesian_bert_checkpoint.pth` |
| BERT Phishing | `bert_phishing_final.pth` |
| Neural Symbolic BERT | `neural_symbolic_bert.pth` |

### 2.2. Xử lý và dự đoán

Sau khi người dùng gửi yêu cầu, hệ thống thực hiện:

1. Tiếp nhận và kiểm tra URL đầu vào.
2. Trích xuất các đặc trưng cần thiết từ URL.
3. Đưa dữ liệu qua các mô hình được người dùng lựa chọn.
4. Thu thập kết quả dự đoán từ từng mô hình.
5. Trích xuất các thông tin bổ sung thông qua API và thư viện hỗ trợ.
6. Tổng hợp dữ liệu và trả kết quả về giao diện.

### 2.3. Dashboard – Kết quả phân tích

Sau khi xử lý hoàn tất, người dùng được chuyển đến trang Dashboard.

Dashboard hiển thị:

**Kết quả dự đoán**
- URL được kiểm tra.
- Kết quả phân loại của từng mô hình.
- Xác suất hoặc độ tin cậy dự đoán (nếu mô hình hỗ trợ).
- So sánh kết quả giữa các mô hình.

**Thông tin URL và Domain**

Các thông tin bổ sung được thu thập thông qua API và thư viện, tùy thuộc vào khả năng hỗ trợ của từng nguồn dữ liệu. Ví dụ:

- Domain và subdomain.
- Tên miền mở rộng (TLD).
- Địa chỉ IP của domain.
- Thông tin DNS.
- Thời gian đăng ký domain.
- Thông tin SSL/TLS.
- Số lượng redirect.
- URL cuối cùng sau khi chuyển hướng.
- Các đặc trưng cấu trúc của URL.

**Thông tin tổng quan**
- Tổng số mô hình được sử dụng.
- Kết quả đánh giá tổng hợp.
- Những dấu hiệu đáng chú ý trong quá trình phân tích.

## 3. Luồng hoạt động của hệ thống

```mermaid
flowchart TD
    A[Người dùng truy cập trang chủ] --> B[Nhập URL]
    B --> C[Chọn 1 đến 3 mô hình]
    C --> D[Gửi yêu cầu phân tích]
    D --> E[Backend tiếp nhận URL]
    E --> F[Trích xuất đặc trưng URL]
    F --> G[Chạy các mô hình được chọn]
    F --> H[Thu thập thông tin qua API]
    G --> I[Tổng hợp kết quả]
    H --> I
    I --> J[Trả dữ liệu về Frontend]
    J --> K[Chuyển đến Dashboard]
    K --> L[Hiển thị kết quả và thông tin phân tích]
```

## 4. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | Python |
| Frontend | Đang phát triển |
| Machine Learning / Deep Learning | PyTorch |
| Mô hình dự đoán | Bayesian BERT, BERT Phishing, Neural Symbolic BERT |
| API | Các API hỗ trợ thu thập thông tin URL và Domain |
| Quản lý môi trường | Python Virtual Environment |

## 5. Cấu trúc thư mục


### Mô tả các thư mục

| Thư mục / File | Chức năng |
|---|---|
| `backend/` | Chứa mã nguồn xử lý phía máy chủ. |
| `backend/controllers/` | Xử lý các yêu cầu và điều phối nghiệp vụ. |
| `backend/routes/` | Định nghĩa các API endpoint. |
| `backend/services/` | Chứa logic xử lý URL, trích xuất đặc trưng và dự đoán. |
| `backend/app.py` | Điểm khởi chạy ứng dụng Backend. |
| `backend/test.py` | Kiểm thử các chức năng Backend. |
| `frontend/` | Chứa mã nguồn giao diện người dùng. |
| `models/` | Lưu trữ các mô hình đã được huấn luyện và dữ liệu kiểm thử. |
| `.venv/` | Môi trường Python ảo của dự án. |


## 6. Cơ chế Logic Loss của mô hình BERT Symbolic

Mô hình **BERT Symbolic** (id `bert_symbolic`, hay `Neural Symbolic BERT`) kết hợp hai nhánh:

- **Neural:** BERT dự đoán xác suất URL độc hại (`neural_probs`).
- **Symbolic:** 12 luật heuristic trích xuất từ URL (`RULE_NAMES` trong `backend/models/src/symbolic/rules.py`), kèm Knowledge Base chứa `confidence` và `weight` của từng luật (`knowlegde_base.py`).

Hai nhánh được hợp nhất qua module fusion. Để đầu ra cuối cùng **không mâu thuẫn** với các luật độ tin cậy cao đang kích hoạt, quá trình huấn luyện dùng thêm **Symbolic Consistency Loss** trong `backend/models/src/symbolic/logic_loss.py`.

### 6.1. Dữ liệu đầu vào

Ký hiệu batch size `B`, số luật `R = 12`:

| Biến | Ý nghĩa |
|---|---|
| `p_b` (`malicious_prob`) | Xác suất mô hình gán cho nhãn malicious, đã clamp trong `[0, 1]`. |
| `a_{b,r}` (`rule_features`) | Luật `r` có kích hoạt cho URL `b` hay không (`0/1`). |
| `c_r` (`rule_confidences`) | Độ tin cậy của luật `r`, lấy từ `KnowledgeBase.confidence_vector(RULE_NAMES)`. |

### 6.2. Công thức

**Bước 1 — Trọng số luật đáng tin.** Chỉ luật có `confidence >= min_confidence` (mặc định `0.75`) mới tham gia:

```
w_{b,r} = a_{b,r} * clamp(c_r) * 1[c_r >= min_confidence]
```

**Bước 2 — Tổng trọng số theo từng mẫu:**

```
W_b = sum_r w_{b,r}
```

**Bước 3 — Hinge bình phương một phía:**

```
l_b = max(0, margin - p_b)^2
```

Loss chỉ phạt khi `p_b < margin`; không đẩy xác suất lên `1` và không phạt khi mô hình đã đủ tự tin.

**Bước 4 — Trung bình có trọng số trên các mẫu có luật tin cậy kích hoạt** (`V = { b : W_b > 0 }`):

```
L_logic = sum_{b in V} (W_b * l_b) / sum_{b in V} W_b
```

Nếu không mẫu nào trong batch kích hoạt luật tin cậy, `L_logic = 0`.

### 6.3. Kết hợp với Cross Entropy

```
L_total = L_CE + logic_weight * L_logic
```

Mặc định `logic_weight = 0.1`, `min_confidence = 0.75`, `margin = 0.90` (theo `combined_loss`). Hàm trả về `L_total` kèm `{"ce_loss", "logic_loss"}` (đã `detach`) để theo dõi khi huấn luyện.

### 6.4. Luồng tính loss

```mermaid
flowchart TD
    A[URL batch] --> B[BERT -> neural_probs]
    A --> C[URLRuleExtractor -> rule_features]
    D[KnowledgeBase -> rule_confidences] --> E
    B --> F[malicious_prob p_b]
    C --> E[Lọc luật: confidence >= 0.75]
    E --> G[W_b = tổng a*confidence]
    F --> H[Hinge: max 0, margin - p_b bình phương]
    G --> I[Trung bình có trọng số trên mẫu W_b > 0]
    H --> I
    I --> J[L_logic]
    K[Cross Entropy] --> L[L_total = L_CE + logic_weight * L_logic]
    J --> L
```

### 6.5. Đặc điểm thiết kế

- **Bất đối xứng:** chỉ kéo xác suất lên tới `margin`, không ép về `1`.
- **Có trọng số:** luật càng tin cậy và càng nhiều luật kích hoạt thì mức phạt càng lớn.
- **Không phụ thuộc nhãn:** loss là ràng buộc nhất quán giữa dự đoán và luật, không dùng label.
- **Chọn lọc:** với `min_confidence = 0.75`, chỉ 6/12 luật hiện tại tham gia (`ip_address`, `punycode`, `brand_impersonation`, `suspicious_extension`, `encoding_anomaly`, `suspicious_redirect`).

### 6.6. Lưu ý khi huấn luyện

- Các luật chỉ mang tính heuristic: URL benign vẫn có thể kích hoạt luật tin cậy và bị kéo về malicious. Cần kiểm tra precision/recall từng luật trên tập validation trước khi bật vào loss.
- `margin` mặc định khác nhau: `0.70` khi gọi `symbolic_consistency_loss` trực tiếp và `0.90` khi dùng `combined_loss`. Nên đặt tường minh.
- Tính `rule_features` độc lập cho train/validation/test, không dùng nhãn để tạo kích hoạt và không tune ngưỡng trên test set.
- Bắt đầu với `logic_weight` khoảng `0.05–0.1` rồi điều chỉnh trên validation.

## 7. Kết quả mong đợi

Hệ thống hướng đến việc cung cấp một giao diện phân tích URL trực quan, cho phép người dùng:

- Kiểm tra một URL bằng nhiều mô hình khác nhau.
- So sánh kết quả dự đoán giữa các mô hình.
- Quan sát các thông tin kỹ thuật liên quan đến URL và Domain.
- Có thêm cơ sở để đánh giá mức độ an toàn của một URL.

