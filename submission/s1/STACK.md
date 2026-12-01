# Stack GPU của lượt đo S1

Môi trường chạy là Linux x86_64 với Python 3.13.16. PyTorch ghi nhận `cuda_available = true`. Các giá trị dưới đây lấy từ [kết quả kiểm tra môi trường GPU](../../results/env.json).

```text
PyTorch 2.14.1+cu130
    ↓
CUDA 13.0 theo torch.version.cuda · cuDNN 92800 theo PyTorch
    ↓
Driver NVIDIA 580.82.07
    ↓
Tesla T4 · compute capability 7.5 (sm_75) · 15.360 MiB
```

## Hai tình huống giả định

**1. Driver quá cũ cho CUDA runtime của wheel PyTorch.** Nếu driver thấp hơn mức tối thiểu mà runtime yêu cầu, lỗi xảy ra giữa CUDA runtime và driver NVIDIA. Chẳng hạn, khi PyTorch cấp phát tensor đầu tiên trên GPU, runtime cần khởi tạo CUDA qua driver. Bước này có thể thất bại với mã `cudaErrorInsufficientDriver` (35) và thông báo `CUDA driver version is insufficient for CUDA runtime version`. [Mã lỗi CUDA Runtime của NVIDIA](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-runtime-api/group__CUDART__TYPES.html)

**2. Image chỉ chứa kernel biên dịch cho `sm_90`.** Tesla T4 trong lượt đo có compute capability 7.5 (`sm_75`). Khi ứng dụng gọi kernel, CUDA cần chọn mã máy mà T4 thực thi được. Nếu image chỉ chứa mã máy `sm_90` và không kèm mã trung gian PTX tương thích để driver biên dịch cho T4, lệnh gọi kernel sẽ thất bại với `cudaErrorNoKernelImageForDevice` (209). Để chạy trên T4, có thể build lại kernel với mã máy cho `sm_75`. [Mã lỗi CUDA Runtime của NVIDIA](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-runtime-api/group__CUDART__TYPES.html)
