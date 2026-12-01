# CP3–CP4 · Kết quả trên laptop 8 CPU logic

Codex đề xuất dự đoán, thực hiện phần sửa code và soạn phân tích từ các lệnh chạy trên laptop của học viên. Dự đoán với 8 worker được lưu ở commit `2100906` trước lần đo đầu tiên. Hash tệp ghi trong matrix là `193f27f148e434c4`. [Dự đoán gốc](predictions.yaml) · [Matrix cuối](../../results/s2/matrix.json)

## Chọn cách chạy cho từng loại việc

Mỗi ô ghi **dự đoán → speed-up đo được**, lấy thời gian tuần tự của chính workload ấy chia thời gian của chế độ tương ứng.

| Workload | Threads | Processes | Async |
|---|---:|---:|---:|
| W1 · vòng lặp Python | 1,00 → 1,04× | 3,00 → 1,52× | 1,00 → 1,18× |
| W2 · SHA-256 trên khối lớn | 3,00 → 2,62× | 2,50 → 1,76× | 1,00 → 0,85× |
| W3 · 96 cuộc gọi IO | 6,00 → 7,43× | 2,00 → 3,38× | 6,50 → 7,18× |

W1 giữ GIL trong vòng lặp. Threads chạy gần tốc độ tuần tự. Process có interpreter riêng nhưng chỉ có 16 task để bù thời gian khởi tạo tám worker và chuyển tham số. Với W2, hàm băm chạy trong C và nhả GIL cho khối dữ liệu lớn. Threads nhanh nhất ở lần này. Dự đoán tốc độ process lạc quan ở cả W1 và W2. Ở hai ô async, harness gọi hàm CPU đồng bộ bên trong coroutine; chênh lệch thời gian với tuần tự ở một lần chạy chưa chứng minh tính toán đồng thời.

W3 dành phần lớn thời gian chờ socket, nên nhiều cuộc gọi có thể chờ cùng lúc. Threads và async tiến gần giới hạn tám yêu cầu đồng thời. Processes vượt dự đoán vì có 96 cuộc gọi để phân bổ chi phí tạo pool. Số đo đã bao gồm cả khởi tạo pool. Không có bộ đếm phần cứng hoặc phép tách riêng chi phí spawn trong thí nghiệm này.

Lượt đầu ở `8164fec` có 8/12 ô thành công. Ba ô process lỗi pickle do gửi lambda cục bộ. Ô async W3 chưa được cài đặt. Executor mới gửi trực tiếp hàm workload và tham số tới từng process, lấy kết quả theo thứ tự submit. Bản async giới hạn số coroutine đang thực thi bằng semaphore và trả kết quả theo thứ tự đầu vào. Demo spawn chỉ tạo pool trong process chính. [Executors](../../lab/s2/executors.py) · [Spawn](../../lab/s2/demo_spawn.py)

## Scaling W1 và Amdahl

Đường scaling dùng pool trong cả bốn cấu hình, kể cả n = 1. Lượt đầu lưu ở `d16616d` cho T(1) = 11,10 s và S(2) = 2,92×. Speed-up vượt số process, khiến mô hình Amdahl đơn giản không phù hợp. Đã đo lặp bằng cùng lệnh; bảng dưới dùng trọn lượt thứ hai và giữ nguyên lượt đầu trong Git. [Đường scaling đã export](../../results/s2/scale_w1_processes.json)

| Số process | Thời gian (s) | S(n) | Hiệu suất S(n)/n |
|---:|---:|---:|---:|
| 1 | 4,733 | 1,00× | 100% |
| 2 | 3,274 | 1,45× | 72% |
| 4 | 2,335 | 2,03× | 51% |
| 8 | 3,876 | 1,22× | 15% |

Fit bình phương tối thiểu với T(n)/T(1) = 1/n + s(1 − 1/n) cho **s = 0,561**. Đây là phần tuần tự hiệu dụng của phép fit trên laptop này, gồm cả overhead. Mô hình dự báo S(4) khoảng 1,49× trong khi đo được 2,03×, và không mô tả được việc tám process chậm hơn bốn. Vì hai lượt đo khác nhau đáng kể, lựa chọn bốn process cho W1 chỉ áp dụng cho lượng việc đã thử.

## Chia kiện và scale theo hàng đợi

Mỗi worker tính CRC32 trên toàn bộ mã kiện rồi lấy phần dư theo số worker. Cùng một kiện sẽ có cùng rank giữa các process. Dùng cả số thứ tự kiện cũng phân tán những kiện xuất phát từ cùng kho. Bốn rank lần lượt xử lý 1.535, 1.474, 1.464 và 1.527 kiện. Tất cả 6.000 kiện được xử lý đúng một lần. Tỷ lệ lớn nhất trên trung bình là 1.535/1.500 = 1,023. [Kết quả shard](../../results/s2/shard.json)

Hai policy phục vụ cùng 1.513 tác vụ mô phỏng, seed 1150, cold start 0,168 s từ S1. Một worker phục vụ tối đa tám tác vụ/s. Policy hàng đợi ước lượng số worker cần bổ sung từ tốc độ queue tăng và backlog cần giải phóng. Khi có backlog, nó giữ số worker đang khởi động trong tổng mong muốn. Khi queue rỗng đủ lâu, nó giảm dần số worker. [Policy](../../lab/s2/policy.py)

| Policy | p95 chờ | Worker-giây | Tỷ lệ chờ quá 2 s | Tổng chi phí mô phỏng |
|---|---:|---:|---:|---:|
| CPU | 109 s | 192 | 92,99% | 15.777,2 |
| Queue | 1 s | 260 | 0% | 260 |

CPU của worker IO chỉ lên khoảng 15% khi bận, thấp hơn mục tiêu 60% nên policy CPU giữ một worker. Thêm 68 worker-giây ở policy queue loại bỏ 77.926 tác vụ-giây chờ vượt SLO trong mô phỏng này. Chi phí tính bằng worker-giây cộng 0,2 lần phần chờ vượt SLO. Đây là kết quả replay có bước thời gian một giây. [CPU](../../results/s2/autoscale_cpu_sim.json) · [Queue](../../results/s2/autoscale_queue_sim.json) · [Export S2](../../results/s2.json)
