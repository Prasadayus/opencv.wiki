This page holds the complete CPU inference benchmarks for the new OpenCV 5.x DNN engine,
compared against ONNX Runtime. For the summary and context, see the
[Performance section of the OpenCV 5 page](OpenCV-5#radically-revised-dnn-module).

## How to read these tables

* All numbers are **inference time in milliseconds (lower is better)**.
* Columns:
  * **OpenCV** — the new OpenCV 5.x DNN engine.
  * **ONNX Runtime (1.23.2)** — the official ONNX Runtime release published as a pip
    package (`pip install onnxruntime`).
  * **ONNX Runtime (1.25.1)** — the official ONNX Runtime binaries published on the
    project's [GitHub releases](https://github.com/microsoft/onnxruntime/releases) page.
* `error` marks a model that failed to run in that configuration; `—` marks a
  measurement that is not yet available.

---

## Intel i9

| Model | OpenCV | ONNX Runtime (1.23.2) | ONNX Runtime (1.25.1) |
|---|---|---|---|
| BiRefNet | 7178 | 10290 | 9503.1 |
| BlazeFace | 1.11 | 0.7 | 1.03 |
| depth_anything | 135.35 | 122.43 | 126.5 |
| Dinov2 | 21 | 33 | 26.5 |
| Dinov3 | 16 | 26 | 14.5 |
| NAFNet | 1826 | 1498 | 1518.85 |
| NanoTrack | 0.67 | 0.78 | 0.71 |
| owlv2 | 1074.73 | 1532.25 | 1542.6 |
| ppocr | 152.9 | 168.2 | 161.8 |
| RAFT | 1193 | 671.9 | 685.2 |
| RealEsrGAN | 488 | 554 | 580 |
| RetinaFACE | 23.63 | 19.76 | 21 |
| RTMPose | 6.1 | 7.6 | 4.8 |
| SAM2 ENCODER | 2350.57 | 2257.88 | 2280.78 |
| SAM2 DECODER | 22.77 | 9.55 | 10.94 |
| SAM3 (Encoder) | 7753.16 | 6342.1 | 6194.47 |
| SAMURAI (Encoder) | 1104.8 | 1054.6 | 1074.7 |
| SAMURAI (Decoder) | 22 | 29 | 30.7 |
| Segformer | 172 | 149 | 152.6 |
| SigLip | 23.67 | 26.95 | 26.28 |
| SwinIR | 225.7 | 164.6 | 164.7 |
| trOCR (Encoder) | 120 | 113.2 | 106.8 |
| trOCR (Decoder) | 47.3 | 38 | 38.9 |
| U2 Net | 105 | 100.5 | 100 |
| X-Feat | 6.2 | 11.9 | 10.3 |
| yolo26m_seg | 110.2 | 109.1 | 105 |
| yolo26n_seg | 17 | 16.6 | 15.9 |
| yolo26n | 83 | 64 | 103 |
| yunet | 4.04 | 1.52 | 2.34 |
| RF-DETR | 93.3 | 97.6 | 97.4 |
| RT-DETR | 118.6 | 104.3 | 99.9 |
| Grounding DINO | 1845 | 1919 | 1862 |
| Fast Neural Style | 14.86 | 60 | 40.89 |
| AlexNet_ONNX | 6.67 | 6.12 | 6.23 |
| GoogLeNet_ONNX | 4.04 | 4.46 | 4.58 |
| SqueezeNet_ONNX | 1.12 | 0.84 | 0.86 |
| DenseNet121_ONNX | 15.14 | 11.85 | 10.92 |
| Inception_ONNX | 3.37 | 4.2 | 4.27 |
| ResNet_18_v1 | 3.46 | 3.07 | 3.06 |
| ResNet_50_v1 | 7.28 | 6.71 | 6.78 |
| ResNet50_QDQ | 4.39 | 5.42 | 5.53 |
| MobileNetv2 | 1.35 | 1.04 | 1.06 |
| EfficientNet | 6.32 | 3.46 | 3.49 |
| VIT_B_32 | 13.99 | 12.58 | 12.57 |
| VIT_Base_Patch16_224 | 38.2 | 35.36 | 35.68 |
| DeiT_Tiny_Patch16_224 | 6.41 | 4.92 | 4.89 |
| MobileViT_XS | 5.81 | 6.77 | 5.39 |
| MobileViTv2_100 | 7.07 | 8.75 | 7.09 |
| BEiT_Base_Patch16_224 | 42.36 | 36.14 | 35.83 |
| YOLOv3 | 13.35 | 14.43 | 14.78 |
| YOLOv4 | 106.09 | 178.44 | 179.31 |
| YOLOv4_tiny | 6.94 | 6.23 | 6.47 |
| YOLOv5 | 9.39 | 9.45 | 8.67 |
| YOLOv8 | 12.42 | 13.9 | 12.98 |
| YOLOX | 24.16 | 25.59 | 23.8 |
| MobileNet_SSD_v1_ONNX | 10.56 | 7.3 | 7.15 |
| SFace | 1.92 | 3.74 | 3.87 |
| MPPalm | 1.9 | 2.08 | 2.12 |
| MPHand | 1.94 | 0.63 | 1.32 |
| MPPose | 6.17 | 2.82 | 2.79 |
| PPHumanSeg | 2.16 | 2.38 | 2.45 |
| CRNN | 15.56 | 1.84 | 1.79 |
| VitTrack | 1.31 | 0.98 | 1.04 |
| BERT | 11.33 | 11.68 | 11.71 |
| FacePaint | 422.39 | 441.85 | 478.35 |

---

## Intel i7

| Model | OpenCV | ONNX Runtime (1.23.2) | ONNX Runtime (1.25.1) |
|---|---|---|---|
| BiRefNet | 14649.64 | 16904.167 | 18964.991 |
| BlazeFace | 1.657 | 0.873 | 0.9 |
| depth_anything | 324.342 | 355.83 | 332.495 |
| Dinov2 | 40.463 | 52.308 | 72.477 |
| Dinov3 | 34.924 | 27.301 | 27.967 |
| NAFNet | 5231.817 | 3386.681 | 3424.311 |
| NanoTrack | 1.71 | 1.11 | 1.12 |
| owlv2 | 2761.63 | 4541.06 | 3809.29 |
| ppocr | 340.8 | 237 | 235 |
| RAFT | error | error | 1041.5 |
| RealEsrGAN | 1664.339 | 1400.183 | 1394.293 |
| RetinaFACE | 73.02 | 77.55 | 77.54 |
| RTMPose | 15.723 | 10.369 | 12.87 |
| SAM2 ENCODER | 5669.38 | 7058.74 | 7261.39 |
| SAM2 DECODER | 52.03 | 27.54 | 30.29 |
| SAM3 (Encoder) | 20133.3 | 15845.71 | 15859.25 |
| SAMURAI (Encoder) | 2457.7 | 2201 | 2222.2 |
| SAMURAI (Decoder) | 48.3 | 22.7 | 24.1 |
| Segformer | 503.91 | 457.58 | 453.72 |
| SigLip | 91.35 | 71.69 | 72.51 |
| SwinIR | 688.242 | 487.109 | 485.465 |
| trOCR (Encoder) | 234.3 | 219.1 | 217.3 |
| trOCR (Decoder) | 94.4 | 74.3 | 75.9 |
| U2 Net | 306.478 | 258.379 | 249.562 |
| X-Feat | 14.358 | 15.488 | 22.187 |
| yolo26m_seg | 373.5 | 306 | 391.9 |
| yolo26n_seg | 43.7 | 48.8 | 43.4 |
| yolo26n | 24.9 | 22.9 | 19 |
| yunet | 10.7 | 3.5 | 4.68 |
| RF-DETR | 226.6 | 225.8 | 227.4 |
| RT-DETR | 313.1 | 272.5 | 243.8 |
| Grounding DINO | 4277.66 | 6170.32 | 4459.09 |
| Fast Neural Style | 43.759 | 48.233 | 75.517 |
| AlexNet_ONNX | 14.08 | 14.74 | 14.88 |
| GoogLeNet_ONNX | 10.44 | 11.55 | 11.59 |
| SqueezeNet_ONNX | 3.58 | 1.49 | 1.6 |
| DenseNet121_ONNX | 35.03 | 18.39 | 17.71 |
| Inception_ONNX | 11.02 | 9.91 | 10.91 |
| ResNet_18_v1 | 10.34 | 6.12 | 6.15 |
| ResNet_50_v1 | 18.51 | 13.23 | 13.28 |
| ResNet50_QDQ | 64.39 | 12.04 | 11.79 |
| MobileNetv2 | 3.51 | 2.06 | 2.11 |
| EfficientNet | 14.03 | 6.93 | 7.01 |
| VIT_B_32 | 33.83 | 32.78 | 33.12 |
| VIT_Base_Patch16_224 | 76 | 69.99 | 69.1 |
| DeiT_Tiny_Patch16_224 | 11.02 | 7.35 | 7.4 |
| MobileViT_XS | 12.13 | 12.77 | 10.32 |
| MobileViTv2_100 | 17.09 | 16.25 | 13.55 |
| BEiT_Base_Patch16_224 | 80.89 | 75.27 | 85.87 |
| YOLOv3 | 38.8 | 30.41 | 31.09 |
| YOLOv4 | 331.39 | 796.22 | 794.21 |
| YOLOv4_tiny | 20.18 | 21.14 | 21.35 |
| YOLOv5 | 22.86 | 20.43 | 16.44 |
| YOLOv8 | 28.82 | 26.91 | 25.54 |
| YOLOX | 68.33 | 95.91 | 83.79 |
| MobileNet_SSD_v1_ONNX | 29.75 | 16 | 15.64 |
| SFace | 5.1 | 7.15 | 9.15 |
| MPPalm | 4.46 | 3.31 | 3.4 |
| MPHand | 4.39 | 1.37 | 1.27 |
| MPPose | 11.73 | 4.45 | 5.37 |
| PPHumanSeg | 6.43 | 3.83 | 3.95 |
| CRNN | 33.08 | 3.18 | 2.99 |
| VitTrack | 3.38 | 1.12 | 1.1 |
| BERT | 23.92 | 18.87 | 18.98 |
| FacePaint | 877.13 | 1206.66 | 1221.76 |

---

## Apple M1

| Model | OpenCV | ONNX Runtime (1.23.2) | ONNX Runtime (1.25.1) |
|---|---|---|---|
| BiRefNet | 32483.861 | 24670.621 | 26350.284 |
| BlazeFace | 1.755 | 0.629 | 0.669 |
| depth_anything | 398.525 | 594.799 | 554.114 |
| Dinov2 | 98.259 | 120.146 | 112.244 |
| Dinov3 | 86.7 | 87.2 | 82.6 |
| NAFNet | 3730 | 4307.4 | 3809.2 |
| NanoTrack | 2.4 | 3.04 | 2.32 |
| owlv2 | 7635.68 | 9469.04 | 9513.23 |
| ppocr | 323.7 | 292.3 | 273.9 |
| RAFT | 643.9 | 637.8 | — |
| RealEsrGAN | 1868.913 | 2900.204 | 2771.789 |
| RetinaFACE | 166.67 | 218.8 | 217.91 |
| RTMPose | 33.3 | 43.7 | 45.1 |
| SAM2 ENCODER | 7454.963 | 8675.534 | 8555.085 |
| SAM2 DECODER | 42.826 | 26.578 | 25.444 |
| SAM3 (Encoder) | error | 6040.38 | 7222.96 |
| SAMURAI (Encoder) | 2717.2 | 3547.2 | 3376.2 |
| SAMURAI (Decoder) | 43.5 | 31.7 | 28.7 |
| Segformer | 448.4 | 556.5 | 523 |
| SigLip | 125.5 | 136.2 | 130.6 |
| SwinIR | 994 | 1020.3 | 1006.5 |
| trOCR (Encoder) | 353.4 | 447.8 | 409 |
| trOCR (Decoder) | 95.7 | 114.4 | 107.3 |
| U2 Net | 816.039 | 1004.697 | 1005.142 |
| X-Feat | 38.21 | 35.772 | 36.017 |
| yolo26m_seg | 974.3 | 1000 | 950.1 |
| yolo26n_seg | 85.6 | 104.3 | 107.5 |
| yolo26n | 55.6 | 64 | 63.4 |
| yunet | 11.95 | 11.82 | 12.82 |
| RF-DETR | 297.8 | 302.7 | 301.8 |
| RT-DETR | 408.4 | 364.5 | 363.8 |
| Grounding DINO | 10319.89 | 3711.4 | 3941.3 |
| Fast Neural Style | 49.761 | 68.579 | 71.228 |
| AlexNet_ONNX | 10.29 | 11.87 | 11.89 |
| GoogLeNet_ONNX | 15.05 | 17.92 | 17.52 |
| SqueezeNet_ONNX | 3.8 | 3.66 | 3.53 |
| DenseNet121_ONNX | 38.23 | 32.71 | 32.36 |
| Inception_ONNX | 14.79 | 17.21 | 16.95 |
| ResNet_18_v1 | 13.25 | 18.26 | 18.18 |
| ResNet_50_v1 | 27.58 | 37.65 | 37.19 |
| ResNet50_QDQ | 16.52 | 11.31 | 11.19 |
| MobileNetv2 | 5.61 | 6.23 | 6.16 |
| EfficientNet | 20.67 | 23.43 | 23.19 |
| VIT_B_32 | 38.11 | 38.35 | 44.76 |
| VIT_Base_Patch16_224 | 126.94 | 144.84 | 143.61 |
| DeiT_Tiny_Patch16_224 | 16.62 | 13.57 | 13.33 |
| MobileViT_XS | 16.23 | 16.88 | 16.6 |
| MobileViTv2_100 | 22.34 | 23.63 | 23.33 |
| BEiT_Base_Patch16_224 | 131.79 | 148.73 | 147.36 |
| YOLOv3 | 51.76 | 74.1 | 72.7 |
| YOLOv4 | 482.87 | 1080.94 | 1001.12 |
| YOLOv4_tiny | 26.76 | 37.48 | 37.3 |
| YOLOv5 | 34.35 | 32.69 | 34.26 |
| YOLOv8 | 41.13 | 54.19 | 54.71 |
| YOLOX | 106.91 | 146.05 | 144.73 |
| MobileNet_SSD_v1_ONNX | 21.34 | 18.02 | 17.86 |
| SFace | 5.68 | 7.95 | 7.71 |
| MPPalm | 5.87 | 7.32 | 7.08 |
| MPHand | 5.35 | 4.3 | 4.11 |
| MPPose | 10.71 | 6.2 | 6.17 |
| PPHumanSeg | 7.85 | 8.62 | 8.46 |
| CRNN | 29.3 | 8.04 | 7.71 |
| VitTrack | 2.71 | 1.58 | 1.45 |
| BERT | 16.84 | 16.67 | 17.77 |
| FacePaint | 1079.25 | 1237.22 | 1231.11 |

---

## Apple M5

| Model | OpenCV | ONNX Runtime (1.23.2) | ONNX Runtime (1.25.1) |
|---|---|---|---|
| BiRefNet | 13746.997 | 11567.562 | 15144.133 |
| BlazeFace | 1.406 | 0.79 | 1.39 |
| depth_anything | 220.546 | 433.581 | 228.585 |
| Dinov2 | 37.745 | 57.697 | 38.512 |
| Dinov3 | 25.51 | 27.35 | 25.33 |
| NAFNet | 2581.816 | 3260.985 | 2649.351 |
| NanoTrack | 1.54 | 1.28 | 1.61 |
| owlv2 | 2181.32 | 5031.83 | 2427.6 |
| ppocr | 139.3 | 137.9 | 139.5 |
| RAFT | 4336 | 2045.5 | 4415.1 |
| RealEsrGAN | 1138.484 | 2230.697 | 1210.61 |
| RetinaFACE | 45.8 | 98.99 | 45.86 |
| RTMPose | 12.572 | 17.863 | 12.479 |
| SAM2 ENCODER | 3900.4 | 5775.58 | 4072.64 |
| SAM2 DECODER | 27.18 | 19.83 | 27.11 |
| Segformer | 292.8 | 413.32 | 297.31 |
| SigLip | 81.73 | 112.14 | 81.61 |
| SwinIR | 351.618 | 544.367 | 398.654 |
| trOCR (Encoder) | 204 | 340.3 | 209.4 |
| trOCR (Decoder) | 58.9 | 85.7 | 60.1 |
| U2 Net | 309.222 | 426.483 | 299.946 |
| X-Feat | 24.095 | 27.317 | 24.149 |
| yolo26m_seg | 252.1 | 397.5 | 252.1 |
| yolo26n_seg | 31.7 | 43.5 | 31.7 |
| yolo26n | 22.7 | 28 | 21.6 |
| yunet | 5.18 | 6.76 | 5.17 |
| RF-DETR | 213.3 | 300.8 | 205.4 |
| RT-DETR | 302.8 | 354.2 | 301.9 |
| Grounding DINO | 7697.07 | 2820.51 | 7740.43 |
| Fast Neural Style | 31.426 | 66.934 | 32.235 |
| AlexNet_ONNX | 5.85 | 9.84 | 5.96 |
| GoogLeNet_ONNX | 11.4 | 14.25 | 11 |
| SqueezeNet_ONNX | 3.47 | 3.24 | 3.83 |
| DenseNet121_ONNX | 39.85 | 26.66 | 39.75 |
| Inception_ONNX | 10.41 | 13.15 | 10.04 |
| ResNet_18_v1 | 7.71 | 14.63 | 7.75 |
| ResNet_50_v1 | 16.05 | 30.44 | 16.07 |
| ResNet50_QDQ | 11.27 | 6.77 | 11.25 |
| MobileNetv2 | 4.96 | 5.7 | 4.91 |
| EfficientNet | 19.89 | 18.78 | 20.06 |
| VIT_B_32 | 28.13 | 30.34 | 28.2 |
| VIT_Base_Patch16_224 | 76.68 | 112.38 | 76.86 |
| DeiT_Tiny_Patch16_224 | 16.94 | 10.75 | 17.16 |
| MobileViT_XS | 13.57 | 14.12 | 14.07 |
| MobileViTv2_100 | 16.59 | 18.84 | 16.58 |
| BEiT_Base_Patch16_224 | 82.97 | 113.56 | 83.49 |
| YOLOv3 | 27.26 | 48.47 | 27.31 |
| YOLOv4 | 238.16 | 621.72 | 241.8 |
| YOLOv4_tiny | 14.87 | 25.98 | 14.73 |
| YOLOv5 | 22.48 | 24.98 | 22.4 |
| YOLOv8 | 24.25 | 38.33 | 24.91 |
| YOLOX | 54.38 | 103.61 | 54.33 |
| MobileNet_SSD_v1_ONNX | 19.05 | 14.51 | 18.8 |
| SFace | 3.88 | 6.5 | 3.95 |
| MPPalm | 5.02 | 5.73 | 5 |
| MPHand | 4.94 | 3.41 | 5.03 |
| MPPose | 9.65 | 5.47 | 9.69 |
| PPHumanSeg | 6.15 | 6.4 | 5.98 |
| CRNN | 24.06 | 5.91 | 24.14 |
| VitTrack | 2.36 | 1.43 | 2.33 |
| BERT | 13.78 | 12.46 | 13.54 |
| FacePaint | 604.23 | 755.25 | 613.01 |

---

## AMD

| Model | OpenCV | ONNX Runtime (1.23.2) | ONNX Runtime (1.25.1) |
|---|---|---|---|
| BiRefNet | 5812.648 | 7956.232 | 9830.294 |
| BlazeFace | 0.94 | 1.55 | 3.21 |
| depth_anything | 93.037 | 238.37 | 240.39 |
| Dinov2 | 13.761 | 34.23 | 45.186 |
| Dinov3 | 14.313 | 14.275 | 14.594 |
| NAFNet | 2009.587 | 2654.669 | 2794.632 |
| NanoTrack | 0.88 | 1.4 | 0.78 |
| owlv2 | 716.71 | 1730.56 | 1722.6 |
| ppocr | 158.7 | 137.8 | 207 |
| RAFT | — | — | — |
| RealEsrGAN | 561.708 | 1192.607 | 1162.763 |
| RetinaFACE | 23.23 | 41.92 | 27.24 |
| RTMPose | 5.828 | 5.595 | 7.347 |
| SAM2 ENCODER | 1813.17 | 2230.83 | 2331.81 |
| SAM2 DECODER | 18.44 | 11.77 | 12.99 |
| SAM3 (Encoder) | 7619.52 | — | — |
| SAMURAI (Encoder) | 979.3 | 1141.5 | 1246.1 |
| SAMURAI (Decoder) | 19.8 | 15.6 | 16.3 |
| Segformer | 170.09 | 285.48 | 307.94 |
| SigLip | 31.11 | 77.18 | 73.06 |
| SwinIR | 249.553 | 403.575 | 270.99 |
| trOCR (Encoder) | — | — | — |
| trOCR (Decoder) | — | — | — |
| U2 Net | 102.212 | 167.047 | 161.191 |
| X-Feat | 6.226 | 10.222 | 11.463 |
| yolo26m_seg | 110.8 | 228.1 | 154.9 |
| yolo26n_seg | 20.5 | 60.4 | 40.6 |
| yolo26n | 13.6 | 28.1 | 30.7 |
| yunet | 4.87 | 6.37 | 5.16 |
| RF-DETR | 73.5 | 168.6 | 176.9 |
| RT-DETR | 117.9 | 180 | 154.1 |
| Grounding DINO | 1690.48 | 2981.08 | 2986.07 |
| Fast Neural Style | 15.449 | 30.969 | 27.634 |
| AlexNet_ONNX | 6.21 | 10.23 | 13.45 |
| GoogLeNet_ONNX | 3.82 | 8.44 | 8.66 |
| SqueezeNet_ONNX | 1.42 | 2.16 | 2.62 |
| DenseNet121_ONNX | 22.41 | 27.15 | 27.09 |
| Inception_ONNX | 3.59 | 8.16 | 6.76 |
| ResNet_18_v1 | 3.25 | 4.9 | 5.11 |
| ResNet_50_v1 | 8.1 | 11.58 | 6.73 |
| ResNet50_QDQ | 3.69 | 9.33 | 7.13 |
| MobileNetv2 | 2.13 | 3.3 | 3.48 |
| EfficientNet | 10.02 | 5.56 | 7.26 |
| VIT_B_32 | 11.93 | 24.86 | 17.29 |
| VIT_Base_Patch16_224 | 27.69 | 58.06 | 55.4 |
| DeiT_Tiny_Patch16_224 | 5.21 | 10.21 | 10.4 |
| MobileViT_XS | 6.45 | 23.7 | 14.86 |
| MobileViTv2_100 | 7.92 | 27.27 | 15.72 |
| BEiT_Base_Patch16_224 | 29.48 | 33.75 | 62.29 |
| YOLOv3 | 13.72 | 22.99 | 24.78 |
| YOLOv4 | 121.24 | 367.99 | 338.87 |
| YOLOv4_tiny | 7.48 | 6.36 | 12.94 |
| YOLOv5 | 12.03 | 20.43 | 28.4 |
| YOLOv8 | 14.65 | 47.53 | 21.95 |
| YOLOX | 25.37 | 69.01 | 38.93 |
| MobileNet_SSD_v1_ONNX | 14.27 | 14.99 | 14.87 |
| SFace | 1.82 | 4.36 | 3.43 |
| MPPalm | 2.04 | 3.31 | 8.7 |
| MPHand | 2.65 | 2 | 2.43 |
| MPPose | 6.01 | 9.63 | 10.81 |
| PPHumanSeg | 2.45 | 5.88 | 5.02 |
| CRNN | 12.28 | 2.98 | 2.62 |
| VitTrack | 1.36 | 2.35 | 3.18 |
| BERT | 10.95 | 28.38 | 25.74 |
| FacePaint | 347.4 | 634.32 | 652.3 |

---

*Back to the [OpenCV 5 release notes](OpenCV-5).*
