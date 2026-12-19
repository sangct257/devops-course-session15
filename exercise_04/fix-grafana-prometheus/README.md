# Bài tập 4: Tự động hóa Giám sát với Prometheus Service Discovery (`file_sd_configs`)

## 1. Hạn chế của cấu hình tĩnh (`static_configs`)
- Khi khai báo cứng danh sách IP trong `prometheus.yml` bằng `static_configs`, mỗi lần hệ thống Microservices scale up/down container, quản trị viên phải chỉnh sửa trực tiếp tệp cấu hình chính và thực hiện restart/reload Prometheus.
- Cách làm này thủ công, dễ gây lỗi cú pháp tệp chính và không đáp ứng được môi trường thay đổi địa chỉ động liên tục.

---

## 2. Giải pháp sử dụng File-based Service Discovery (`file_sd_configs`)

### Bước 1: Tách danh sách máy chủ sang tệp `targets.json`
Khai báo danh sách các backend server kèm nhãn phân loại môi trường `env: production`:

```json
[
  {
    "targets": [
      "10.0.0.51:8080",
      "10.0.0.52:8080"
    ],
    "labels": {
      "env": "production"
    }
  }
]