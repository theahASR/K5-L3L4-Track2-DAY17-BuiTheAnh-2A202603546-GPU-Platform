# Tiến độ Lab 17

| Checkpoint | Bằng chứng hiện có | Việc còn lại |
|---|---|---|
| CP1 · Môi trường | [MSSV](student.txt), [GPU](../results/env.json), [laptop](../results/local.json). Python, spawn và IO đều đạt. | Đã xong bước chuẩn bị. |
| CP2 · Một GPU | [Baseline, profile và ba lượt tối ưu](../results/s1/), [export batch64](../results/s1.json), [STACK](s1/STACK.md) và [bản phân tích do Codex soạn](s1/OPTIMISE.md). | Học viên tự viết phần phân tích nộp theo quy định của lab. |
| CP3 · Matrix | [Dự đoán do AI đề xuất](s2/predictions.yaml) đã commit trước khi đo. Spawn chạy sạch, [matrix](../results/s2/matrix.json) đạt 12/12; lượt scaling lặp cho s ≈ 0,56. | Học viên xem lại [cách fit và giới hạn](s2/FINDINGS.md). |
| CP4 · Cluster | [Export S2](../results/s2.json) có đủ matrix, scaling, shard và hai policy. Cả 6.000 kiện được xử lý đúng một lần; p95 chờ CPU/queue là 109/1 giây. | Học viên tự viết phần giải thích nộp theo quy định của lab. |
| CP5 · Thiết kế | Có [thiết kế tham khảo](s3/DESIGN.md), [sizing](s3/design.yaml), [hai manifest](s3/manifests/) và [báo cáo tổng hợp có ghi nguồn AI](../report/individual/2A202603546_BuiTheAnh.md). | Học viên xác nhận thông tin cá nhân, đối chiếu quy định dùng AI, tự hoàn thiện phần nộp và nộp trên LMS. |

`status` ghi nhận 14/14 mục; `s3 check` đạt 19/19. [Điểm thực hành công khai](../results/score_public.json) là 67/67 điểm script. Các phép đo GPU/CPU dùng dữ liệu gốc, còn thiết kế dịch vụ chỉ được kiểm tra tĩnh. Phần TA và vấn đáp đang chờ chấm.
