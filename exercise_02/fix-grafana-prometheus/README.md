# Bài tập 2: Tối ưu hóa chu kỳ Scrape của Prometheus

## 1. Phân tích nguyên nhân quá tải
- Cấu hình gốc đặt `scrape_interval: 1s` và `evaluation_interval: 1s`, khiến Prometheus gửi yêu cầu HTTP cào toàn bộ metrics từ `backend:8080` và đánh giá lại toàn bộ quy tắc mỗi giây (60 lần/phút).
- Tần suất thu thập quá dày làm tăng đột biến lượng dữ liệu ghi vào <Expansion term="TSDB">Cơ sở dữ liệu chuỗi thời gian nội bộ của Prometheus.</Expansion>, gây chiếm dụng CPU, tràn RAM và phát sinh cảnh báo quá tải.

---

## 2. Giải pháp khắc phục

### Bước 1: Cập nhật cấu hình `prometheus.yml`
Điều chỉnh chu kỳ thu thập và đánh giá từ `1s` lên chuẩn khuyến nghị `15s`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'backend-app'
    static_configs:
      - targets: ['backend:8080']