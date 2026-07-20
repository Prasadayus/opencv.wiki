Previous Change Logs:
* [OpenCV v2.2-v4.10](OpenCV-Change-Logs-v2.2%E2%80%90v4.10)
* [OpenCV v1.0-v2.1](OpenCV-Change-Logs-v1.0%E2%80%90v2.1)

version:4.14.0
--------------

*July, 2026*

- Core module:
    - Fixed copyTo on empty fixed-type matrices [#28371](https://github.com/opencv/opencv/issues/28371)
    - Improved precision of RotatedRect::points [#28381](https://github.com/opencv/opencv/issues/28381)
    - Fixed UB in cv::error when breakOnError set to true [#28446](https://github.com/opencv/opencv/issues/28446)
    - Fixed cv::mul overflow for U16 type [#28579](https://github.com/opencv/opencv/issues/28579)
    - Revert "Disable IPP with AVX512 in cv::compare because of performance regression" [#28587](https://github.com/opencv/opencv/issues/28587)
    - Fixed UBSan function pointer type mismatch in countNonZero [#28581](https://github.com/opencv/opencv/issues/28581)
    - Fixed heap-buffer-overflow in YAML parseKey for empty keys [#28620](https://github.com/opencv/opencv/issues/28620)
    - Optimized flip Horizontal [#28614](https://github.com/opencv/opencv/issues/28614)
    - Added AVX VNNI support [#28684](https://github.com/opencv/opencv/issues/28684)
    - Fixed meanStdDev on Windows for ARM [#28739](https://github.com/opencv/opencv/issues/28739)
    - Added NEON implementation for rotate function [#28609](https://github.com/opencv/opencv/issues/28609)
    - Fixed inplace transpose race by enforcing LLSS ordering via local barrier in OpenCL [#28686](https://github.com/opencv/opencv/issues/28686)
    - Fixed incorrect results for in-place flip on strict OpenCL implementations [#28813](https://github.com/opencv/opencv/issues/28813)
    - Added platform-specific SIMD for cv::reduce REDUCE_SUM [#28782](https://github.com/opencv/opencv/issues/28782)
    - Implemented safe handling of compressed file level extension (.gz[0-9]) [#28923](https://github.com/opencv/opencv/issues/28923)
    - Extended AutoBuffer to mimic std::vector [#28909](https://github.com/opencv/opencv/issues/28909) and use it more [#28907](https://github.com/opencv/opencv/issues/28907)
    - Fixed signed overflow UB in Point/Point3i::dot() [#28959](https://github.com/opencv/opencv/issues/28959)
    - Added SIMD intrinsics support for norm_mask function [#28610](https://github.com/opencv/opencv/issues/28610)
    - Add ARMPL support for DFT Function [#28664](https://github.com/opencv/opencv/issues/28664)
    - Implemented OpenCL kernel for UMat::diag to avoid aliasing races [#28897](https://github.com/opencv/opencv/issues/28897)
    - Optimized norm with RVV HAL [#29057](https://github.com/opencv/opencv/issues/29057)
    - Deprecateed MatCommaInitializer_ [#29060](https://github.com/opencv/opencv/issues/29060)
    - Fixed v_matmul/v_matmuladd scalable semantics and expand lane-group test coverage [#29080](https://github.com/opencv/opencv/issues/29080)
    - Siwtched to better Durand-Kerner initialization in solvePoly [#29109](https://github.com/opencv/opencv/issues/29109)
    - Fixed numerical instability and out-of-bounds store in VBLAS SIMD [#29141](https://github.com/opencv/opencv/issues/29141)
    - Added convertScale data type conversions to RVV HAL [#29174](https://github.com/opencv/opencv/issues/29174)
    - Fixed inverted continuity check in cvReshapeMatND() [#29132](https://github.com/opencv/opencv/issues/29132)
    - Fixed memory leak in OpenCL extensions gathering [#28981](https://github.com/opencv/opencv/issues/28981)
    - Added check to reject nd-matrix dim count above CV_MAX_DIM in FileStorage read [#29301](https://github.com/opencv/opencv/issues/29301)
    - Moved IPP math functions from core module to HAL [#29306](https://github.com/opencv/opencv/issues/29306)
    - parallelize sort_ using parallel_for_ [#29192](https://github.com/opencv/opencv/issues/29192)
    - Fixed potential stack overflow in FileStorage [#29348](https://github.com/opencv/opencv/issues/29348)
    - Vectorizeed meanStdDev [#29339](https://github.com/opencv/opencv/issues/29339)
    - FileStorage reads integers above INT_MAX into float/double without truncation [#29368](https://github.com/opencv/opencv/issues/29368)
    - Optimized minMaxIdx/minMaxLoc [#29340](https://github.com/opencv/opencv/issues/29340)
    - Added fast-path transposeND for identity and 2D transpose orders [#29172](https://github.com/opencv/opencv/issues/29172)
    - Migrateed MomentsInTile_SIMD<ushort> to universal:scalable intrinsics [#28881](https://github.com/opencv/opencv/issues/28881)
    - Fixed Unicode temp path handling on Windows [#28935](https://github.com/opencv/opencv/issues/28935)
    - Vectorized cv::reduce [#27510](https://github.com/opencv/opencv/issues/27510)
    - Enabled ipp calls for sort and sortIdx [#29477](https://github.com/opencv/opencv/issues/29477)
    - Fixed use-after-scope when Mat::mul() is given a scalar [#29447](https://github.com/opencv/opencv/issues/29447)
    - Optimized countNonZero [#29390](https://github.com/opencv/opencv/issues/29390)
    - Enabled AVX-512 dispatch for sum [#29400](https://github.com/opencv/opencv/issues/29400)
    - SIMD optimizations for norm, distance and Hamming APIs [#29335](https://github.com/opencv/opencv/issues/29335)
    - Optimized gemm implementation with Universal SIMD [#29242](https://github.com/opencv/opencv/issues/29242)
    
- Imgproc module:
    - Added findTRUContours - lock-free parallel contour extraction [#28773](https://github.com/opencv/opencv/issues/28773), [#29167](https://github.com/opencv/opencv/issues/29167), [#29461](https://github.com/opencv/opencv/issues/29461)
    - Fixed race condition in GaussianBlur [#28372](https://github.com/opencv/opencv/issues/28372)
    - BilateralFilter optimization for AVX512 [#28401](https://github.com/opencv/opencv/issues/28401)
    - MedianBlur improvement with AVX512 [#28394](https://github.com/opencv/opencv/issues/28394)
    - Fixed integer overflow in medianBlur [#28386](https://github.com/opencv/opencv/issues/28386)
    - Fixed Laplacian kernel precision for double inputs [#28489](https://github.com/opencv/opencv/issues/28489)
    - Fixed minEnclosingCircle O(n^3) worst case by adding Welzl shuffle [#28548](https://github.com/opencv/opencv/issues/28548)
    - Added SIMD support for distance transform function [#28636](https://github.com/opencv/opencv/issues/28636)
    - Fixed fitEllipseDirect/AMS determinant threshold for near-circular data [#28628](https://github.com/opencv/opencv/issues/28628)
    - Optimized tiled parallel box filter with TLS buffers and custom border fill [#28830](https://github.com/opencv/opencv/issues/28830)
    - Fixed ROI handling in 2D-tiled parallel execution in FilterEngine [#29159](https://github.com/opencv/opencv/issues/29159)
    - Fixed Apple conversions build without AVFoundation [#29138](https://github.com/opencv/opencv/issues/29138)
    - Fixed floodFill simple path [#29187](https://github.com/opencv/opencv/issues/29187)
    - Speed up first BGR2Lab and BGR2Luv call by building the color LUT faster [#29253](https://github.com/opencv/opencv/issues/29253)
    - Fixed missing tipLength validation in arrowedLine [#29191](https://github.com/opencv/opencv/issues/29191)
    - Optimized EMD (Earth Mover's Distance) solver performance [#29194](https://github.com/opencv/opencv/issues/29194)
    - Improved Parallelism and Memory Access Efficiency for Hough Transform Accumulator [#29059](https://github.com/opencv/opencv/issues/29059)
    - Fixed remap nearest rounding [#29145](https://github.com/opencv/opencv/issues/29145)
    - Fixed matchTemplate TM_SQDIFF precision loss for CV_8U images [#29096](https://github.com/opencv/opencv/issues/29096)
    - Improved color convert and AVX512 dispatch added [#28992](https://github.com/opencv/opencv/issues/28992)
    - Optimized LUT and equalizeHist with SIMD [#29250](https://github.com/opencv/opencv/issues/29250)
    - Optimized remap interpolation [#29507](https://github.com/opencv/opencv/issues/29507)
    - Optimized PyrDown [#28650](https://github.com/opencv/opencv/issues/28650)
    - Fixed IPP warpAffine [#28562](https://github.com/opencv/opencv/issues/28562)
    - Disabled ipp path for 32FC1 in ipp_hal_warpPerspective
    - Disabled IPP implementation for warpPerspective F32C4 as it triggers exception on Windows [#29490](https://github.com/opencv/opencv/issues/29490)
    - Restored IPP integration for Sobel and Schaar [#29328](https://github.com/opencv/opencv/issues/29328)
    - Extracted following IPP integrations as HAL: resize [#29374](https://github.com/opencv/opencv/issues/29374), cvtColor [#29397](https://github.com/opencv/opencv/issues/29397), calcHist [#29511](https://github.com/opencv/opencv/issues/29511), distanceTransform [#29463](https://github.com/opencv/opencv/issues/29463), threshold [#29491](https://github.com/opencv/opencv/issues/29491), Canny [#29434](https://github.com/opencv/opencv/issues/29434)
    
    - Filter2D IPP migration to HAL for 4.x [#29427](https://github.com/opencv/opencv/issues/29427)
    - Extracted IPP integration as HAL function for box_filter [#29420](https://github.com/opencv/opencv/issues/29420)
    - Moved IPP-based Sobel and Scharr to HAL [#29417](https://github.com/opencv/opencv/issues/29417)
    
    - Made RVV HAL resize bit-exact for 8U INTER_LINEAR [#29473](https://github.com/opencv/opencv/issues/29473)
    - Added Laplacian hal for riscv-rvv: [#28887](https://github.com/opencv/opencv/issues/28887)
    - Added RVV HAL for spatialGradient [#29062](https://github.com/opencv/opencv/issues/29062)
    - Re-enabled RVV integral for safe cases [#29163](https://github.com/opencv/opencv/issues/29163)
    - hal/riscv-rvv: Fix test failures on hardware that implements tail-agnostic as all 1s [#28375](https://github.com/opencv/opencv/issues/28375)
    
- Imgcodecs module:
    - Allow TIFF compression schemes for 32F [#28785](https://github.com/opencv/opencv/issues/28785)
    - imgcodecs: fix integer overflow in BMP and SunRaster decoders [#28379](https://github.com/opencv/opencv/issues/28379)
    - imgcodecs(webp): improve IMWRITE_WEBP_LOSSLESS_MODE to support exact lossless compression [#28519](https://github.com/opencv/opencv/issues/28519)
    - Fix invalid PAM decoding [#28753](https://github.com/opencv/opencv/issues/28753), [oss-fuzz 497290557](https://issues.oss-fuzz.com/issues/497290557)
    - Added support for cICP metadata in imreadWithMetadata() [#28615](https://github.com/opencv/opencv/issues/28615)
    - Fixed JPEG chroma configuration & Standardize component settings [#28667](https://github.com/opencv/opencv/issues/28667)
    - Fixed UBSan load-invalid-value in SunRasterDecoder::readHeader [#29151](https://github.com/opencv/opencv/issues/29151)
    - Improved EXIF profile handling [#29295](https://github.com/opencv/opencv/issues/29295), [#29322](https://github.com/opencv/opencv/issues/29322)
    - Fixed out-of-bounds write when reading 2-channel PAM [#29296](https://github.com/opencv/opencv/issues/29296)
    
- Flann module:
    - Helped compiler vectorize loops in meanSplit [#28545](https://github.com/opencv/opencv/issues/28545)
    - Fixed Index::radiusSearch output size mismatch [#28990](https://github.com/opencv/opencv/issues/28990)
    - Used per-thread storage for heap pool to remove lock contention [#29346](https://github.com/opencv/opencv/issues/29346)
    - Bound kd-tree node indices when loading a saved flann index [#29503](https://github.com/opencv/opencv/issues/29503)
    
- Features2d module:
    - Added missing KAZE DIFF_CHARBONNIER support [#28324](https://github.com/opencv/opencv/issues/28324)
    - Added OpenCL acceleration for BFMatcher cross-check [#28735](https://github.com/opencv/opencv/issues/28735)
    - OpenCL BFMatcher optimization for crosscheck case [#28828](https://github.com/opencv/opencv/issues/28828)
    - Added OpenCL support for AKAZE features [#28879](https://github.com/opencv/opencv/issues/28879)
    - Optimized FAST for RISC-V RVV [#28938](https://github.com/opencv/opencv/issues/28938), [#29197](https://github.com/opencv/opencv/issues/29197)
    - Improved detectors parameter validation [#29201](https://github.com/opencv/opencv/issues/29201)
    - Fixed UB left-shift of negative value in BRISK subpixel2D [#29240](https://github.com/opencv/opencv/issues/29240)
    
- Objdetect module:
    - Fix ~0.5px systematic offset in CharucoDetector subpixel refinement [#28380](https://github.com/opencv/opencv/issues/28380)
    - Optimize duplicated computation in QR code error correction [#28460](https://github.com/opencv/opencv/issues/28460)
    - Identify ArUco markers based on threshold to reduce false positives [#28289](https://github.com/opencv/opencv/issues/28289)
    - Rewrite getBitsFromByteList to avoid harmless buffer overflow [#28814](https://github.com/opencv/opencv/issues/28814)
    - Clear stale outputs in CharucoDetector::detectDiamonds [#28818](https://github.com/opencv/opencv/issues/28818)
    - Fixed ArUco maxCorrectionBits in predefined dictionaries [#29034](https://github.com/opencv/opencv/issues/29034)
    - Use validBitIdThreshold for Aruco refineDetectedMarkers [#29252](https://github.com/opencv/opencv/issues/29252)
    - Fixed speed regression in Aruco identify [#29267](https://github.com/opencv/opencv/issues/29267)
    - Optimized ArUco to get border errors in one pass for both normal and inverted markers [#29329](https://github.com/opencv/opencv/issues/29329)
    - Bound alphanumeric values in qr decodeAlpha before map lookup [#29378](https://github.com/opencv/opencv/issues/29378)
    - Bound marker string length in aruco readDictionary [#29539](https://github.com/opencv/opencv/issues/29539)
    
- DNN module: 
    - TopK layer K boundary check allows K == input_dim [#28467](https://github.com/opencv/opencv/issues/28467)
    - Parallelized Resize layer implementation [#28510](https://github.com/opencv/opencv/issues/28510)
    - Parallelize Slice layer implementation (4.x) [#28511](https://github.com/opencv/opencv/issues/28511)
    - Fixed Squeeze to remove all size-1 dims when axes is empty [#28425](https://github.com/opencv/opencv/issues/28425)
    - Fixed OpenVINO 2026 build failure due to ov::Tensor::data() const change [#28592](https://github.com/opencv/opencv/issues/28592)
    - Bound einsum subscript index before reading input shape [#29418](https://github.com/opencv/opencv/issues/29418)
    - DNN/ONNX: Preserve axis attribute in GatherCastSubgraph fusion [#28643](https://github.com/opencv/opencv/issues/28643)
    - Fixed Resize initNgraph for two-input case [#28724](https://github.com/opencv/opencv/issues/28724)
    - Fixed BatchNorm bias blob index in validation [#28701](https://github.com/opencv/opencv/issues/28701)
    - Fixed Flatten axis=rank bug [#28816](https://github.com/opencv/opencv/issues/28816)
    - Enable 1D int8 AvgPool with OpenVINO with 2025.3 [#28961](https://github.com/opencv/opencv/issues/28961)
    - Vectorize SigmoidFunctor using universal intrinsics [#28999](https://github.com/opencv/opencv/issues/28999)
    - Fixed RandomNormalLike [#29081](https://github.com/opencv/opencv/issues/29081)
    - Added SIMD imp for transcendental activation layers (15 functors) [#2937](https://github.com/opencv/opencv/issues/2937)
    - Bound tile axis and repeats length in onnx parseTile [#29345](https://github.com/opencv/opencv/issues/29345)
    - Added RVV LMUL=1 kernel for convBlock_F32 (ConvolutionLayer, rv64gcv) [#29405](https://github.com/opencv/opencv/issues/29405)
    - Added DynamicQuantizeLinear ONNX layer support [#29018](https://github.com/opencv/opencv/issues/29018)
    
- Calib3d:
    - Optimize calibrateCamera with Schur‑complement LM and parallel Jacobian accumulation [#28461](https://github.com/opencv/opencv/issues/28461)
    - Fixed potential crash in FMEstimatorCallback::runKernel if solveCubic cannot find solution [#28361](https://github.com/opencv/opencv/issues/28361)
    - docs(calib3d): clarify coordinate systems in projectPoints, undistort Points, and fisheye::undistortPoints [#28333](https://github.com/opencv/opencv/issues/28333)
    - Use Delaunay triangulation in computeRNG for findCirclesGrid [#29117](https://github.com/opencv/opencv/issues/29117)
    
- Video module:
    - Optimized ScharrDeriv [#28632](https://github.com/opencv/opencv/issues/28632)
    - Added Multiscale ECC [#28802](https://github.com/opencv/opencv/issues/28802)
    - Added more optimizations for accumulate [#29094](https://github.com/opencv/opencv/issues/29094)
    
- VideoIO module:
    - Added alpha channel support to VideoWriter and VideoCapture [#28751](https://github.com/opencv/opencv/issues/28751), [#28788](https://github.com/opencv/opencv/issues/28788)
    - Replaced unnecessary get<double>() usage with integer types [#28499](https://github.com/opencv/opencv/issues/28499), [#28505](https://github.com/opencv/opencv/issues/28505)
    - Fix timestamp drift and color negotiation on Apple with GStreamer [#28535](https://github.com/opencv/opencv/issues/28535)
    - Fixed AvFoundation fractional fps seek [#28833](https://github.com/opencv/opencv/issues/28833)
    - Added CAP_PROP_IMAGE_SEQ_START open-only property for setting the first frame index when a VideoCap is opening with pattern [#28844](https://github.com/opencv/opencv/issues/28844)
    - Fixed crash in videoInput::start() when pVih is NULL in DSHOW backend [#28914](https://github.com/opencv/opencv/issues/28914)
    - Fixed heap-buffer-overflow in own MJPEG implementation [#29113](https://github.com/opencv/opencv/issues/29113)
    - Fixed SIGSEGV crash when releasing VideoWriter on iOS [#29359](https://github.com/opencv/opencv/issues/29359)
    - Fixed audio sample-rate validation and dropped last frame [#27438](https://github.com/opencv/opencv/issues/27438)
    
- Highgui module:
    - highgui(cocoa): fix moveWindow Y conversion when Dock is visible [#28576](https://github.com/opencv/opencv/issues/28576)
    -  Preserved UTF-8 window names in fallback paths with QT backend [#28880](https://github.com/opencv/opencv/issues/28880)
    
- ML module:
    - SIMD optimization for KNN brute-force findNearest distance [#29380](https://github.com/opencv/opencv/issues/29380)
    - SIMD optimization for SVM kernel reductions [#29404](https://github.com/opencv/opencv/issues/29404)
    
- G-API:
    - Added Universal Intrinsics SIMD for InRange kernel [#29008](https://github.com/opencv/opencv/issues/29008)
    - Optimized Fluid Select kernel using Universal Intrinsics [#29115](https://github.com/opencv/opencv/issues/29115)
    - Added u8 N-D mats onnx layout workaround [#29134](https://github.com/opencv/opencv/issues/29134)
    
- Python bindings:
    - Fixed tests with modern numpy [#28349](https://github.com/opencv/opencv/issues/28349), [#29122](https://github.com/opencv/opencv/issues/29122)
    - Fixed: mark distCoeffs, cameraMatrix as optional in calibrateCamera function [#28470](https://github.com/opencv/opencv/issues/28470)
    - Fixed inRange type signature to accept Scalar values [#28536](https://github.com/opencv/opencv/issues/28536)
    - Fixed HoughCircles Python return type to allow None in python [#28621](https://github.com/opencv/opencv/issues/28621)
    - Fixed segfault on 0-channel numpy array input [#28747](https://github.com/opencv/opencv/issues/28747)
    - Add context manager compatibility for VideoCapture and VideoWriter [#28967](https://github.com/opencv/opencv/issues/28967)
    - Fixed python wrapper around ECCParameters to include itersPerLevel [#29148](https://github.com/opencv/opencv/issues/29148)
    
- Build:
    - Fixed build for Power achitecture with SIMD [#28345](https://github.com/opencv/opencv/issues/28345), [#28552](https://github.com/opencv/opencv/issues/28552).
    - Fixed IPP management in HAL [#28332](https://github.com/opencv/opencv/issues/28332), [#29395](https://github.com/opencv/opencv/issues/29395), [#29462](https://github.com/opencv/opencv/issues/29462)
    - Enabled FP16 conversions in Windows on ARM configuration [#27897](https://github.com/opencv/opencv/issues/27897)
    - 3rdparty(itt): support LOONGARCH64 [#28439](https://github.com/opencv/opencv/issues/28439)
    - add NEON support for cvFloor in fast_math.hpp on Windows ARM [#28243](https://github.com/opencv/opencv/issues/28243)
    - Remove bitcode support from Apple framework build scripts [#28346](https://github.com/opencv/opencv/issues/28346)
    - Clean up stale typing stubs during incremental builds [#28665](https://github.com/opencv/opencv/issues/28665)
    - Fixed IPPIW binaries search [#28589](https://github.com/opencv/opencv/issues/28589), [#28608](https://github.com/opencv/opencv/issues/28608)
    - Fixed bundled protobuf headers being overridden by system-installed protobuf [#28745](https://github.com/opencv/opencv/issues/28745)
    - cmake: find and link libcblas separately for LAPACK/Generic [#28780](https://github.com/opencv/opencv/issues/28780)
    - js: fix Emscripten version detection and macro usage [#28902](https://github.com/opencv/opencv/issues/28902)
    - Modernized Doxygen comments to support for v1.15.0 [#28903](https://github.com/opencv/opencv/issues/28903)
    - Fixed Clp library detection for vcpkg on Windows [#28423](https://github.com/opencv/opencv/issues/28423)
    - Updateed IPP ICV integration to IPP 2026.0.0 (20260630) [#29437](https://github.com/opencv/opencv/issues/29437)
    - Updated KleidiCV to verison 26.03 [#28744](https://github.com/opencv/opencv/issues/28744)
    - Added Ubuntu 26.04 support [#28946](https://github.com/opencv/opencv/issues/28946)
    - Fixed OpenCV World module build with QT 5 [#28958](https://github.com/opencv/opencv/issues/28958)
    - Used Xcode DocC tool for buiding Apple platform docs + add quick-start tutorial [#28704](https://github.com/opencv/opencv/issues/28704)
    - Added support for reproducible builds by making host system version optional [#27961](https://github.com/opencv/opencv/issues/27961)
    - Relaxed CUDA version check to major.minor in OpenCVConfig [#28474](https://github.com/opencv/opencv/issues/28474)
    - Fixed macOS dynamic framework RPATH for relocatable install [#29396](https://github.com/opencv/opencv/issues/29396)
    - Enabled non-exact IPP optimizations if build-time algorithm hint allows it [#29431](https://github.com/opencv/opencv/issues/29431)
    
- Platforms:
    - Fixed resource leaks in Android Utils.java [#28698](https://github.com/opencv/opencv/issues/28698)
    - Fixed out-of-bounds read in WASM SIMD type conversion [#28397](https://github.com/opencv/opencv/issues/28397)
    - Fixed CMake crash when CUDA arch autodetection comes up empty [#28954](https://github.com/opencv/opencv/issues/28954)
    
- Applications:
    - Ignore exif orientation and add option for the calibration [#28644](https://github.com/opencv/opencv/issues/28644)

### Contributors

<details>
<summary>contributors</summary>

```
git shortlog --no-merges -ns 4.13.0..4.14.0
    35  Alexander Smorkalov
    19  Vincent Rabaud
    18  Madan mohan Manokar
    16  Kumataro
    10  uwezkhan
     7  Teddy-Yangjiale
     6  Adrian Kretz
     5  Andrei Fedorov
     4  Murat Raimbekov
     4  Pratham Kumar
     4  Samaresh Kumar Singh
     4  Uwez Khan
     4  pratham-mcw
     3  Akansha Mallick
     3  Akansha-977
     3  Anand Mahesh
     3  Anshu
     3  Jonas Perolini
     3  Maksim Shabunin
     3  Matt Van Horn
     3  Pierre Chatelier
     3  Prasad Ayush Kumar
     3  Rafael Muñoz Salinas
     3  Souriya Trinh
     3  Tonu Samuel
     3  ekharkov
     3  胡晨宇
     2  4ekmah
     2  Alex
     2  Fedorov, Andrey
     2  Hanbin Bae
     2  Ismail
     2  JoyBoy900908
     2  Michael Klatis
     2  Mulham Fetna
     2  Pavel Guzenfeld
     2  SamareshSingh
     2  Tiansuanyu
     2  WalkingDevFlag
     2  Yixuan Tang
     2  arshsmith
     2  ffccites
     2  gideok Kim
     2  jiajia Qian
     2  kjg0724
     2  nmizonov
     2  orbisai0security
     2  raimbekovm
     2  s-trinh
     2  熊阔豪
     1  ADITYA MISHRA
     1  Abhishek
     1  Abhishek Gola
     1  Ahmad
     1  Alex Wu
     1  Andrew Owens
     1  Andrew Yooeun Chun
     1  Anemptyship
     1  Anushka
     1  Arnesh Banerjee
     1  Arnie Chang
     1  Arths17
     1  Ayush Das
     1  CSBVision
     1  Chevi koren
     1  Connor Tench
     1  Denis Barucic
     1  Ding zhehao
     1  Dmitry Kurtaev
     1  Ebrahim Namdari
     1  Erellu
     1  FAN YUCHEN
     1  Fulnergy
     1  Giles Payne
     1  HAILOM ASEGEDE
     1  Igraine
     1  Ijtihed Kilani
     1  Jake Floch
     1  Jeevan Mohan Pawar
     1  Jesus Armando Anaya
     1  Jules
     1  Karnav Shah
     1  Kavyansh Tyagi
     1  Kevin Lin
     1  LHOOL1109
     1  Licardo_du
     1  LiuChenjiayi
     1  Luis Adame Rodríguez
     1  Lurie97
     1  MAAZIZ Adel Ayoub
     1  Mark Harfouche
     1  Muhammad Awais
     1  Nechama Krashinski
     1  Pranav Kaushik
     1  Prasadayus
     1  Primary-H
     1  Rishiii57
     1  Rohan Mistry
     1  Satge96
     1  Sergey Fedorov
     1  Shengyu Wu
     1  Shengyu-Wu
     1  Shrutikasri04
     1  Siddharth Panditrao
     1  Sikandar
     1  Siyu Wang
     1  Sofian Elmotiem
     1  Srujan rai
     1  Stephan T. Lavavej
     1  Timur Izmajlov
     1  Tõnu Samuel
     1  Varun Jaiswal
     1  Vigh Sebastian
     1  WITHOUTNAMESES
     1  Weixie Cui
     1  Yang Chao
     1  Yuantao Feng
     1  ZC
     1  ZIHAN DAI
     1  ZNNAXLRQ
     1  Ziyuan Li
     1  anushkagupta200615-jpg
     1  donotsleepy
     1  example
     1  hyndhavamahesh345
     1  jinbo
     1  kevinylin88
     1  kirilllapi
     1  manfred
     1  ozhanghe
     1  rajmahadev422
     1  rmsalinas
     1  sparklejin
     1  steaphenai
     1  usernotfound-101
     1  velonica0
     1  vrooomy
     1  yuomy
     1  yyyisyyy11
     1  정상원
```
</details>

version:5.0
-------------------

*June, 2026*

OpenCV 5.0 has been released: https://opencv.org/opencv-5/!

*ChangeLog is TBD*

Here is the [summary](https://github.com/opencv/opencv/wiki/OpenCV-5) and
the [migration guide](https://github.com/opencv/opencv/wiki/OpenCV-4-to-5-migration)

version:4.13.0
--------------

*December, 2025*

New Year update for OpenCV 4.x has been released.

- CVBenchmark
    - An unbiased CPU benchmark by OpenCV (https://github.com/opencv/cvbenchmark) that provides an evaluation of different CPUs in real-world computer vision and AI workloads is released.

- Core module:
    - Modified Input/OutputArray methods to handle 'std::vector<T>' or 'std::vector<std::vector<T>>' in more accurate way [#28242](https://github.com/opencv/opencv/issues/28242)
    - Made `cuda::GpuMatND` compatible with InputArray/OutputArray [#23913](https://github.com/opencv/opencv/issues/23913)
    - Forced output type for empty  matrices where it's defined in API [#27972](https://github.com/opencv/opencv/issues/27972)
    - Added `std::vector` length check Input/OutputArray [#27817](https://github.com/opencv/opencv/issues/27817)
    - Added 16-bit LUT and corresponding HAL entrypoint [#27890](https://github.com/opencv/opencv/issues/27890), [#27911](https://github.com/opencv/opencv/issues/27911)
    - Add `cv::Mat::copyAt` for for ROI operation [#27318](https://github.com/opencv/opencv/issues/27318)
    - Extended JSON support in cv::FileStorage: `null` parsing [#27579](https://github.com/opencv/opencv/issues/27579) and
    - Added support parsing null in JSON parser in cv::FileStorage [#27579](https://github.com/opencv/opencv/issues/27579) and back slash "\" support [#27587](https://github.com/opencv/opencv/issues/27587)
    - Fixed `cv::solveCubic` numerical instability via coefficient normalization [#28117](https://github.com/opencv/opencv/issues/28117)
    - Fixed tempfile race condition on Windows [#28087](https://github.com/opencv/opencv/issues/28087)
    - Restore parallel framework name on failure attempt [#27802](https://github.com/opencv/opencv/issues/27802)
    - Dropped OPENCV_FOR_OPENMP_DYNAMIC_DISABLE environment variable in favor of standard OMP_DYNAMIC [#28122](https://github.com/opencv/opencv/issues/28122)
    - Enabled fp16 conversions, but disabled NEON FP16 arithmetics on Windows for ARM [#27897](https://github.com/opencv/opencv/issues/27897)
    - Fixed dot product accumulation causing NORM test failures on Windows ARM64 [#28211](https://github.com/opencv/opencv/issues/28211)
    - Added several performance optimizations for Windows on ARM: [#27575](https://github.com/opencv/opencv/issues/27575), [#27596](https://github.com/opencv/opencv/issues/27596)
    - Fixed missing vec_cvfo on IBM POWER9 due to unavailable VSX float64 conversion [#27990](https://github.com/opencv/opencv/issues/27990)
    - Fix in-place flip in HAL for RISC-V RVV [#28180](https://github.com/opencv/opencv/issues/28180)
    - Added inRange HAL entry point [#27854](https://github.com/opencv/opencv/issues/27854)
    - Disabled IPP with AVX512 in cv::compare because of performance regression [#28311](https://github.com/opencv/opencv/issues/28311)

- Imgproc module:
    - Added Iterative Phase Correlation [#28146](https://github.com/opencv/opencv/issues/28146), [paper](https://iopscience.iop.org/article/10.3847/1538-4365/ab63d7)
    - Added `cv::minEnclosingConvexPolygon` [#27369](https://github.com/opencv/opencv/issues/27369)
    - Improved near-zero convexity handling in `cv::convexHull` [#28043](https://github.com/opencv/opencv/issues/28043)
    - Kept `cv::convexHull` output indices monotone if possible [#28163](https://github.com/opencv/opencv/issues/28163)
    - Fixed overflow in connected components [#27582](https://github.com/opencv/opencv/issues/27582)
    - Corrected `cv::minAreaRect` to follow documentation (force angle to range [-90, 0)) [#28051](https://github.com/opencv/opencv/issues/28051). Versions of OpenCV with different angle range are 4.5.1-4.12.0. Expected angle range documented first time in 4.12.0 release.
    - Increased minAreaRect accuracy with doubles [#28149](https://github.com/opencv/opencv/issues/28149)
    - Added `cv::CLAHE::BitShift` option [#28014](https://github.com/opencv/opencv/issues/28014)
    - Fixed `cv::minEnclosingCircle` [#27904](https://github.com/opencv/opencv/issues/27904), [#27914](https://github.com/opencv/opencv/issues/27914)
    - Fixed standard `cv::HoughLines` output shift for rho. [#27992](https://github.com/opencv/opencv/issues/27992)
    - Fixed LINE_4/LINE_8 swap in `cv::drawContours` [#28088](https://github.com/opencv/opencv/issues/28088)
    - Fixed bug in approxPolyDP: calculate distance to a segment, not to a line [#28119](https://github.com/opencv/opencv/issues/28119)
    - Various performance optimizations for Gaussian Blur, including AVX512 [#27795](https://github.com/opencv/opencv/issues/27795) and blur [#27822](https://github.com/opencv/opencv/issues/27822), bilateralFilter [#27433](https://github.com/opencv/opencv/issues/27433).
    - Added CV_SIMD_SCALABLE branch to pointSetBoundingRect [#27479](https://github.com/opencv/opencv/issues/27479)
    - Added Canny, Scharr and Sobel for riscv-rvv hal [#27378](https://github.com/opencv/opencv/issues/27378)
    - Optimized `ThickLine()` for distant points [#27366](https://github.com/opencv/opencv/issues/27366)
    - Fixed heap-buffer-overflow in stackBlur [#28233](https://github.com/opencv/opencv/issues/28233) [#28250](https://github.com/opencv/opencv/issues/28250)
    - Fixed the out-of-bounds read in cv::bilateralFilter for 32f images [#28259](https://github.com/opencv/opencv/issues/28259)
    - Fixed memory leak in ipp_warp function [#27532](https://github.com/opencv/opencv/issues/27532)
    - Set limitation to IPP Bilateral Filter tiles number to avoid too small tiles [#27720](https://github.com/opencv/opencv/issues/27720)
    - Fixed incorrect implementation of multi-threaded call for warp perspective in IPP HAL [#27903](https://github.com/opencv/opencv/issues/27903)
    - Added stateless HAL for filters and morphology [#28208](https://github.com/opencv/opencv/issues/28208)

- Imgcodecs module:
    - Extended metadata support in Jpeg (ICCP and XMP) [#27583](https://github.com/opencv/opencv/issues/27583), PNG and WebP [#27503](https://github.com/opencv/opencv/issues/27503), cICP field in PNG [#27741](https://github.com/opencv/opencv/issues/27741), AVIF (XMP) [#27506](https://github.com/opencv/opencv/issues/27506), [#28072](https://github.com/opencv/opencv/issues/28072).
    - Added OpenEXR multispectral read/write support [#27485](https://github.com/opencv/opencv/issues/27485)
    - Added strict validation for encoding parameters [#27621](https://github.com/opencv/opencv/issues/27621), [#27769](https://github.com/opencv/opencv/issues/27769)
    - Relaxed decoding size limit to over 1 GiB for several formats [#27811](https://github.com/opencv/opencv/issues/27811), [#27976](https://github.com/opencv/opencv/issues/27976)
    - Added `IMWRITE_PNG_ZLIBBUFFER_SIZE` option support for PNG [#27551](https://github.com/opencv/opencv/issues/27551), [#27615](https://github.com/opencv/opencv/issues/27615)
    - Fixed memory leak in WebP backend [#27849](https://github.com/opencv/opencv/issues/27849)
    - Added workaround for image flipping bug in older GDAL FITS drivers [#27919](https://github.com/opencv/opencv/issues/27919)
    - Added support for 32bpp BMP with BI_BITFIELDS [#27559](https://github.com/opencv/opencv/issues/27559)
    - Fixed several overflow and out-of-bound access issues in BMP [#28040](https://github.com/opencv/opencv/issues/28040), [#27847](https://github.com/opencv/opencv/issues/27847)
    - Fixed potential crashes in PNG found by fuzzer. Namely 429429085, 429645379, 430091585 [#27529](https://github.com/opencv/opencv/issues/27529)
    - Fixed several potential overflows and error handling mistakes in PNG [#28249](https://github.com/opencv/opencv/issues/28249), [#28196](https://github.com/opencv/opencv/issues/28196), 27750
    - Fixed alpha handling for blending in PNG format [#27981](https://github.com/opencv/opencv/issues/27981)
    - Set `matrixCoefficients` to `UNSPECIFIED` for monochrome images in AVIF [#28065](https://github.com/opencv/opencv/issues/28065)
    - Added safety checks for AVIF decoder and encoder [#28200](https://github.com/opencv/opencv/issues/28200)

- VideoIO module:
    - Added option to open camera device by index through FFmpeg [#27841](https://github.com/opencv/opencv/issues/27841), Added FFmpeg 8.0 support [#27691](https://github.com/opencv/opencv/issues/27691), [#27746](https://github.com/opencv/opencv/issues/27746)
    - Extended Orbbec SDK support: added timestamps [#27610](https://github.com/opencv/opencv/issues/27610), options for custom fps and resolution [#27629](https://github.com/opencv/opencv/issues/27629), camera distortion coefficients as API [#27663](https://github.com/opencv/opencv/issues/27663)
    - Extended Aravis SDK support: allowed system-wide installation of SDK [#28090](https://github.com/opencv/opencv/issues/28090), set default pixel format for cameras with unsupported format [#28086](https://github.com/opencv/opencv/issues/28086)
    - Added macOS support for Orbbec Gemini330 camera [#27930](https://github.com/opencv/opencv/issues/27930)
    - Fixed frame seeking with negative DTS values in FFMPEG backend [#27878](https://github.com/opencv/opencv/issues/27878)
    - Fixed CvCapture_FFMPEG::setProperty(CAP_PROP_POS_*) followed by getProperty [#27523](https://github.com/opencv/opencv/issues/27523)
    - Added Raspberry Pi 4 and 5 V4L2 Stateless HEVC Hardware Acceleration with FFmpeg [#27453](https://github.com/opencv/opencv/issues/27453)
    - Optimized FFmpeg VideoCapture with swscale threads option [#27755](https://github.com/opencv/opencv/issues/27755)
    - Fix return code from CvVideoWriter_FFMPEG::writeFrame() when encapsulating [#](https://github.com/opencv/opencv/issues/)[#27737](https://github.com/opencv/opencv/issues/27737)
    - Added OPENCV_FFMPEG_SKIP_LOG_CALLBACK to preserve custom FFmpeg logging [#27864](https://github.com/opencv/opencv/issues/27864)
    - Get code to compile without FFMPEG's libavdevice [#27948](https://github.com/opencv/opencv/issues/27948)
    - catch _com_error exceptions to suppress debugger flooding [#28073](https://github.com/opencv/opencv/issues/28073)
    - Fixed picture_sw object leak in ffmpeg backend with hardware codecs. [#28283](https://github.com/opencv/opencv/issues/28283)
    - videoio(dshow): Fix incorrect mapping for White Balance Temperature (`CAP_PROP_WB_TEMPERATURE`) property [#28202](https://github.com/opencv/opencv/issues/28202)
    - Fixes a crash on iOS when calling `VideoWriter::release()` in OpenCV 4.12.0 [#28173](https://github.com/opencv/opencv/issues/28173).

- Features2D module:
    - Fixed ORB inconsistency for masks with values differs from 255 [#26366](https://github.com/opencv/opencv/issues/26366)
    - Fixed pointer arithmetic in BRISK corner traversal [#28091](https://github.com/opencv/opencv/issues/28091)
    - Added heuristic to allocate buffer for FAST features depending on input image resolution [#27657](https://github.com/opencv/opencv/issues/27657)
    - Optimized AGAST for Windows on ARM [#27776](https://github.com/opencv/opencv/issues/27776)
    - Added FAST to RISC-V RVV HAL [#27391](https://github.com/opencv/opencv/issues/27391)

- Objdetect module:
    - Added pixel-based confidence in ArUco marker detection [#23190](https://github.com/opencv/opencv/issues/23190)
    - Improved multiple QR codes detection with QRCodeDetector::detectAndDecodeMulti [#27787](https://github.com/opencv/opencv/issues/27787)
    - Fixed to prevent QR code decoding from throwing on degenerate source points [#27837](https://github.com/opencv/opencv/issues/27837)
    - Fix QRCodeDetector::detectAndDecode crash in case of inconsistent detection [#27877](https://github.com/opencv/opencv/issues/27877)
    - Remove floating point arithmetic from angle computation in QR codes [#28157](https://github.com/opencv/opencv/issues/28157)
    - Speedup ChArUco by avoiding temporary copies [#27820](https://github.com/opencv/opencv/issues/27820)
    - Fixed stack-use-after-scope errors in charuco detector [#28285](https://github.com/opencv/opencv/issues/28285)
    - Used fast-path with INTER_LINEAR resize when ALGO_HINT_APPROX is used in HOG 27706

- DNN module:
    - Added more layers support: ONNX randomNormalLike [#28164](https://github.com/opencv/opencv/issues/28164), TFLite Minimum [#28248](https://github.com/opencv/opencv/issues/28248), Maximum [#28171](https://github.com/opencv/opencv/issues/28171)
    - Allowed protobuffer message to be compiled with LITE_RUNTIME [#27960](https://github.com/opencv/opencv/issues/27960)
    - Fixed ONNX Convolution node parsing when kernel size is implicit [#28282](https://github.com/opencv/opencv/issues/28282)
    - Fixed Windograd flag handling in convolution layer [#28000](https://github.com/opencv/opencv/issues/28000)
    - Added NEON intrinsics implementation of fastGEMM1T function [#27785](https://github.com/opencv/opencv/issues/27785)
    - Add SVE optimized fastGEMM1T function and SVE dispatch [#28055](https://github.com/opencv/opencv/issues/28055)
    - Fixed heap-buffer-overflow in DNN NaryEltwiseLayer [#28272](https://github.com/opencv/opencv/issues/28272)
    - Improved performance of softmax_3d with loop unrolling [#27777](https://github.com/opencv/opencv/issues/27777)

- Calib3d module:
    - Added estimateTranslation2D() [#27950](https://github.com/opencv/opencv/issues/27950)
    - Replaced Gao P3P with Ding P3P algorithm [#27736](https://github.com/opencv/opencv/issues/27736)
    - Added QR decomposition option to stereoCalibrate [#27920](https://github.com/opencv/opencv/issues/27920)
    - Improved fisheye::undistortPoints convergence [#27993](https://github.com/opencv/opencv/issues/27993)
    - Fixed invalid memory access in USAC [#27865](https://github.com/opencv/opencv/issues/27865)
    - Fixed out of bounds in calibrateAndNormalizePointsPnP [#28009](https://github.com/opencv/opencv/issues/28009)

- Stitching module:
    - Fixed multiband blender memory leak 27333 [#28085](https://github.com/opencv/opencv/issues/28085)
    - Pass warp parameters by value to avoid CUDA constant races [#28118](https://github.com/opencv/opencv/issues/28118)
    - Optimized fast.cpp on Windows ARM with loop unrolling [#27642](https://github.com/opencv/opencv/issues/27642)

- HighGUI module:
    - Fixed linking for HighGUI against Qt 6.9 and newer [#27908](https://github.com/opencv/opencv/issues/27908)
    - Fixed Qt HighGUI lifecycle issue when external QApplication exists [#28312](https://github.com/opencv/opencv/issues/28312)
    - Fixed memory leak in `CvWindow` Qt back-end [#28102](https://github.com/opencv/opencv/issues/28102)

- G-API module:
    - Added G-API custom stream sources in Python [#27276](https://github.com/opencv/opencv/issues/27276)
    - Implemented `cfgEnsureNamedTensors` option to OpenVINO Params [#27549](https://github.com/opencv/opencv/issues/27549)
    - Implemented `cfgClampOutputs` option to OpenVINO Params [#27600](https://github.com/opencv/opencv/issues/27600)
    - Renamed `WorkloadType::notify()` -> `WorkloadType::set()` [#28299](https://github.com/opencv/opencv/issues/28299)
    - Added support to set workload type dynamically in both OpenVINO and ONNX OVEP [#27460](https://github.com/opencv/opencv/issues/27460)
    - Fixed null pointer dereference in G-API stateful kernels [#28137](https://github.com/opencv/opencv/issues/28137)
    - Updated deprecated ov::element::undefined [#28127](https://github.com/opencv/opencv/issues/28127)

- Video module:
    - Added multichannel support for findTransformECC and computeECC [#27524](https://github.com/opencv/opencv/issues/27524)
    - Add optional template mask for findTransformECC [#27952](https://github.com/opencv/opencv/issues/27952)
    - Added optional Known Foreground Mask for Background Subtractors [#27810](https://github.com/opencv/opencv/issues/27810)
    - Add setCoarsestScale to DISOpticalFlow [#28217](https://github.com/opencv/opencv/issues/28217)
    - Fixed potential pointer overflow in Farnback optical flow [#28226](https://github.com/opencv/opencv/issues/28226)

- ML module:
    - Fixed `ml::KDTree::findNearest` [#27915](https://github.com/opencv/opencv/issues/27915)

- Photo module:
    - Added 16U and 32F support in merge functions in photo module [#28168](https://github.com/opencv/opencv/issues/28168)

- JavaScript bindings:
    - Added option to wrap opencv_contrib into JS too [#27828](https://github.com/opencv/opencv/issues/27828)
    - Fixed string property bindings in JS generator [#27726](https://github.com/opencv/opencv/issues/27726)
    - Update helpers.js to include .delete [#27613](https://github.com/opencv/opencv/issues/27613)
    - Added deep copy behavior for Mat.clone() [#28216](https://github.com/opencv/opencv/issues/28216)
    - Removed deprecated DEMANGLE_SUPPORT option
    - Tuned CONV_NR_FP32 size for WASM [#27773](https://github.com/opencv/opencv/issues/27773)
    - Added large scalar kernel for fastconv [#27723](https://github.com/opencv/opencv/issues/27723)
    - Fixed generation when returned class and function are in a namespace [#27963](https://github.com/opencv/opencv/issues/27963)
    - Fixed JS bindings for namespaced `Ptr` factory return types [#28143](https://github.com/opencv/opencv/issues/28143)

- Python bindings:
    - Tuned Python bindings for logging [#27812](https://github.com/opencv/opencv/issues/27812)
    - Marked Feature2D.detectAndCompute mask as optional in Python type stubs [#27544](https://github.com/opencv/opencv/issues/27544)
    - Marked distCoeffs/R/D as optional in calib3d functions [#27564](https://github.com/opencv/opencv/issues/27564)
    - Added DLPACK support [#27581](https://github.com/opencv/opencv/issues/27581), [#27861](https://github.com/opencv/opencv/issues/27861)
    - Fixed memory leaks in pybindings [#27738](https://github.com/opencv/opencv/issues/27738)
    - Add PathLike type hints for args annotated with CV_WRAP_FILE_PATH [#27767](https://github.com/opencv/opencv/issues/27767)
    - Fixed memory leak in pyopencv_to for path-like objects [#28047](https://github.com/opencv/opencv/issues/28047)
    - Tunned Python bindings: use export_name as resolved typename for AliasTypeNode [#27997](https://github.com/opencv/opencv/issues/27997)
    - python: fix pytest-cov false warnings by using compile() with full file path in exec_file_wrapper [#28093](https://github.com/opencv/opencv/issues/28093)
    - Fixed python scalar typing issues [#27620](https://github.com/opencv/opencv/issues/27620)
    - Fixed bug in `ifdef` state machine in header parser for bindings [#27393](https://github.com/opencv/opencv/issues/27393)
    - Wrap GridType field in `cv::findCirclesGrid` parameters structure [#27689](https://github.com/opencv/opencv/issues/27689)

- Java bindings:
    - Introduced option to generate Java code with new Cleaners interface or old finalize() [#28159](https://github.com/opencv/opencv/issues/28159)
    - Enabled Java wrapper generation for Vec4i [#27567](https://github.com/opencv/opencv/issues/27567)
    - Added Java wrapper support for List<List<Mat>> [#27705](https://github.com/opencv/opencv/issues/27705), [#27708](https://github.com/opencv/opencv/issues/27708)

- Applications and Tools:
    - Improved interactive calibration tool: added option to select camera backend [#27546](https://github.com/opencv/opencv/issues/27546), extended calibration flags [#27574](https://github.com/opencv/opencv/issues/27574), Improved preview for grayscale cameras [#27628](https://github.com/opencv/opencv/issues/27628).
    - Aligned calibration tools and samples output fields to make them reusable in further steps [#27872](https://github.com/opencv/opencv/issues/27872)
    - Used calibration board imperfectness correction only for the cases where it's applicable [#27571](https://github.com/opencv/opencv/issues/27571)
    - Added option to define Aruco index offset in pattern generator [#27799](https://github.com/opencv/opencv/issues/27799)
    - Moved pattern generator to apps and rewrote tutorial [#27833](https://github.com/opencv/opencv/issues/27833)
    - Fix charuco_board_pattern in generate_pattern.py [#27876](https://github.com/opencv/opencv/issues/27876)
    - Updated Tutorial PSNR for identical images [#27859](https://github.com/opencv/opencv/issues/27859)

- Build:
    - Integrated KleidiCV version 0.7 with Mac and Linux support (enabled by default) [#28220](https://github.com/opencv/opencv/issues/28220), [#27640](https://github.com/opencv/opencv/issues/27640), [#27607](https://github.com/opencv/opencv/issues/27607).
    - Integrated IPP ICV with AWX512 support.
    - Fixed issues identified by PVS Studio [#28167](https://github.com/opencv/opencv/issues/28167), [#28185](https://github.com/opencv/opencv/issues/28185), [#28198](https://github.com/opencv/opencv/issues/28198)
    - Added support MS Visual Studio 2026 support [#28013](https://github.com/opencv/opencv/issues/28013)
    - Added CUDA 13.0 support [#27636](https://github.com/opencv/opencv/issues/27636), [#27668](https://github.com/opencv/opencv/issues/27668), [#27537](https://github.com/opencv/opencv/issues/27537). Fixed compatibility issues with modern CUDA: [#27522](https://github.com/opencv/opencv/issues/27522), [#27734](https://github.com/opencv/opencv/issues/27734), [#27889](https://github.com/opencv/opencv/issues/27889), [#27949](https://github.com/opencv/opencv/issues/27949)
    - Fixed OpenBLAS detection [#27778](https://github.com/opencv/opencv/issues/27778), [#28052](https://github.com/opencv/opencv/issues/28052)
    - Added reproducible builds support by making host system version optional [#27979](https://github.com/opencv/opencv/issues/27979)
    - Fixed build issue with some old GCC versions [#27569](https://github.com/opencv/opencv/issues/27569)
    - Fixed unicode tracing symbols with QT [#28128](https://github.com/opencv/opencv/issues/28128)
    - Fixed eigen diagnostics for versions after v3.4.0 [#27536](https://github.com/opencv/opencv/issues/27536)
    - Added CMake define option to enforce IPP calls in IPP HAL [#27925](https://github.com/opencv/opencv/issues/27925)

### Contributors

<details>
<summary>contributors</summary>

```
git shortlog --no-merges -ns 4.12.0..4.13.0
    87  Alexander Smorkalov
    31  Kumataro
    16  Vincent Rabaud
    14  Dmitry Kurtaev
     8  MaximSmolskiy
     8  satyam yadav
     7  Maxim Smolskiy
     7  cudawarped
     7  pratham-mcw
     6  Ghazi-raad
     6  Karnav Shah
     6  Suleyman TURKMEN
     4  Abhishek Gola
     4  Pierre Chatelier
     4  Yuantao Feng
     4  happy-capybara-man
     4  raimbekovm
     3  Dmytro Dadyka
     3  eplankin
     3  ramukhsuya
     3  utibenkei
     2  Adrian Kretz
     2  AdwaithBatchu
     2  Alessandro de Oliveira Faria (A.K.A.CABELO)
     2  Andrei Tamas
     2  Anshu
     2  ClaudioMartino
     2  Madan mohan Manokar
     2  Samaresh Kumar Singh
     2  Stefania Hergane
     2  Vadim Levin
     2  harunresit
     2  inventshah
     2  kallaballa
     1  0AnshuAditya0
     1  Aakash Preetam
     1  Abhishek Shinde
     1  Aditya Jha
     1  Akash A
     1  Akash Arunkumar
     1  Alessandro de Oliveira Faria (A.K.A. CABELO)
     1  Alex
     1  Alexander Alekhin
     1  Anastasiya Pronina
     1  Ansh Swaroop
     1  Arsenii Rzhevskii
     1  Atri Bhattacharya
     1  Benjamin Buch
     1  Brian Ferri
     1  D00E
     1  Dave Merchant
     1  Dheeraj Alamuri
     1  Dimitre
    87  Alexander Smorkalov
    31  Kumataro
    16  Vincent Rabaud
    14  Dmitry Kurtaev
     8  MaximSmolskiy
     8  satyam yadav
     7  Maxim Smolskiy
     7  cudawarped
     7  pratham-mcw
     6  Ghazi-raad
     6  Karnav Shah
     6  Suleyman TURKMEN
     4  Abhishek Gola
     4  Pierre Chatelier
     4  Yuantao Feng
     4  happy-capybara-man
     4  raimbekovm
     3  Dmytro Dadyka
     3  eplankin
     3  ramukhsuya
     3  utibenkei
     2  Adrian Kretz
     2  AdwaithBatchu
     2  Alessandro de Oliveira Faria (A.K.A.CABELO)
     2  Andrei Tamas
     2  Anshu
     2  ClaudioMartino
     2  Madan mohan Manokar
     2  Samaresh Kumar Singh
     2  Stefania Hergane
     2  Vadim Levin
     2  harunresit
     2  inventshah
     2  kallaballa
     1  0AnshuAditya0
     1  Aakash Preetam
     1  Abhishek Shinde
     1  Aditya Jha
     1  Akash A
     1  Akash Arunkumar
     1  Alessandro de Oliveira Faria (A.K.A. CABELO)
     1  Alex
     1  Alexander Alekhin
     1  Anastasiya Pronina
     1  Ansh Swaroop
     1  Arsenii Rzhevskii
     1  Atri Bhattacharya
     1  Benjamin Buch
     1  Brian Ferri
     1  D00E
     1  Dave Merchant
     1  Dheeraj Alamuri
     1  Dimitre
    87  Alexander Smorkalov
    31  Kumataro
    16  Vincent Rabaud
    15  Maxim Smolskiy
    14  Dmitry Kurtaev
     8  satyam yadav
     7  cudawarped
     7  pratham-mcw
     6  Ghazi-raad
     6  Karnav Shah
     6  Suleyman TURKMEN
     4  Abhishek Gola
     4  Pierre Chatelier
     4  Yuantao Feng
     4  happy-capybara-man
     4  raimbekovm
     3  Dmytro Dadyka
     3  eplankin
     3  ramukhsuya
     3  utibenkei
     2  Adrian Kretz
     2  AdwaithBatchu
     2  Alessandro de Oliveira Faria (A.K.A.CABELO)
     2  Andrei Tamas
     2  Anshu
     2  ClaudioMartino
     2  Madan mohan Manokar
     2  Samaresh Kumar Singh
     2  Stefania Hergane
     2  Vadim Levin
     2  harunresit
     2  inventshah
     2  kallaballa
     1  0AnshuAditya0
     1  Aakash Preetam
     1  Abhishek Shinde
     1  Aditya Jha
     1  Akash A
     1  Akash Arunkumar
     1  Alessandro de Oliveira Faria (A.K.A. CABELO)
     1  Alex
     1  Alexander Alekhin
     1  Anastasiya Pronina
     1  Ansh Swaroop
     1  Arsenii Rzhevskii
     1  Atri Bhattacharya
     1  Benjamin Buch
     1  Brian Ferri
     1  D00E
     1  Dave Merchant
     1  Dheeraj Alamuri
     1  Dimitre
     1  Fanchen Kong
     1  Galina Bykova
     1  Gursimar Singh
     1  HARSH SUMAN
     1  Haodi Yao
     1  Haosonn
     1  Ismail Abou Zeid
     1  Jahnvi
     1  Jay Pol
     1  JayPol999
     1  Jeremy Kruid
     1  Jie Pan
     1  Johnny
     1  Jonas Perolini
     1  Josua Rieder
     1  Kai Pastor
     1  Kavyansh Tyagi
     1  Maksim Shabunin
     1  Marius Wachtler
     1  Muhammed Jaseem Pallikkal
     1  Nadezhda Mizonova
     1  Ola Olsson
     1  Parth Parekh
     1  Peter Rekdal Khan-Sunde
     1  Quaylyn Rimer
     1  Rita Melo
     1  Sachin Shah
     1  Sam Carlberg
     1  SaraKuhnert
     1  Shruti Arsode
     1  Skreg
     1  Stefan Dragnev
     1  Timi
     1  Uilian Ries
     1  Vadim Pisarevsky
     1  Victor Getmanskiy
     1  Vladyslav Humennyy
     1  Yan Wen
     1  abhijeetraj10-web
     1  ashish-sriram
     1  damon-spacemit
     1  ekharkov
     1  fcmiron
     1  hyarasi13
     1  jmackay2
     1  lebarsfa
     1  nina16448
     1  nishith-fujitsu
     1  omaraziz255
     1  penghuiho
     1  rowdha fakier
     1  s-trinh
     1  shubham khatri
     1  sinkboy-chen
     1  sirudoi
     1  underdevelopedprefrontalcortex
     1  victorget
     1  xaos-cz
     1  xcm4
     1  xybuild
     1  zdenyhraz
```

</details>

version:4.12.0
--------------

*July, 2025*

Summer update for OpenCV 4.x

- Core Module:
  - Added user-defined logger callback [#27154](https://github.com/opencv/opencv/issues/27154)
  - Added `reinterpret()` method to `cv::Mat` [#25394](https://github.com/opencv/opencv/issues/25394)
  - Fixed empty ND-array construction [#27362](https://github.com/opencv/opencv/issues/27362)
  - Fixed bug with `int64` support for FileStorage [#26846](https://github.com/opencv/opencv/issues/26846)
  - Fixed `cv::meanStdDev` overflow for large images [#26867](https://github.com/opencv/opencv/issues/26867)
  - Useed HAL for cv::mean function too [#26895](https://github.com/opencv/opencv/issues/26895)
  - Vectorized cv::normalize / cv::norm [#26885](https://github.com/opencv/opencv/issues/26885)
  - Enabled SIMD_SCALABLE for exp and sqrt [#26886](https://github.com/opencv/opencv/issues/26886)
  - vectorized normDiff with universal intrinsics [#27042](https://github.com/opencv/opencv/issues/27042)
  - Refactored normDiff in hal_rvv and extended with support of more data types [#27115](https://github.com/opencv/opencv/issues/27115)
  - Further vectorized copyTo with mask [#27145](https://github.com/opencv/opencv/issues/27145)
  - Fix POWN OpenCL implementation [#27274](https://github.com/opencv/opencv/issues/27274)
  - Restored legacy universal intrinsics operators in a separate header [#27327](https://github.com/opencv/opencv/issues/27327)
  - Improved solveCubuc accuracy: [#27331](https://github.com/opencv/opencv/issues/27331), [#27347](https://github.com/opencv/opencv/issues/27347)
  - Deprecated copyData Parameter in `cv::UMat` construction from `std::vector` and always copy data [#27408](https://github.com/opencv/opencv/issues/27408)

- Imgproc Module:
  - Optimized and reduced memory consumption in `cv::findContours` [#26690](https://github.com/opencv/opencv/issues/26690), [#26834](https://github.com/opencv/opencv/issues/26834)
  - Fixed integer overflow in `cv::HoughLinesProbabilistic` with very large input images [#26744](https://github.com/opencv/opencv/issues/26744)
  - Fixed several potential overflows in image warping [#26765](https://github.com/opencv/opencv/issues/26765), [#26776](https://github.com/opencv/opencv/issues/26776)
  - Improved robustness for ellipse fitting [#26773](https://github.com/opencv/opencv/issues/26773)
  - Added `cv::THRESH_DRYRUN` flag to get adaptive threshold values without input thresholding [#26836](https://github.com/opencv/opencv/issues/26836)
  - Fixed `cv::getPerspectiveTransform` for singular case [#26926](https://github.com/opencv/opencv/issues/26926)
  - Optimized bayer2Gray with universal intrinsics [#26868](https://github.com/opencv/opencv/issues/26868)
  - Added optional mask to `cv::threshold` [#26842](https://github.com/opencv/opencv/issues/26842)
  - Accelerated `cv::remap` calculation with multi-threading, when `cv::WARP_INVERSE_MAP` is used [#27108](https://github.com/opencv/opencv/issues/27108)
  - Reworked HSV color conversion tables initialization in OpenCL branch to fix possible data raise [#27287](https://github.com/opencv/opencv/issues/27287)
  - Fixed bilateral filter's sigma color and sigma space issue [#27309](https://github.com/opencv/opencv/issues/27309)
  - Impoved performance of medianblur [#27299](https://github.com/opencv/opencv/issues/27299)
  - Added `cv::getClosestEllipsePoints` function to get the closest point on an ellipse [#26299](https://github.com/opencv/opencv/issues/26299)
  - Corrected IPP implementation for `cv::distanceTransform` results with single thread [#27432](https://github.com/opencv/opencv/issues/27432)
  - Fixed `cv::matchTemplate` with mask crash [#26703](https://github.com/opencv/opencv/issues/26703)
  - Added diamond structuring element to morphology operations [#27441](https://github.com/opencv/opencv/issues/27441), [#27492](https://github.com/opencv/opencv/issues/27492)
  - Improved `cv::intersectConvexConvex` accuracy in corner cases [#26974](https://github.com/opencv/opencv/issues/26974)

- Calib3d module:
  - Fixed inliers updating in homography estimation [#26742](https://github.com/opencv/opencv/issues/26742)
  - Added `cv::solvePnPRansac` implementation for the fisheye camera model [#26669](https://github.com/opencv/opencv/issues/26669)
  - Fixed different marker ordering with `cv::findChessboardCornersSBWithMeta` and `cv::CALIB_CB_LARGER` flag.
  - Fixed logical mistake in FilterSpecklesImpl [#26996](https://github.com/opencv/opencv/issues/26996)
  - Optimized undistort points for the fisheye camera model [#26988](https://github.com/opencv/opencv/issues/26988)
  - Optimized new camera matrix estimation and some related functions [#27001](https://github.com/opencv/opencv/issues/27001)
  - Added warning if projected axes are out of camera frame in `cv::drawAxes` function [#27311](https://github.com/opencv/opencv/issues/27311)
  - Added image dimension check to avoid StereoSGBM non-determinism [#27305](https://github.com/opencv/opencv/issues/27305)
  - Fixed bugs in SQPNP orthogonalization and simplified column vectors copying [#27437](https://github.com/opencv/opencv/issues/27437)

- DNN Module:
  - Added TFLite StridedSllice (without strides but just Slice) and enable strides for TF importers [#27273](https://github.com/opencv/opencv/issues/27273)
  - Added fusion handler of conv+eltwise in case of multi-output node (i.e. Split) [#27326](https://github.com/opencv/opencv/issues/27326)
  - Added new ops import in TFLite parser: SUB, SQRT, DIV, NEG, SQUARED_DIFFERENCE, SUM [#27307](https://github.com/opencv/opencv/issues/27307)
  - Fxied scalars and 1d tensors support in  TFLite parser [#27307](https://github.com/opencv/opencv/issues/27307)
  - Reduced number of NHWC<->NCHW conversions in TFLite parser [#27307](https://github.com/opencv/opencv/issues/27307)
  - Added checks before getting latest pin in `Net::Impl::getLatestLayerPin` [#27353](https://github.com/opencv/opencv/issues/27353)
  - Added OpenVINO NPU support [#27363](https://github.com/opencv/opencv/issues/27363)
  - Added more operations to CANN backend [#24756](https://github.com/opencv/opencv/issues/24756)

- Objdetect module:
  - Extend ArUcoDetector to run multiple dictionaries in an efficient manner [#26934](https://github.com/opencv/opencv/issues/26934).
  - Fixed rotated aruco marker board generation [#26753](https://github.com/opencv/opencv/issues/26753)
  - Fixed incorrect Aruco marker detection near image edge [#26968](https://github.com/opencv/opencv/issues/26968)
  - Fixed invalid vector access in QR de/encoder [#26532](https://github.com/opencv/opencv/issues/26532)
  - Fix QR code encoder with auto version [#27244](https://github.com/opencv/opencv/issues/27244)
  - Aded QRCode ECI encoding support [#24426](https://github.com/opencv/opencv/issues/24426), [#27486](https://github.com/opencv/opencv/issues/27486)
  - Made ChAruco board consistency check optional [#26824](https://github.com/opencv/opencv/issues/26824)

- Photo Module:
  - Added 16-bit support to `cv::fastNlMeansDenoising` and updated tests [#26831](https://github.com/opencv/opencv/issues/26831)
  - Local decolor pipeline optimization [#27041](https://github.com/opencv/opencv/issues/27041)
  - Fixed Triangle Weights used by Debevec algorithm being non zero at extremes [#27270](https://github.com/opencv/opencv/issues/27270)
  - Fixed NaNs in HDR Triangle Weights and Tonemapping and Update LDR Ground Truth in tutorial [#27396](https://github.com/opencv/opencv/issues/27396)

- VideoIO Module:
  - Fixed invalid custom FFmpeg options handling provided with environment variable [#26793](https://github.com/opencv/opencv/issues/26793)
  - Fixed default `cv::CAP_PROP_ORIENTATION_ATUO` behaviour [#26800](https://github.com/opencv/opencv/issues/26800)
  - Improved camera opening performance when with DShow backed, if custom options are provided [#26601](https://github.com/opencv/opencv/issues/26601)
  - Added zoom support into Android native camera capture [#26837](https://github.com/opencv/opencv/issues/26837)
  - Fixed V4L frame size for non-BGR output [#27193](https://github.com/opencv/opencv/issues/27193)
  - Added Orbbec Gemini 330 camera support [#27230](https://github.com/opencv/opencv/issues/27230)
  - Fixed `cv::VideoWriter` failure on writing colorless images [#27153](https://github.com/opencv/opencv/issues/27153)
  - Fixed Android setCameraIndex issue [#27419](https://github.com/opencv/opencv/issues/27419)

- Imgcodecs:
  - Extended image I/O API with metadata support [#27499](https://github.com/opencv/opencv/pull/27499)
  - Added in-memory animation encoding and decoding [#27013](https://github.com/opencv/opencv/issues/27013)
  - Added hidden frame support for Animated PNG [#27127](https://github.com/opencv/opencv/issues/27127)
  - Added GIF decode and encode for imgcodecs [#25691](https://github.com/opencv/opencv/issues/25691), [#26971](https://github.com/opencv/opencv/issues/26971), [#26859](https://github.com/opencv/opencv/issues/26859), [#26738](https://github.com/opencv/opencv/issues/26738), [#26930](https://github.com/opencv/opencv/issues/26930), [#27081](https://github.com/opencv/opencv/issues/27081), [#27138](https://github.com/opencv/opencv/issues/27138), [#27296](https://github.com/opencv/opencv/issues/27296)
  - Added animated WebP Support [#25608](https://github.com/opencv/opencv/issues/25608), [#27457](https://github.com/opencv/opencv/issues/27457)
  - Added GDAL multi-channel support [#27458](https://github.com/opencv/opencv/issues/27458)
  - Fixed AVIF linkage on Windows [#26762](https://github.com/opencv/opencv/issues/26762)
  - Significantly improved PNG and Animated PNG files handing [#26849](https://github.com/opencv/opencv/issues/26849), [#26739](https://github.com/opencv/opencv/issues/26739), [#26748](https://github.com/opencv/opencv/issues/26748), [#26782](https://github.com/opencv/opencv/issues/26782), [#26832](https://github.com/opencv/opencv/issues/26832), [#26835](https://github.com/opencv/opencv/issues/26835), [#26848](https://github.com/opencv/opencv/issues/26848), [#26851](https://github.com/opencv/opencv/issues/26851), [#26854](https://github.com/opencv/opencv/issues/26854), [#26915](https://github.com/opencv/opencv/issues/26915), [#27040](https://github.com/opencv/opencv/issues/27040), [#27087](https://github.com/opencv/opencv/issues/27087), [#27297](https://github.com/opencv/opencv/issues/27297)
  - Added several fixes for libspng integration [#27314](https://github.com/opencv/opencv/issues/27314)
  - Fixed memory leak in JpegXL decoder [#26787](https://github.com/opencv/opencv/issues/26787)
  - Added support for `cv::IMREAD_UNCHANGED` and other ImreadFlags into JpegXL implementation [#26788](https://github.com/opencv/opencv/issues/26788)
  - Implemented `imdecode()` for JpegXL to directly read from memory [#26844](https://github.com/opencv/opencv/issues/26844)
  - Added lossless compression support for JpegXL [#27384](https://github.com/opencv/opencv/issues/27384)
  - Fixed cv::imread() implementation for 16-bit png with libspng back-end [#27113](https://github.com/opencv/opencv/issues/27113)

- Highgui Module:
  - displayOverlay doesn't disappear after timeout [#27082](https://github.com/opencv/opencv/issues/27082)
  - Fix closing of windows when using the Qt backend [#27170](https://github.com/opencv/opencv/issues/27170)
  - Fixed QT window resize regression [#27282](https://github.com/opencv/opencv/issues/27282)

- G-API module:
  - Workaround for successfull append of OpenVINO Execution Provider: Moved creation of 'Ort::Env' before it [#26983](https://github.com/opencv/opencv/issues/26983)
  - Adding AddRgbFeature(), and improving robustness in `ComputeRgbDistance` [#26682](https://github.com/opencv/opencv/issues/26682)
  - Added MS Media Foundation availability check in G-API too [#27355](https://github.com/opencv/opencv/issues/27355)

- Video Module:
  - Added trackers factory with pre-loaded dnn models [#26875](https://github.com/opencv/opencv/issues/26875)

- HAL:
  - Extracted HAL implementations as dedicated folder [#27252](https://github.com/opencv/opencv/issues/27252).
  - Implemented new HAL for RISC-V RVV 1.0 platforms. See details in [blogpost](https://opencv.org/blog/introducing-hal-riscv-rvv-unleashing-the-power-of-risc-v-cpus-with-rvv-1-0/). See all changes by [query](https://github.com/opencv/opencv/pulls?page=2&q=is%3Apr+is%3Aclosed+label%3Aoptimization+label%3A%22platform%3A+riscv%22+milestone%3A4.12.0)
  - Refactored OpenVX implementation as HAL [#26903](https://github.com/opencv/opencv/issues/26903), [#26911](https://github.com/opencv/opencv/issues/26911), [#26907](https://github.com/opencv/opencv/issues/26907).
  - Partially refactored Intel IPP integration as HAL [#26880](https://github.com/opencv/opencv/issues/26880), [#27125](https://github.com/opencv/opencv/issues/27125), [#27128](https://github.com/opencv/opencv/issues/27128), [#27194](https://github.com/opencv/opencv/issues/27194), [#27213](https://github.com/opencv/opencv/issues/27213), [#27346](https://github.com/opencv/opencv/issues/27346). Further IPP conversion will be continued in the next releases
  - Fixed HALs dependency from thre `cv` namespace [#26878](https://github.com/opencv/opencv/issues/26878)
  - Updated KleidiCV HAL for ARM to version 0.5
  - Extended FastCV HAL for Qualcomm platforms [#27217](https://github.com/opencv/opencv/issues/27217), [#27216](https://github.com/opencv/opencv/issues/27216), [#27184](https://github.com/opencv/opencv/issues/27184), [#27182](https://github.com/opencv/opencv/issues/27182), [#27033](https://github.com/opencv/opencv/issues/27033)
  - Added new HAL entries for cv::sum [#27346](https://github.com/opencv/opencv/issues/27346), copyTo with mask [#27162](https://github.com/opencv/opencv/issues/27162), cv::DFT and cv::DCT variations [#26865](https://github.com/opencv/opencv/issues/26865), convert with scale [#26804](https://github.com/opencv/opencv/issues/26804), cv::norm variations [#26804](https://github.com/opencv/opencv/issues/26804), minMaxIdx with step support [#26789](https://github.com/opencv/opencv/issues/26789), cv::calcHist [#27332](https://github.com/opencv/opencv/issues/27332), cv::pyrUp [#26958](https://github.com/opencv/opencv/issues/26958), more variations for cv::remap [#27119](https://github.com/opencv/opencv/issues/27119)

- Python, Java and JavaScript bindings:
  - Added conditional inclusion support to header parser [#27325](https://github.com/opencv/opencv/issues/27325), [#27393](https://github.com/opencv/opencv/issues/27393), [#27478](https://github.com/opencv/opencv/issues/27478)
  - Updated predefined_types.py [#26826](https://github.com/opencv/opencv/issues/26826)
  - Added bindings for animations [#26813](https://github.com/opencv/opencv/issues/26813)
  - Fix wrong python type hints for `cv::imread` [#26890](https://github.com/opencv/opencv/issues/26890)
  - Replaced `tostring()` and `fromstring()` call in tests and samples for compatibility with modern Python [#26932](https://github.com/opencv/opencv/issues/26932), [#26949](https://github.com/opencv/opencv/issues/26949)
  - Replaced ndarray.ptp() with np.ptp() for NumPy 2.0 Compatibility [#27133](https://github.com/opencv/opencv/issues/27133)
  - Extended Java bindings generation in DNN [#27228](https://github.com/opencv/opencv/issues/27228), [#27260](https://github.com/opencv/opencv/issues/27260), Features2d [#27245](https://github.com/opencv/opencv/issues/27245)
  - Fixed `std::vector<Point3f>` handling in JS wrappers [#27291](https://github.com/opencv/opencv/issues/27291)
  - Added `cv::VideoCapture` buffered stream constructor into Java [#27284](https://github.com/opencv/opencv/issues/27284), [#27421](https://github.com/opencv/opencv/issues/27421)
  - Extended bindings for `cv::HoughLinesWithAccumulator` [#27377](https://github.com/opencv/opencv/issues/27377)
  - Fixed Kotlin 2.0 internal error for unsafe coercions [#26354](https://github.com/opencv/opencv/issues/26354)

- Platforms support:
  - Fixed OpenBLAS detection on Linux [#27029](https://github.com/opencv/opencv/issues/27029)
  - Fixed compatibility with CMake 4 [#27192](https://github.com/opencv/opencv/issues/27192)
  - Fixed Android build with Vulkan support [#26765](https://github.com/opencv/opencv/issues/26765)
  - Fixed VSX intrinsics (Power) implementation [#26750](https://github.com/opencv/opencv/issues/26750), [#26786](https://github.com/opencv/opencv/issues/26786)
  - Added CMake checks for getauxval and elf_aux_info for POWER architecture [#26798](https://github.com/opencv/opencv/issues/26798)
  - Fixed build for openBSD [#26803](https://github.com/opencv/opencv/issues/26803)
  - Added initial support for Nvidia Blackwell GPU arch in CUDA [#26820](https://github.com/opencv/opencv/issues/26820)
  - Fixed cv namespace dependency in Carotene HAL [#26878](https://github.com/opencv/opencv/issues/26878)
  - Fixed _DEBUG/NDEBUG handling across modules [#26151](https://github.com/opencv/opencv/issues/26151)
  - Fixed build for QNX 7.0 [#26985](https://github.com/opencv/opencv/issues/26985)
  - Switched to statically linked FastCV [#26917](https://github.com/opencv/opencv/issues/26917), [#27340](https://github.com/opencv/opencv/issues/27340) fixed build issues on Android [#27345](https://github.com/opencv/opencv/issues/27345)
  - Forced C++17 Standard for CUDA targets when CUDA Toolkit >=12.8 [#27112](https://github.com/opencv/opencv/issues/27112) [#27142](https://github.com/opencv/opencv/issues/27142)
  - Fixed build for Windows ARM64EC [#27416](https://github.com/opencv/opencv/issues/27416)
  - Fixed filesystem support under Cygwin environment [#27484](https://github.com/opencv/opencv/issues/27484)

### Contributors

<details>
<summary>contributors</summary>

```
git shortlog --no-merges -ns 4.11.0..4.12.0
    58	Alexander Smorkalov
    20	Kumataro
    19	Yuantao Feng
    17	Suleyman TURKMEN
    16	Vincent Rabaud
    14	Benjamin Knecht
    14	shyama7004
    12	Maksim Shabunin
    12	天音あめ
    10	Dmitry Kurtaev
    10	GenshinImpactStarts
    10	Maxim Smolskiy
    10	MaximSmolskiy
    10	Skreg
    10	amane-ame
     4	Alexander Alekhin
     4	Liutong HAN
     4	Pierre Chatelier
     4	Souriya Trinh
     4	fengyuentau
     3	Kavyansh Tyagi
     3	Letu Ren
     3	Xue Zhang
     3	adsha-quic
     3	cudawarped
     3	eplankin
     3	utibenkei
     2	Aakash Preetam
     2	Abhishek Gola
     2	Aditi Sharma
     2	Brad Smith
     2	Daniel
     2	Martin Valgur
     2	Myron Rodrigues
     2	Rüdiger Ihle
     2	leopardracer
     2	quic-xuezha
     2	ruisv
     2	s-trinh
     2	xaos-cz
     1	Aditya Jha
     1	Adrian Kretz
     1	Alfred Wingate
     1	Ali Saleem
     1	Anastasiya Pronina
     1	Anshuprem
     1	Connor Baker
     1	Dan Dennedy
     1	Daniel Bermuth
     1	Daniil Anufriev
     1	Diego1V
     1	FleeOvernight
     1	Francisco Mónica
     1	Frank Liu
     1	FurkanTahaSaranda
     1	Gianluca Nordio
     1	Gou Minghao
     1	Gursimar Singh
     1	Horror Proton
     1	Ivan Avdeev
     1	JavaTypedScript
     1	Johnny
     1	Junrou Nishida
     1	Kababey
     1	Ken Shirriff
     1	Liane Lin
     1	Madan mohan Manokar
     1	Maksym Ivashechkin
     1	Malacath-92
     1	Manolis Lourakis
     1	Mark Harfouche
     1	Martin
     1	Maxim Evtush
     1	Neko Asakura
     1	Onuralp SEZER
     1	RoshniUG
     1	Ryan Wong
     1	Scorpion1234567
     1	Sergei Nikiforov
     1	Snehasish Basu
     1	Super
     1	UnnamedOrange
     1	Vadim Levin
     1	Vadim Pisarevsky
     1	Vidip Singh
     1	Yannis Guyon
     1	YooLc
     1	chengolivia
     1	dai-xin
     1	fuder.eth
     1	gaohaoyuan
     1	iiiuhuy
     1	kilavvy
     1	krikera
     1	kyler1cartesis
     1	lawrencec98
     1	lve-gh
     1	nina16448
     1	omahs
     1	phanirithvij
     1	sight
     1	sirudoi
     1	sssanjee-quic
     1	sujal
     1	tho
     1	xi-guo
     1	Øystein Walle
```

</details>

version:4.11.0
--------------

*January, 2025*

New Year update for OpenCV 4.x has been released.

- Generic:
  - Internal C API cleanup and back-ports for 5.x.
  - RISC-V/AArch64: disable CPU features detection [#25901](https://github.com/opencv/opencv/issues/25901)
  - Support C++20 standard [#26590](https://github.com/opencv/opencv/issues/26590)
  - algoHint parameter for some functions to allow potentially faster, but not bit-exact implementation

- Core Module:
  - Added int64 data type support for FileStorage [#26434](https://github.com/opencv/opencv/issues/26434)
  - Fixed invalid attribute value handling in FileStorage [#25955](https://github.com/opencv/opencv/issues/25955).
  - Extended LUT for FP16 support [#25787](https://github.com/opencv/opencv/issues/25787).
  - Fixed stdDev tail filling with zeros with HAL in meanStdDev [#25789](https://github.com/opencv/opencv/issues/25789).
  - Set and check allocator pointer for all cv::Mat instances [#25979](https://github.com/opencv/opencv/issues/25979)
  - Improved accuracy of Rect::contains [#26022](https://github.com/opencv/opencv/issues/26022)
  - Fixed result offset in minMaxIdx with HAL in some cases [#26080](https://github.com/opencv/opencv/issues/26080)
  - Replaced C++ operators with wrapper functions on universal intrinsics backends [#26109](https://github.com/opencv/opencv/issues/26109)
  - Extended cv::TickMeter [#26212](https://github.com/opencv/opencv/issues/26212)
  - Rewrote OpenCL-OpenGL-interop device discovery routine without extensions and with Apple support [#26281](https://github.com/opencv/opencv/issues/26281)
  - Marked cv::Mat(Mat&&) as noexcept [#25899](https://github.com/opencv/opencv/issues/25899)
  - Multiple Eigen library interop improvements [#25751](https://github.com/opencv/opencv/issues/25751).

- Calib3d module:
  - Multiple chessboard detector improvements [#25427](https://github.com/opencv/opencv/issues/25427), [#25807](https://github.com/opencv/opencv/issues/25807), [#25991](https://github.com/opencv/opencv/issues/25991), [#26014](https://github.com/opencv/opencv/issues/26014)
  - Enabled checkerboard detection with a central / corner marker on a black tile [#25808](https://github.com/opencv/opencv/issues/25808)
  - Fixed Rodrigues CV_32F and CV_64F type mismatch in projectPoints [#25824](https://github.com/opencv/opencv/issues/25824)
  - Added fisheye::distort with non-identity projection matrix [#25943](https://github.com/opencv/opencv/issues/25943)
  - SQPnP solver updates [#26219](https://github.com/opencv/opencv/issues/26219)
  - Fixed vector access in USAC [#26530](https://github.com/opencv/opencv/issues/26530)

- Imgproc Module:
  - Added a new function that approximates the polygon bounding a convex hull with a certain number of sides [#25607](https://github.com/opencv/opencv/issues/25607)
  - Added Weighted Hough Transform [#21407](https://github.com/opencv/opencv/issues/21407)
  - Fixed bug in contours approximation [#25672](https://github.com/opencv/opencv/issues/25672)
  - Fixed bug in divSpectrums [#25738](https://github.com/opencv/opencv/issues/25738)
  - Fixed result buffer overflow in intersectConvexConvex_ for non-convex input [#25725](https://github.com/opencv/opencv/issues/25725).
  - Added flag to GaussianBlur for faster but not bit-exact implementation [#25792](https://github.com/opencv/opencv/issues/25792)
  - Added flag to cvtColor for faster but not bit-exact implementation [#25932](https://github.com/opencv/opencv/issues/25932)
  - Fixed fillPoly drawing over boundaries [#26187](https://github.com/opencv/opencv/issues/26187)

- DNN Module:
  - [GSoC] Blockwise quantization support [#25644](https://github.com/opencv/opencv/issues/25644)
  - Faster implementation of blobFromImages for cpu nchw output [#26127](https://github.com/opencv/opencv/issues/26127)
  - DNN optimization with RISC-V RVV [#25883](https://github.com/opencv/opencv/issues/25883).
  - Added DepthToSpace and SpaceToDepth [#25779](https://github.com/opencv/opencv/issues/25779)
  - Yolo v10 support and related samples [#25794](https://github.com/opencv/opencv/issues/25794)
  - Parallel implementation of nary elementwise operations [#25630](https://github.com/opencv/opencv/issues/25630)
  - Support for Unflatten operation required by Attention layer [#25861](https://github.com/opencv/opencv/issues/25861)
  - Erf and GELU layers optimization [#25147](https://github.com/opencv/opencv/issues/25147)
  - Activations optimization with v_exp [#25881](https://github.com/opencv/opencv/issues/25881)
  - Fixed compilation errors with different OpenVINO versions [#25987](https://github.com/opencv/opencv/issues/25987)
  - Fixed matmul crash with CuDNN [#26029](https://github.com/opencv/opencv/issues/26029)
  - Fixed CuDNN runtime version check for CuDNN 9+ [#25841](https://github.com/opencv/opencv/issues/25841).
  - Added ONNX TopK [#23279](https://github.com/opencv/opencv/issues/23279)
  - Fixed buffer allocation in einsum (fixed random crash on 32-bit platforms) [#26059](https://github.com/opencv/opencv/issues/26059)
  - Added Leaky RELU support for TFLite [#26132](https://github.com/opencv/opencv/issues/26132).
  - Switched to run-time dispatcher for Winograd [#26155](https://github.com/opencv/opencv/issues/26155)

- Objdetect module:
  - Properly check markers when none are provided [#25938](https://github.com/opencv/opencv/issues/25938).
  - Fixed invalid vector access in QR decoder and encoder [#26532](https://github.com/opencv/opencv/issues/26532)

- Highgui module:
  - Added new Highgui backend on top of Framebuffer [#25661](https://github.com/opencv/opencv/issues/25661)
  - Fixed HWND_TOP window handling on Windows [#25836](https://github.com/opencv/opencv/issues/25836)
  - [GSoC] Added OpenGL support with GTK3 [#25822](https://github.com/opencv/opencv/issues/25822)
  - Several OpenGL related fixed on Linux [#25865](https://github.com/opencv/opencv/issues/25865), [#22836](https://github.com/opencv/opencv/issues/22836)
  - Fixed leak in cvGetWindowRect_COCOA [#26625](https://github.com/opencv/opencv/issues/26625)

- Imgcodecs module:
  - [GSoC] New API for Animations with WEBP, AVIF and Animated PNG support [#25608](https://github.com/opencv/opencv/issues/25608), [#25715](https://github.com/opencv/opencv/issues/25715).
  - [GSoC] Add GIF decode and encode for imgcodecs [#25691](https://github.com/opencv/opencv/issues/25691)
  - Added experimental JPEG XL (jxl) codec support [#26379](https://github.com/opencv/opencv/issues/26379)
  - Initial RGB layout support in imread and imdecode [#25809](https://github.com/opencv/opencv/issues/25809)
  - Fixed imread output type for some cases [#25703](https://github.com/opencv/opencv/issues/25703)
  - Fixed file descriptor leak in HDR decoder [#25838](https://github.com/opencv/opencv/issues/25838)
  - Fixed corrupted JPEG decoding [#25864](https://github.com/opencv/opencv/issues/25864)
  - Improved error handling in image codecs [#25975](https://github.com/opencv/opencv/issues/25975)
  - Fixed Bayer2Gray SIMD for U8 [#25968](https://github.com/opencv/opencv/issues/25968)
  - Avoid uninitialized value read in AVIF [#26084](https://github.com/opencv/opencv/issues/26084)
  - Implemented imencodemulti() [#26211](https://github.com/opencv/opencv/issues/26211)
  - Fixed compatibility with different OpenEXR versions [#26478](https://github.com/opencv/opencv/issues/26478).

- VideoIO module:
  - Added VideoCapture constructor for in-memory data stream [#25584](https://github.com/opencv/opencv/issues/25584)
  - Fixed bugs in native video encoding on Android [#25716](https://github.com/opencv/opencv/issues/25716).
  - Added BGRA streams support in GStreamer back-end [#25602](https://github.com/opencv/opencv/issues/25602).
  - Updated materials for Orbbec cameras support [#25813](https://github.com/opencv/opencv/issues/25813), [#25845](https://github.com/opencv/opencv/issues/25845), 25907
  - Fixed cv::VideoWriter with FFmpeg timestamps encapsulation [#25874](https://github.com/opencv/opencv/issues/25874)
  - Fixed memory leak in Dshow back-end [#26045](https://github.com/opencv/opencv/issues/26045)
  - Fixed V4L NV12 color conversion [#26081](https://github.com/opencv/opencv/issues/26081)
  - Android native camera feature enhancements [#26627](https://github.com/opencv/opencv/issues/26627)
  - AndroidMediaNdkCapture pixel format enhancement [#26656](https://github.com/opencv/opencv/issues/26656)
  - Fixed VideoCapture fails to read single image with digits in name [#26637](https://github.com/opencv/opencv/issues/26637)
  - Fixed writer setProperty with FFmpeg plugin [#26652](https://github.com/opencv/opencv/issues/26652)

- Video module:
  - Fixed VitTrack in the case where crop size grows until out-of-memory when the input is black [#25771](https://github.com/opencv/opencv/issues/25771)

- Features2d:
  - Fixed out of bounds access in SIFT [#26148](https://github.com/opencv/opencv/issues/26148)

- G-API module:
  - Fixed input buffer read overflow in vectorized G-API convertTo implementation [#25780](https://github.com/opencv/opencv/issues/25780).
  - Extended G-API onnx::Params to pass arbitrary session options [#25791](https://github.com/opencv/opencv/issues/25791)
  - Handling I32/I64 data types in G-API ONNX back-end [#25817](https://github.com/opencv/opencv/issues/25817)
  - G-API: Introduce level optimization flag for ONNXRT backend [#26293](https://github.com/opencv/opencv/issues/26293)

- Optimizations:
  - New FastCV-based HAL for Qualcomm SoCs (`-DWITH_FASTCV=ON` CMake option) [#26556](https://github.com/opencv/opencv/issues/26556), [#26617](https://github.com/opencv/opencv/issues/26617), 26619, 26621. 
  - Added own vectorized version of v_exp [#24941](https://github.com/opencv/opencv/issues/24941), v_log [#25781](https://github.com/opencv/opencv/issues/25781), v_erf [#25872](https://github.com/opencv/opencv/issues/25872), v_sin and v_cos [#25892](https://github.com/opencv/opencv/issues/25892).
  - KleidiCV HAL for ARM updated to KleidiCV 0.3 [#26623](https://github.com/opencv/opencv/issues/26623) and it is turned on by default for Android builds. The supported operations and parameters are documented[here](https://gitlab.arm.com/kleidi/kleidicv/-/blob/0.3.0/doc/opencv.md?ref_type=tags).
  - Initial version of HAL for RISC-V RVV 1.0 and RISC-V RVV 0.7.1 extensions [#26216](https://github.com/opencv/opencv/issues/26216), [#26624](https://github.com/opencv/opencv/issues/26624), 26675.
  - Used LMUL=2 in the RISC-V Vector (RVV) backend of Universal Intrinsic. [#26318](https://github.com/opencv/opencv/issues/26318)
  - More functions in NDSRVP HAL for RISC-V P extension [#25786](https://github.com/opencv/opencv/issues/25786), [#26088](https://github.com/opencv/opencv/issues/26088), [#26364](https://github.com/opencv/opencv/issues/26364).
  - Updated built-in IPP to version 2021.12. Fixed build issues with old and new Intel IPP layouts [#25773](https://github.com/opencv/opencv/issues/25773)

- Platforms:
  - HWAsan support on Android [#25746](https://github.com/opencv/opencv/issues/25746)
  - Several CUDA fixes for old GPUs without FP16 support [#25880](https://github.com/opencv/opencv/issues/25880)
  - Added getStdAllocator() to cv::cuda::GpuMat [#25978](https://github.com/opencv/opencv/issues/25978)
  - Updated NPP calls to use the new NppStreamContext API if available [#26245](https://github.com/opencv/opencv/issues/26245)
  - More convenient GpuMatND constructor [#26472](https://github.com/opencv/opencv/issues/26472)
  - Added run-time GPU check to haveCUDA [#26164](https://github.com/opencv/opencv/issues/26164).
  - Add support for QNX [#25832](https://github.com/opencv/opencv/issues/25832)

- OpenCV.js
  - Extended API white-list and added more tests [#26387](https://github.com/opencv/opencv/issues/26387) 
  - Split white-list per module. Added opportunity to cover opencv_contrib modules [#25986](https://github.com/opencv/opencv/issues/25986)
  - Fix incorrect string format in js build script [#26374](https://github.com/opencv/opencv/issues/26374)
  - Emscripten build fixes with SIMD intrinsics [#26537](https://github.com/opencv/opencv/issues/26537)
  - Added more public types for USAC support [#26638](https://github.com/opencv/opencv/issues/26638)
  - Rename Mat::clone binding because it is used in Emscripten [#26643](https://github.com/opencv/opencv/issues/26643)
  - Fixed C preprocessor stringification [#26644](https://github.com/opencv/opencv/issues/26644)
  - Fix enum generation issues [#26147](https://github.com/opencv/opencv/issues/26147)
  - Multiple test improvements [#25732](https://github.com/opencv/opencv/issues/25732), [#25757](https://github.com/opencv/opencv/issues/25757), [#25961](https://github.com/opencv/opencv/issues/25961)

### Contributors

<details>
<summary>contributors</summary>

```
git shortlog --no-merges -ns 4.10.0..4.11.0
    57	Alexander Smorkalov
    34	Maksim Shabunin
    25	Vincent Rabaud
    16	Rostislav Vasilikhin
    15	Suleyman TURKMEN
    13	Kumataro
    12	Letu Ren
    10	Yuantao Feng
    9	Maxim Smolskiy
     8	Dmitry Kurtaev
     8	Alexander Lyulkov
     7	Liutong HAN
     7	kallaballa
     5	Alexander Alekhin
     5	Wanli
     4	FantasqueX
     4	cudawarped
     3	Abduragim Shtanchaev
     3	Rüdiger Ihle
     2	Amir Hassan
     2	Hao Chen
     2	Junyan721113
     2	KangJialiang
     2	Manolis Lourakis
     2	Maxim Milashchenko
     2	Pierre Chatelier
     2	chacha21
     2	eplankin
     2	ericmariasis
     2	richard28039
     2	zihaomu
     1	Alberto Zurini
     1	Alessandro de Oliveira Faria (A.K.A.CABELO)
     1	Alexander Panov
     1	Aliaksei Urbanski
     1	Andy-SAKN
     1	Arvind Iyer
     1	Aven
     1	Billy Robert O'Neal III
     1	CSBVision
     1	Christine Poerschke
     1	Corentin Noël
     1	Dan Mašek
     1	Daniele Affinita
     1	Dietmar Schabus
     1	Dmitry Yurov
     1	HAN Liutong
     1	Hardik Kamboj
     1	Ivan Afanasyev
     1	James Choi
     1	Javier Macias Sola
     1	Karsten Wiese
     1	Kimberly N. McGuire
     1	Masahiro Ogawa
     1	Miguel Daipré
     1	Mikhail Khachayants
     1	Mironov Arseny
     1	MurtazaSaherwala
     1	Neko Asakura
     1	Nishanth
     1	Octopus136
     1	Onur Can KARAMAN
     1	Oちゃん
     1	Patrick Keane
     1	Philip Lamb
     1	Richard Barnes
     1	Robert Lexmann
     1	Robert Mitchell
     1	Scott
     1	Septimiu Neaga
     1	ShengYu
     1	Simon Kämpe
     1	Skreg
     1	Sourav Kumar
     1	Super
     1	TFiFiE
     1	Thirumalai Nagalingam
     1	Ujjayant Kadian
     1	Vadim Levin
     1	WU Jia
     1	WangWeiLin-MV
     1	Yang Chao
     1	Yannis Guyon
     1	Yoshiki Obinata
     1	Zach Lowry
     1	_Ayaka
     1	adsha-quic
     1	alex-urm
     1	anandkaranubc
     1	cDc
     1	catree
     1	fengyuentau
     1	gblikas
     1	george
     1	inayd
     1	j3knk
     1	kaingwade
     1	kozinove
     1	lamiayous
     1	llh721113
     1	pasbi
     1	penghuiho
     1	quantizs
     1	quic-apreetam
     1	quic-xuezha
     1	shengyu
     1	shyama7004
     1	stepkamipt
     1	tingboliao
     1	xkszltl
     1	xndcn
     1	武士风度的牛
```

</details>
    
# version:5.0-alpha

*December, 2024*

The alpha release for the new OpenCV generation. The release is designed as technology preview and not ready for production usage yet.

The following notation is used to mark various items below:
* 5+4.x: the feature is not quite new, it's already put into the latest 4.x, but it's important enough to mention it here as well.
* 5.0: the item will be finished in 5.0 release; currently it's planned or in progress.
* 5.x: the item will be put in some form into 5.0 release, but will mostly be finished in subsequent 5.x releases.

## Release highlights

### General changes, improvements

- 5+4.x: Recent OpenCV 4.x (since OpenCV 4.5.0) and also OpenCV 5.0 are now distributed under Apache 2 license. We used BSD license before, but switched to Apache 2, because the latter is more refined and provides somewhat better protection (not ideal though) from patent-related issues.
- OpenCV now requires C++ 17 as a minimum C++ standard. It is built by default with C++ 17, but we also plan to make it compatible with C++ 20 and C++ 23.
- Python 2 support is removed. OpenCV now requires Python 3 (3.6+) and we only build Python 3 bindings.

### Big OpenCV cleanup

- C API has been removed. We still use some `CV_` macros, such as `CV_8U`, but all C functions (like `cvCreateMat()` or `cvFindContours()`) and structures (such as `CvMat`) have been removed. Goodbye, good old OpenCV 1.x API, RIP :)
- OpenVX support has been removed. If some vendors provide OpenVX kernels and want to use them for OpenCV acceleration, they can create a custom “non-CPU” HAL for that, see below.
- `Graph API` (`G-API`) module has been moved to `opencv_contrib`.
- Classic `ML` module has been moved to `opencv_contrib`. If you use Python, [scikit-learn](https://scikit-learn.org/) is a much better alternative.
- `Features2D` module has been renamed to `Features`. Scope of the renamed module has been extended to process feature vectors produced by the modern deep nets. Several obsolete feature detectors/descriptors have been moved to opencv_contrib. `SIFT`, `ORB`, `FAST`, `GoodFeaturesToTrack`, `MSER` are still available, though.
- 5.0: `FLANN` as a separate module will be gone. Annoy-based ANN (*approximate nearest neighbor*) search algorithm, which has been already added to `Features` module, will replace it.
- Cleaned `objdetect` module: Haar-based and HOG-based detectors have been moved to `opencv_contrib`, `xobjdetect` module. There are modern deep learning-based object/face detectors that are both faster and more accurate.
- `Calib3d` module has been split into 3 modules:
  - `3d` — basic 3D geometry and 3D vision functionality
  - `calib` — camera calibration
  - `stereo` — algorithms for depth map estimation via stereo correspondence.
- Many obsolete samples (~50% of C++ samples and 5% of Python samples) have been removed. Many of the remaining samples have been revised. 

### Updated Core module

- OpenCV now supports the extended set of data types:
  - `uint8_t: CV_8U`, `int8_t: CV_8S`, `uint16_t: CV_16U`, `int16_t: CV_16S`, `int32_t: CV_32S`, `float: CV_32F`, `double: CV_64F`, `hfloat` (a.k.a. `half` or `float16_t` or `__fp16`): `CV_16F`.
  - (new in OpenCV 5): `bfloat` (a.k.a. `bfloat16_t`): `CV_16BF`, `uint32_t: CV_32U`, `uint64_t: CV_64U`, `int64_t: CV_64S`, `bool: CV_Bool`.
  - `bool` type takes 1 byte per value, not 1 bit. Any non-zero byte is considered `true`, zero byte means `false`. `cv::Mat` of type `bool (CV_Bool)` can now be used as a mask for all functions where we used `cv::Mat` of `uchar/uint8_t` or `schar/int8_t` before.
  - Operations on `hfloat` and `bfloat` are always available, even on hardware that does not support those types natively. If necessary, internally we use efficient inline functions for scalar and vector `float<=>hfloat/bfloat` conversion.
	Support for the new types has been added to `cv::Mat`, `cv::UMat`,
            `InputArray/OutputArray`, key modules (core, dnn, (5.x) imgproc etc.), `FileStorage`,
            various programming language bindings etc.
- OpenCV now supports arrays of lower than 2 dimensionality, i.e. 1D (vectors) and 0D (scalars). `std::vector<T>` wrapped into `Mat` or `InputArray/OutputArray` is now a real 1D array, not 2D Nx1 or 1xN array (as in OpenCV 4.x). For 1D arrays `Mat::dims == Mat::rows == 1`, `Mat::cols == Mat::total() == <number_of_elements>`. For 0D arrays `Mat::dims == 0`, `Mat::rows == Mat::cols == Mat::total() == 1`. The safe method to distinguish between an empty matrix and a scalar is to use `<some_mat>.empty()`, which is basically equivalent to (but is slightly faster than) `<some_mat>.total() == 0`.  
- Lapack is now always available within OpenCV. In particular, it’s used for more efficient SVD and eigenvalue/eigenvector decomposition and the USAC framework. When there is no external Lapack library installed in the system, OpenCV builds and uses the internal small subset of Lapack.
- 5.0, 5.x: Further refactoring and improvements are expected before and after 5.0 release: https://github.com/opencv/opencv/issues/25011.

### Updated Imgproc module

- Accelerated image warping functions: warpAffine, warpPerspective, remap. Acceleration factor varies from 10% to more than 300%, depending on the platform, image size, type and operation flags. More optimizations for those functions, as well as other important image processing functions are expected in 5.0 gold.
- Text rendering now uses STB-based truetype engine and the embedded variable truetype font. Users can also load and use custom fonts. Consequently, many Unicode symbols are now supported, with a few caveats though:
  1. some scripts, such as Arabic or Devanagari, are not rendered properly, we need to add Harfbuzz for that
  2. some compound Unicode symbols are not rendered properly for the same reason
  3. color emoji are not supported, as STB is a simple black-n-white engine.
- 5.0, 5.x: Further refactoring and improvements are expected before and after 5.0 release: https://github.com/opencv/opencv/issues/25012

### Updated HAL

- 5+4.x: Many new entries have been added to OpenCV HAL, allowing various vendors to provide custom acceleration to OpenCV functions. In 5.0 gold some more new HAL entries will be added.
- 5+4.x: In some cases vendors provide super-fast implementations that are unfortunately not 100% compatible with OpenCV. To let user to choose between speed and accuracy in some critical places, OpenCV introduced the optional `AlgorithmHint hint` parameter to several functions, which is set to `ALGO_HINT_DEFAULT` by default (which is equivalent to `ALGO_HINT_ACCURATE` unless user compiled OpenCV with `ALGO_HINT_DEFAULT=ALGO_HINT_FAST` (`-DOPENCV_ALGO_HINT_DEFAULT=ALGO_HINT_APPROX` option in cmake).
- 5+4.x: Universal intrinsics for math functions (`v_exp`, `v_log`, `v_erf`, `v_sincos`) have been added to accelerate deep learning inference, image processing and other algorithms.
- FP16 (i.e. half-precision) universal intrinsics have been added into ARMv8 NEON and RISC-V RVV backends. In both cases FP16 SIMD arithmetics is not available by default, the code needs to be built with special options. The corresponding parts of OpenCV use our runtime dispatching mechanism, which chooses the best-suited flavors of kernels depending on the actual client hardware.
- 5.0, 5.x: UMat will be extended to be able to store any CPU or non-CPU array/tensor. That is, from an OpenCL-only solution (T-API) we now migrate to a universal heterogeneous API (we might call it U-API or “non-CPU HAL”) and UMat will be the main data container for it. Many other improvements are expected as well: https://github.com/opencv/opencv/issues/25019, https://github.com/opencv/opencv/issues/25025

### Updated DNN (Deep Learning Inference Module)

- The new engine has been introduced that now co-exists with the old engine. The new engine provides better support for dynamic shapes and other modern ONNX features. By 5.0 gold it will also provide much better coverage of ONNX specification than the old engine; now the coverage is comparable.
- Added parameter `int engine = ENGINE_AUTO` to `cv::dnn::readNet()` to control which engine is used to load and further run the model. By default, we try the new engine first and if it fails to load the model, fall back to the old engine. We can also force the new engine or the old engine. Because of the different internal representation the engine cannot be switched after the model is loaded.
- Parsers for ONNX, Caffe, TF and TFLite formats have been updated to support the engine selection.
- 5.0, 5.x: currently, the new engine only supports the default backend and CPU target. It’s planned to enable more backends and targets by 5.0 gold and even more backends in subsequent 5.x releases [#26198](https://github.com/opencv/opencv/issues/26198).

### Updated 3D/Calib

- 5+4.x: Significantly more efficient USAC framework (especially in the case of noisy datasets) is now used for RANSAC-based algorithms to estimate homography, essential matrix, solve PnP problem etc. See https://docs.opencv.org/5.x/de/d3e/tutorial_usac.html
- New Levenberg–Marquardt algorithm implementation. It's faster and more accurate.
- Efficient multi-camera calibration framework has been added to calib module. It includes smart initialization and USAC-based optimization pipeline to compute relative positions of all simultaneously calibrated cameras w.r.t. the 1st camera. Various camera configurations are supported (all pinhole cameras, all fisheye cameras and the mixed case). See [tutorial](https://docs.opencv.org/5.x/d6/d36/tutorial_multiview_camera_calibration.html) for more details.
- Initiated work on basic mesh processing and point cloud processing algorithms: TSDF, ICP, etc. 
- Added importers and exporters for some popular point cloud formats, such as .ply and .obj.

### Revised Samples

- Revised the following deep learning samples: classification, segmentation, object detection, edge detection, tracking, person reid. All the samples use a collection of models that can be conveniently downloaded with `cd <opencv>/samples/dnn && python3 download_models.py`.
- Added experimental samples for LLM (GPT2) and diffusion (LDM) models.

## Migration for 4.x

TBD