# Service Boundary của nhóm

## 1. Thông tin nhóm

- Tên nhóm: Analyst Team
- Lớp: CNTT 17 -13
- Thành viên: Kiều Quang Trường, Võ Minh Quân, Tô Vi Đức, Trương Minh Thuận
- Service nhóm phụ trách: Analytics Service
- Sản phẩm tổng thể của lớp:

## 2. Actor (Tác nhân)

- **Hệ thống Dashboard / Web Frontend:** Gửi request để lấy dữ liệu biểu diễn lên giao diện.
- **Quản trị viên (Admin) / Quản lý:** Xem báo cáo thống kê hoạt động hàng ngày của tòa nhà/khu vực.

## 3. Boundary (Ranh giới hệ thống)

Analytics Service nằm ở tầng **Data Processing & Reporting**. Nó không trực tiếp điều khiển thiết bị phần cứng (cửa, cảm biến) mà chỉ đứng sau đóng vai trò "lắng nghe" và "thu thập" dữ liệu từ các service khác để xử lý phân tích.

## 4. Input & Output

- **Input:** Dữ liệu thô (raw data) hoặc sự kiện (event) từ các hệ thống khác:
  - Dữ liệu cảm biến nhiệt độ, độ ẩm...
  - Log sự kiện ra/vào cổng.
  - Sự kiện phát hiện chuyển động/cảnh báo từ Camera.
- **Output:** Dữ liệu báo cáo thống kê dạng JSON chứa các metric đã được tính toán.
  - Ví dụ: `{"date": "2026-05-02", "total_access": 120, "total_alerts": 5, "avg_temperature": 30.8}`

## 5. API dự kiến (RESTful)

- `GET /api/v1/analytics/daily?date={YYYY-MM-DD}`: Trả về báo cáo tổng hợp của một ngày cụ thể.
- `GET /api/v1/analytics/metrics`: Trả về các metric theo thời gian thực để phục vụ vẽ biểu đồ trên Dashboard.
- `GET /api/v1/analytics/alerts/summary`: Thống kê tổng số cảnh báo hoặc sự kiện bất thường.

## 6. Phụ thuộc (Dependencies & Connections)

Service này cần kết nối chặt chẽ với các Service sau để thu thập dữ liệu:

1. **IoT Ingestion Service:** Để lấy dữ liệu nhiệt độ, trạng thái môi trường từ cảm biến.
2. **Camera Stream / AI Vision Service:** Để lấy số liệu phát hiện chuyển động và nhận diện.
3. **Access Gate Service:** Để lấy số lượt thẻ quẹt ra/vào cửa theo giờ.
4. **Core Business Service:** Để lấy các dữ liệu về quyết định xử lý hoặc cảnh báo cấp bách trong ngày.?

## 8. Sơ đồ minh họa

Có thể vẽ bằng Mermaid, draw.io, Ludichart hoặc ảnh chụp sơ đồ.

```mermaid
flowchart TD
    %% Tác nhân và Đầu ra
    User((Dashboard / Admin)) <-->|Query Metrics & Reports| AS[Analytics Service]

    %% Thành phần cốt lõi
    subgraph "Analytics Cluster"
        AS --> DB[(Time-Series DB / PostgreSQL)]
        AS --> Cache[(Redis Cache)]
    end

    %% Các nguồn dữ liệu (Dependencies)
    IoT[IoT Ingestion Service] -->|Sensor Data| AS
    Cam[Camera AI Service] -->|Detection Events| AS
    Gate[Access Gate Service] -->|Entry/Exit Logs| AS
```
