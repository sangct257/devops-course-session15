# Bài tập 6: Tích hợp Giám sát vào CI/CD (Validate cấu hình Prometheus)

## 1. Phân tích nguyên nhân sự cố
- Pipeline cũ chạy thẳng lệnh `docker restart prometheus` ở stage `Deploy` mà không qua bước kiểm tra cú pháp.
- Khi có sai sót đánh máy trong `prometheus.yml` (ví dụ: dùng phím `Tab` thay vì `Space`), Prometheus khởi động thất bại, khiến toàn bộ hệ thống giám sát bị sập.

---

## 2. Giải pháp khắc phục
Thêm stage **`Validate Config`** vào trước stage **`Deploy`** trong `Jenkinsfile`, gọi công cụ **`promtool check config`** để kiểm tra tệp cấu hình:

- Nếu cấu hình **lỗi**, `promtool` trả về exit code khác `0` → stage `Validate Config` báo **FAILED** → pipeline dừng ngay lập tức và **không** restart container Prometheus.
- Nếu cấu hình **hợp lệ**, `promtool` báo `SUCCESS` → pipeline chuyển tiếp sang stage `Deploy` an toàn.

---

## 3. Kết quả kiểm thử local
```bash
docker run --rm --entrypoint promtool -v ${PWD}:/etc/prometheus prom/prometheus:latest check config /etc/prometheus/prometheus.yml
# Output khi hợp lệ: SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
# Output khi lỗi YAML: FAILED: parsing YAML file ...