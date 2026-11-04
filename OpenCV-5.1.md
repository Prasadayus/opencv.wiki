OpenCV 5.1.0 has been released.

:hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version510).

OpenCV 4.x -> 5.x migration guide: https://github.com/opencv/opencv/wiki/OpenCV-4-to-5-migration

Highlights:

- DNN: the new engine is now the only DNN engine. It handles all ONNX and TFLite models and passes 83.9% of the ONNX backend scoreboard.
- DNN: the new engine runs on CUDA, including cuDNN JIT and CUDA Graph replay. ResNet-50 takes 0.80 ms on RTX PRO 6000 Blackwell vs 0.88 ms with the ONNX Runtime CUDA execution provider [#30439](https://github.com/opencv/opencv/issues/30439).
- DNN: better LLM and VLM support: `Net::reserveKVCache()` (up to 4.95x faster token generation), WordPiece and Unigram tokenizers, rotary GroupQueryAttention, MatMulNBits, FP8/FP4/INT4/E8M0 data types and memory-mapped external weights.
- DNN: faster CPU inference from reworked layer fusion, int8 kernels (DenseNet121 int8 7.4x faster), LSTM (CRNN 17.5 ms to 2.8 ms) and ConvTranspose (SAM2 decoder 68.5 ms to 36.8 ms).
- Core: new broadcasting element-wise engine with `cv::texpr` fused expressions, FP8 `Mat` depths, N-D `concat`/`split`/`slice`/`reduce`/`squeeze` API, rewritten DFT/DCT, `cv::linearAssignment()` and CUDA-backed `UMat` allocator.
- Imgproc: text rendering based on HarfBuzz with correct shaping of complex scripts, `cv::alphaComposite` with Porter-Duff operators, Oklab color conversions, IPP integration moved into HAL.
- 3D and Features: OpenGL visualizer `cv::viz3d`, 3D Gaussian Splatting, point cloud processing, monocular visual odometry, `cv::XFeat`, OpenCL SIFT and LightGlue with DISK features.
- VideoIO and Imgcodecs: camera enumeration API, VideoWriter bitrate/CRF/preset/GOP controls, FFmpeg 9 support, 16-bit AVIF, TIFF compression level.
- Python: exact bfloat16 and float8 NumPy dtypes through ml_dtypes.
- Platforms: Windows on ARM improvements (ArmPL HAL, NEON code paths for functions without IPP, clang-cl build) and wide RISC-V RVV coverage across core, imgproc, video and DNN.

**NOTE:** The classic DNN engine and the TensorFlow importer have been removed. Code that passes `ENGINE_CLASSIC` or `ENGINE_NEW` has to use `ENGINE_AUTO`, `ENGINE_OPENCV` or `ENGINE_ORT` instead, and TensorFlow models have to be converted to ONNX. Other behavior changes are listed in the "Migration notes" part of the change log.

**NOTE:** The Windows-on-Arm issue with PPL auto-partitioning mentioned in the 5.0.0 release notes has been fixed [#29833](https://github.com/opencv/opencv/issues/29833), building with OpenMP is no longer required as a workaround.
