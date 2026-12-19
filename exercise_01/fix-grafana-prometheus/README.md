# Bài tập 1: Sửa lỗi mất kết nối Grafana - Prometheus

## 1. Phân tích nguyên nhân sự cố
- Trong Docker Compose, địa chỉ IP nội bộ của các container được cấp phát động mỗi khi khởi động lại.
- Tệp `grafana/provisioning/datasources/datasource.yml` cấu hình cứng địa chỉ IP `http://192.168.1.15:9090`. Khi container Prometheus khởi động lại và đổi IP, Grafana không thể định tuyến tới IP cũ, dẫn đến lỗi kết nối và toàn bộ Dashboard hiển thị `No data`.

---

## 2. Quy trình debug và xử lý lỗi

### Bước 1: Kiểm tra log lỗi của container Grafana
```bash
docker compose logs grafana | grep -iE "error|192.168.1.15"