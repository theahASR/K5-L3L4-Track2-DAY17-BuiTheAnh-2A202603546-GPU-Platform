# Tối ưu pipeline ResNet-18 trên Tesla T4

Trong bốn cấu hình đã đo, `batch64` đạt throughput cao nhất với 9.796 ảnh/s khi inference. Nếu ưu tiên thời gian xử lý một batch, `preresize` có p95 thấp nhất, 3,43 ms cho batch 16. Cả bốn lượt đều khớp 100% dự đoán của mô hình fp32 tham chiếu trên cùng bộ trọng số của từng lượt.

| Lượt đo | Batch | Train (ảnh/s) | Epoch (s) | Inference (ảnh/s) | p95/batch (ms) | Cold start (s) | Loss cuối epoch¹ |
|---|---:|---:|---:|---:|---:|---:|---:|
| [baseline](../../results/s1/bench_baseline.json) | 16 | 692 | 14,45 | 1.389 | 5,50 | 0,202 | 1,865 |
| [preresize](../../results/s1/bench_preresize.json) | 16 | 1.052 | 9,51 | 3.310 | 3,43 | 0,165 | 1,859 |
| [gpu-norm](../../results/s1/bench_gpu-norm.json) | 16 | 1.117 | 8,95 | 3.443 | 4,71 | 0,182 | 1,904 |
| [batch64](../../results/s1/bench_batch64.json) | 64 | 2.391 | 4,18 | 9.796 | 5,33 | 0,168 | 1,619 |

¹ Trung bình loss của 20% số bước cuối epoch. Throughput inference tính trên toàn bộ vòng lặp đọc và xử lý 2.000 ảnh. Đồng hồ p95 bắt đầu sau khi batch đã được chuyển lên GPU và kết thúc khi GPU xử lý xong `infer_step`. [Cách benchmark đo thời gian](../../lab/s1/bench.py)

## Baseline · thời gian một bước train

Profile ghi nhận 5,82 ms chờ batch tiếp theo và 17,01 ms cho đoạn chuyển dữ liệu sang GPU, tính loss, lan truyền ngược, cập nhật trọng số và đồng bộ. Như vậy chờ batch chiếm khoảng 25,5% tổng hai khoảng thời gian. Đoạn 17,01 ms gộp nhiều tác vụ, nên riêng profile này chưa đủ để quy toàn bộ thời gian đó cho phép tính trên GPU. [Profile baseline](../../results/s1/profile_baseline_summary.json)

## Lượt 1 · resize ảnh khi tạo dataset

Ở baseline, CPU resize từng ảnh từ 32×32 lên 64×64 trong lúc lấy mẫu. Commit `b04f922` chuyển phép resize sang lúc khởi tạo dataset. Cùng batch 16 và 625 bước train, một epoch giảm từ 14,45 xuống 9,51 giây. Inference tăng từ 1.389 lên 3.310 ảnh/s.

Thời điểm bắt đầu đo giải thích một phần mức tăng này. Benchmark tạo DataLoader trước khi bấm giờ train, nên thời gian resize ban đầu nằm ngoài 9,51 giây. Phép đo cho thấy vòng lặp chạy nhanh hơn khi ảnh đã sẵn sàng. Muốn biết tổng thời gian từ lúc mở dataset đến hết epoch đầu tiên, cần bấm giờ cả khâu khởi tạo.

## Lượt 2 · chuyển chuẩn hóa sang GPU

Sau `preresize`, CPU vẫn chuẩn hóa từng ảnh rồi chuyển tensor float32 sang GPU. Commit `ab54bb7` giữ ảnh ở dạng uint8 khi truyền và chuẩn hóa theo batch trên GPU. Cùng số pixel, phần dữ liệu ảnh cần truyền giảm từ bốn byte xuống một byte mỗi giá trị. Lượt này cũng bật pinned memory và truyền non-blocking, nên mức tăng đo được phản ánh cả nhóm thay đổi.

So với `preresize`, throughput train tăng 6,2% và inference tăng 4,0%. Tuy nhiên, thay đổi này **không giúp giảm p95**: ở cùng batch 16, p95 tăng từ 3,43 lên 4,71 ms. Điều này phù hợp với cách đặt đồng hồ. Ở lượt trước, CPU đã chuẩn hóa ảnh trước khi đo thời gian xử lý batch. Sang `gpu-norm`, phép chuẩn hóa nằm trong `infer_step` và được tính vào p95. Mỗi cấu hình mới có một lượt đo, nên chưa thể quy chính xác bao nhiêu trong chênh lệch 1,28 ms cho riêng phép chuẩn hóa.

## Lượt 3 · tăng batch từ 16 lên 64

Commit `efbe26c` tăng batch cho cả train và inference, giữ nguyên cách chuẩn hóa của lượt trước. Cùng 10.000 ảnh train, số bước cập nhật giảm từ 625 xuống 157 và thời gian epoch giảm từ 8,95 xuống 4,18 giây. Loss trung bình cuối epoch là 1,619, dưới ngưỡng bảo vệ khoảng 2,145 của benchmark. Số bước cập nhật khác nhau giữa hai lượt, vì vậy cần một phép đánh giá riêng để kết luận về chất lượng mô hình.

Inference tăng từ 3.443 lên 9.796 ảnh/s, tương đương 2,85 lần. P95 tăng từ 4,71 lên 5,33 ms khi một batch đầy chứa số ảnh gấp bốn lần. Batch lớn xử lý được nhiều ảnh hơn trong mỗi lần gọi model. Với dịch vụ nhận ảnh lẻ, 5,33 ms chỉ mô tả phần xử lý batch đã sẵn sàng. Để đánh giá độ trễ người dùng còn phải đo thời gian yêu cầu chờ gom batch.

## Lượt dùng cho phần cluster và thiết kế

Bản export chọn `batch64` theo throughput cao nhất đã đo. So với baseline, train nhanh 3,46 lần và inference nhanh 7,05 lần. Hai đầu vào cho các phần sau là throughput **9.796,29 ảnh/s** ở batch 64 và cold start **0,16798 giây** theo định nghĩa của benchmark. [Kết quả đã export](../../results/s1.json)

Codex soạn phần diễn giải sau khi các lượt đo hoàn tất, dựa trên JSON gốc, mã benchmark và các commit pipeline. Repo có profile baseline được ghi trước các commit tối ưu. Các giả thuyết về nguyên nhân ở trên là phân tích hồi cứu.
