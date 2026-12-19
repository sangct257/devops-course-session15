# Bài tập 3: Xử lý cảnh báo giả (False Alarm) trong Prometheus

## 1. Phân tích nguyên nhân cảnh báo rác (Alert Spam)
- **Ngưỡng kích hoạt quá thấp (`> 20`):** Máy chủ hoạt động bình thường vẫn dễ dàng vượt mức 20% CPU khi xử lý các request thông thường.
- **Thời gian đánh giá quá ngắn (`for: 10s`):** Bất kỳ đợt tăng tải đột biến ngắn hạn nào (CPU spikes) đều lập tức chuyển trạng thái cảnh báo từ `PENDING` sang `FIRING`, gây nhiễu loạn cho đội ngũ vận hành.

---

## 2. Giải pháp tối ưu hóa Alerting Rule

### Bước 1: Cập nhật file `alert_rules.yml`
- Nâng ngưỡng cảnh báo lên **`> 85`** (85% CPU) để chỉ báo động khi tài nguyên thực sự tiệm cận mức quá tải.
- Tăng tham số **`for: 5m`** để yêu cầu trạng thái vượt ngưỡng phải duy trì liên tục trong 5 phút mới kích hoạt gửi cảnh báo.

```yaml
groups:
- name: CPU_Alerts
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected on {{ $labels.instance }}"
      description: "CPU usage has remained above 85% for 5 consecutive minutes (current value: {{ $value | humanize }}%)."