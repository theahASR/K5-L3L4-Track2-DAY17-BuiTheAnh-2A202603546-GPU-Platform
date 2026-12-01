# Tiến độ Lab 17

| Checkpoint | Bằng chứng hiện có | Việc còn lại |
|---|---|---|
| CP1 · Môi trường | [MSSV](student.txt), [GPU](../results/env.json), [laptop](../results/local.json). Python, spawn và IO đều đạt. | Đã xong bước chuẩn bị. |
| CP2 · Một GPU | [Baseline, profile và ba lượt tối ưu](../results/s1/). [Bản export](../results/s1.json) lấy từ `batch64`, lượt có throughput cao nhất đã đo. | Học viên tự viết `s1/STACK.md` và `s1/OPTIMISE.md`, gồm bằng chứng cho một thay đổi không giúp đạt mục tiêu đã đặt. |
| CP3 · Matrix | Laptop gợi ý 8 worker. | Chọn số worker, tự ghi và commit chín dự đoán trước matrix. Sau đó kiểm tra spawn, matrix và đường scaling. |
| CP4 · Cluster | Đã có cold start trong bản export S1. | Kiểm tra shard, đo hai policy, export S2 và hoàn thiện FINDINGS. |
| CP5 · Thiết kế | Đã có mẫu báo cáo mang tên học viên. | Hoàn thiện thiết kế, manifest, báo cáo và [checklist nộp bài](../SUBMISSION.md). |

Sau lượt `batch64`, `status` ghi nhận 6/14 mục. [Bản tự chấm](../results/score_public.json) ghi nhận 25/25 điểm script S1 và 25/67 điểm script toàn lab. Phần TA đang chờ chấm.
