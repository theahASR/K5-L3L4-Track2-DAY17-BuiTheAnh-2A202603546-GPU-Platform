# Phân loại kiện hàng từ tám góc chụp

Đây là thiết kế tham khảo do Codex soạn cho tình huống giả định của lab. Hai phép đo làm đầu vào là throughput ResNet-18 trên T4 và thời gian chờ của cụm mô phỏng. Hệ thống phân loại nhiều góc chưa được triển khai hay đo trên dây chuyền.

## 1. Tải và thời hạn trả kết quả

Một yêu cầu tương ứng một kiện. Sáu làn tại mỗi trạm có thể đưa qua hai kiện mỗi giây trên mỗi làn khi gom chuyến xe. Từ một lên 100 trạm vận hành đồng thời, tải đỉnh giả định tăng từ 12 lên 1.200 kiện/s. Trung bình ngày giả định 200 kiện/s. Chọn p95 đầu cuối 200 ms từ lúc gateway nhận đủ ảnh đến lúc bộ điều khiển nhận tuyến. Kiện đã qua cửa gạt phải sang làn phụ dù model trả kết quả đúng.

## 2. Nút thắt và nguồn số

Gateway kiểm mã kiện, xác nhận tám góc, giải mã và chuyển ảnh về kích thước đầu vào. Phần xử lý ảnh dùng CPU, phần nhận ảnh và chờ kết quả dùng IO. GPU chạy phân loại từng ảnh rồi ứng dụng gộp tám kết quả về một tuyến. Ở batch 64, S1 đo 9.796,29 ảnh/s và p95 xử lý batch 5,33 ms. Nếu tám ảnh đều phải qua model thì năng lực suy ra cho một T4 là 1.224,54 kiện/s. Đây là ước lượng ban đầu cho model và pipeline này. Cần đo lại khi chuyển sang Triton, đổi kích thước ảnh, hoặc khi lưu lượng thưa làm batch nhỏ. [Số GPU](../../results/s1.json)

Trong mô phỏng S2, worker bận chờ IO khiến policy theo CPU để p95 hàng đợi lên 109 s. Policy theo độ dài hàng đợi đạt 1 s trên cùng tải. Kết quả này hỗ trợ việc chọn tín hiệu scale; cam kết 200 ms cần một phép thử đầu cuối với lưu lượng kiện thật. [Kết quả cluster](../../results/s2.json)

## 3. Sizing và thời gian khởi động

Cả hai tầng nhận toàn bộ 1.200 kiện/s. Giữ mức sử dụng mục tiêu 70%. Dùng thời gian **trung bình** dự kiến tại mỗi tầng để tính số yêu cầu đang xử lý hoặc đang chờ theo định luật Little.

| Tầng | Năng lực một replica | Replica tại đỉnh | W trung bình giả định | L tại đỉnh |
|---|---:|---:|---:|---:|
| Gateway CPU | 600 kiện/s, giả định cần kiểm bằng load test | ⌈1.200/(600 × 0,7)⌉ = 3 | 8 ms | 9,6 kiện |
| Inference T4 | 9.796,29/8 = 1.224,54 kiện/s | ⌈1.200/(1.224,54 × 0,7)⌉ = 2 | 20 ms | 24 kiện |

Cold start S1 là 0,168 s, tương ứng khoảng 202 kiện đến trong thời gian đó. Với pod T4 trên node có sẵn, giả định cần 30 s để xếp lịch, mount model, nạp và đạt Ready. Trong 30 s có 36.000 kiện đến ở đỉnh. Một T4 đã nóng ở mức sử dụng mục tiêu chỉ phục vụ khoảng 857 kiện/s, nên thiếu khoảng 10.300 suất nếu chờ pod thứ hai từ lúc đỉnh bắt đầu. Gateway khởi động 2 s theo giả định, tương ứng 2.400 kiện đến. Cần làm nóng trước ca và đo thời gian từ Pending đến Ready, đặc biệt khi phải thêm node. [Các tham số máy đọc](design.yaml)

## 4. Luồng yêu cầu và tín hiệu scale

```mermaid
flowchart LR
    A[Trạm gửi mã kiện và 8 ảnh] --> B[Gateway CPU kiểm tra và giải mã]
    B --> Q[Hàng đợi có deadline]
    Q --> G[Triton trên T4 gom tối đa 64 ảnh]
    G --> R[Gộp 8 kết quả và trả tuyến]
    Q -->|Quá hạn| M[Làn kiểm tra thủ công]
```

Gateway scale theo số yêu cầu đồng thời. Dispatcher giữ mã kiện và deadline khi gửi tám ảnh sang cùng một replica, tối đa tám kiện đầy đủ mỗi batch. Giới hạn chờ gom batch ban đầu 5 ms. HPA đọc tổng số **kiện** chờ từ adapter external metrics, mục tiêu 16 kiện/replica. Trước đỉnh đã biết, bộ điều phối ca nâng mức tối thiểu lên hai GPU và chờ Ready. Sau ca trả mức tối thiểu về một. HPA giảm replica sau cửa sổ ổn định 120 s. [Kubernetes HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)

## 5. Chọn và phân bổ GPU

Dùng T4 vì đó là GPU có benchmark tương ứng. Mỗi pod được cấp nguyên một GPU để giữ cách đo và tránh cạnh tranh VRAM với batch job. Dành quota hai T4 cho dịch vụ inference trong lúc cao điểm. Nếu chia cụm với nhóm huấn luyện, các job của nhóm đó đi qua hàng đợi Kueue riêng và chỉ dùng phần dung lượng ngoài phần dành cho inference. Với một GPU nóng ngoài giờ, hỏng node sẽ làm gián đoạn dịch vụ cho tới khi replica thay thế sẵn sàng.

## 6. Manifest và điều kiện chạy

Deployment chạy Triton, Service chỉ chuyển traffic tới pod có model phiên bản 1 đã Ready. HPA đọc metric `parcel_queue_depth` cho hàng inference. Hai manifest là bản thiết kế đã kiểm cấu trúc. Để chạy thật cần node T4 mang đúng nhãn, NVIDIA device plugin, PVC `parcel-models` đọc được từ cả hai node, kho model tương thích có `parcel_resnet18/1`, cấu hình batching và adapter xuất metric theo đơn vị kiện. Cần kiểm tra độ khớp dự đoán sau khi đóng gói model. [Deployment và Service](manifests/inference.yaml) · [HPA](manifests/autoscaler.yaml) · [Triton model management](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_management.html)

## 7. Ba tình huống hỏng

| Tình huống | Phát hiện | Phản ứng |
|---|---|---|
| Tám ảnh thiếu một góc hoặc ghép sang kiện kế tiếp | Đếm góc duy nhất, kiểm mã kiện và khoảng cách timestamp | Chụp lại nếu còn thời gian, nếu hết hạn đưa sang làn thủ công |
| Dồn kiện ngay trước giờ xe rời kho | Theo dõi tuổi kiện đầu hàng và số kiện còn dưới 50 ms tới deadline | Làm nóng theo ca, ưu tiên kiện còn kịp và điều hướng kiện quá hạn sang làn phụ |
| Model mới đảo mapping hai tuyến dù readiness đạt | Chạy bộ kiện chuẩn qua canary, theo dõi tỷ lệ sai tuyến từng camera | Dừng canary, chuyển traffic về phiên bản đã kiểm chứng |

## 8. Chi phí và phương án rẻ hơn

Giả định 0,40 USD/GPU-giờ dùng để lập ngân sách. Biên vận hành là 24 GPU-giờ/ngày nếu giữ một GPU cả ngày và 48 nếu giữ hai GPU cả ngày. Kịch bản có hai giờ cao điểm dùng 22 × 1 + 2 × 2 = 26 GPU-giờ, tức 10,40 USD/ngày. Với 200 × 86.400 = 17.280.000 kiện/ngày, phần GPU khoảng **0,000602 USD/1.000 kiện**. Ước tính giả định giải phóng được GPU ngoài giờ và loại trừ chi phí CPU, mạng, lưu trữ, thời gian làm nóng thêm và dự phòng node.

Giữ một GPU cả ngày giảm 0,80 USD/ngày. Ở mức sử dụng mục tiêu, một GPU còn thiếu khoảng 343 kiện/s trong giờ đỉnh. Phương án đó chỉ hợp lý nếu san được lịch xe hoặc chấp nhận đưa số kiện vượt năng lực sang làn phụ. Trước khi quyết định cần đo cả chi phí xử lý thủ công và p95 đầu cuối tại trạm.
