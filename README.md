# MD05_SS15_Ex03 — Xử lý cảnh báo giả (`HighCPUUsage` Alerting Rule)

## 1. Phân tích nguyên nhân Alert Spam
Rule cũ:
```yaml
expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 20
for: 10s
```
- Ngưỡng **`> 20` (20% CPU)** quá thấp (các tác vụ nền, GC, backup, log rotation thường xuyên chạm 20–40% CPU).
- Thời gian **`for: 10s`** quá ngắn — chỉ cần một xung tải tức thời (*CPU spike*) kéo dài vài giây là Prometheus đã chuyển cảnh báo từ `PENDING` sang `FIRING` và gửi email spam.

## 2. File `alert_rules.yml` sau khi sửa (`> 85` và `for: 5m`)
Xem chi tiết tại [`alert_rules.yml`](./alert_rules.yml).

```yaml
groups:
  - name: CPU_Alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected on {{ $labels.instance }}"
          description: "CPU usage on {{ $labels.instance }} has exceeded 85% for more than 5 minutes (current value: {{ printf \"%.2f\" $value }}%)."
```
- **`> 85`**: chỉ kích hoạt khi CPU vượt **85%** (tiệm cận ngưỡng nghẽn tài nguyên thực sự).
- **`for: 5m`**: biểu thức phải giữ mức `> 85%` **liên tục suốt 5 phút** mới chuyển từ `PENDING` sang `FIRING`, loại bỏ hoàn toàn các spike ngắn hạn.

## 3. Lệnh kiểm tra cú pháp bằng `promtool`
```bash
promtool check rules alert_rules.yml
# Hoặc qua Docker image prom/prometheus:
docker run --rm --entrypoint promtool -v $(pwd)/alert_rules.yml:/etc/prometheus/alert_rules.yml:ro prom/prometheus:latest check rules /etc/prometheus/alert_rules.yml
```
Kết quả thực tế thu được:
```text
Checking /etc/prometheus/alert_rules.yml
  SUCCESS: 1 rules found
```
