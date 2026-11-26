# Tối ưu chi phí Hermes với DeepSeek Flash

## 1. Chọn model rẻ làm mặc định

DeepSeek **Flash** (dòng nhanh/rẻ) thay cho model Pro cho phần lớn tác vụ. Mỗi yêu cầu nhớ
**kiểm tra giá trực tiếp** theo từng model/provider, vì giá thay đổi.

```yaml
# ~/.hermes/config.yaml
model:
  default: deepseek/deepseek-v4-flash-0731   # model rẻ, đủ dùng cho agent chính
  provider: openrouter
  base_url: https://openrouter.ai/api/v1
rating:
  provider: auto
  model: ""
```

## 2. Giữ prompt caching xuyên phiên

Nguyên tắc cốt lõi của Hermes: **cache prefix theo từng hội thoại là thiêng liêng.**
Trong một phiên dài, phần đầu (system prompt) được tái sử dụng mỗi lượt —
làm giảm mạnh số token tính phí. Muốn tối ưu:

- Không thay đổi / build lại system prompt giữa phiên (phá vỡ cache → tốn tiền gấp bội).
- Không thêm bớt toolset của core giữa chừng. Năng lực mới nên đi qua **skill / plugin**,
  không móc vào core.
- Duyệt nhất quán: đừng dùng nhiều tool dư thừa gửi lên mỗi API call.

## 3. Bật context compression

Khi hội thoại dài, nén ngữ cảnh để cắt token đầu vào rẻ hơn thay vì bơm full history.

```yaml
# bật compression trong cấu hình model/context theo phiên bản của bạn
context_length_cache:
  # ... settings nén/nhớ độ dài đã cache
```

## 4. Chặn các tác vụ tốn kém

- Dùng model flash cho routing, trích xuất, tooling, ghi nhớ.
- Chỉ dùng model Pro / tham chiếu khi cần chất lượng cao (ví dụ judge/reference).
- Tách reference model riêng thay vì để mặc định phóng theo Pro.

```yaml
# cảnh báo: các reference_models trong cấu hình của bạn nên là flash, không phải pro
# nếu không dùng thì để trống để tránh tốn thêm token ẩn
```

## 5. Đi qua router local (OmniRoute) nếu có

Nếu chạy agent router local (kiểu OmniRoute), đặt Hermes trỏ tới endpoint local để được
auto-fallback, nén (RTK/Caveman) và giới hạn tốc độ — giúp giảm chi phí khi provider chính lỗi/nóng.

```yaml
# ví dụ provider custom trỏ vào router local (port tùy dự án)
providers:
  - name: local-omniroute
    model: openrouter/deepseek/deepseek-v4-flash
    provider: custom
    base_url: http://localhost:20128/v1
```

## 6. Việc nên làm hằng ngày

- Giữ `~/.hermes/config.yaml` gọn, không phình toolset thừa.
- Theo dõi số token qua logs; nếu phát hiện bơm full history thường xuyên → bật compression.
- Không commit secret; xoay API key khi nghi lộ.