# Yahboom Jetson Nano 4GB(B01/SUB) 교육 커리큘럼

본 저장소는 [Yahboom Jetson Nano 튜토리얼](https://www.yahboom.net/study/jetson-nano/6818)을 바탕으로, 실습 중심의 교육용 커리큘럼으로 정리한 자료입니다.

## 학습 경로

1. 저희가 제공하는 이미지를 반드시 구워서 사용하세요. <br>
만약 Jetson Nano B01 공식 이미지를 구우면 관련 AI 환경을 직접 구축해야 합니다.  <br>
이 과정에서 설명하기 어려운 오류가 발생할 수 있으며, 해결 방법을 직접 찾아야 합니다.  <br>
이미지 굽기 방법은 Jetson Nano B01 SUB 보드 기본 튜토리얼 2장 을 참고하세요. <br>

2. 두 장의 이미지를 제공합니다. 

(1) AI 빅 모델 패키지를 구매하신 경우 , 받으신 TF 카드의 기본 이미지는 AI 빅 모델 이미지이며,  <br>
이는 AI 빅 모델 개발 챕터 실행에만 적합합니다. 다른 챕터의 케이스를 실행 해야 하는 경우 ,  <br>
"Factory Image_ROS+AI Vision" 폴더 의 이미지를 구워주세요 . <br>

(2) AI 빅 모델 패키지 이외의 TF 카드가 포함된 패키지**를 구매한 경우,  <br>
수령한 TF 카드에 있는 기본 이미지 Factory Image_ROS+AI Vision을 사용 하여  <br>
AI 빅 모델 개발을 제외한 모든 튜토리얼을 직접 실행할 수 있습니다.  <br>
ROS+AI Vision용 팩토리 이미지를 직접 설치하려면 USB 드라이브 또는 TF 카드 사용 여부에 따라 이미지 버전을 선택해야 합니다.  <br>
TF 카드 버전의 경우 Images(Carrier Board Slot) 폴더의 이미지를 사용하고,  <br>
USB 드라이브 버전의 경우 Images 폴더의 이미지를 사용하십시오. <br>

3. 이미지 굽기가 완료되고 시스템이 성공적으로 부팅되면 Jetson Nano B01에서 다음과 같은 기본 구성을 수행할 수 있습니다.

* USB 드라이브/SD 카드 확장
* SSH/VNC 로그인
* Windows와 Jetson Nano B01 간 파일 전송
* Jetson Nano B01의 저장 공간 늘리기
* 시스템 백업 등 : 제4장: 기본 시스템 설정 튜토리얼을 보실 수 있습니다.

4. Jetson Nano B01의 GPIO 포트 사용 방법을 배우고 파이썬에 대한 기본적인 이해가 있다면 5장: GPIO 하드웨어 제어 튜토리얼을 참조하세요.

5. AI 비전에 대해 더 자세히 알고 싶다면 6장: 고급 AI 비전 튜토리얼을 참조하세요.

![](index.png)

## 대상
- Yahboom Jetson Nano 4GB (B01)
- Yahboom Jetson Nano 4GB (SUB)

## 커리큘럼
| 순번 | 폴더 | 주제 |
|------|------|------|
| 01 | [01-board-camera-tutorial](01-board-camera-tutorial/) | 보드 카메라 튜토리얼 |
| 02 | [02-usb-camera-test](02-usb-camera-test/) | USB 외장 카메라 테스트 |
| 03 | [03-jupyterlab-jetcam-install](03-jupyterlab-jetcam-install/) | Jupyter Lab 및 JetCam 설치 |
| 04 | [04-tensorflow-install](04-tensorflow-install/) | TensorFlow 설치(선택) |
| 05 | [05-jetson-inference-setup](05-jetson-inference-setup/) | Jetson-inference 환경 구축(선택) |
| 06 | [06-hello-ai-world](06-hello-ai-world/) | Hello AI World |
| 07 | [07-image-classification-inference](07-image-classification-inference/) | 이미지 분류 추론 |
| 08 | [08-object-detection-inference](08-object-detection-inference/) | 객체 탐지 추론 |
| 09 | [09-semantic-segmentation](09-semantic-segmentation/) | 의미론적 분할 |
| 10 | [10-pose-estimation](10-pose-estimation/) | 자세 추정 |
| 11 | [11-action-recognition](11-action-recognition/) | 동작 인식 |
| 12 | [12-background-removal](12-background-removal/) | 배경 제거 |
| 13 | [13-monocular-depth-estimation](13-monocular-depth-estimation/) | 단안 깊이 추정 |
| 14 | [14-deepstream-setup](14-deepstream-setup/) | DeepStream 환경 구축(선택) |
| 15 | [15-car-detection](15-car-detection/) | 자동차 감지 |
| 16 | [16-yolov5-intro](16-yolov5-intro/) | YOLOv5 소개 |
| 17 | [17-yolov5-setup](17-yolov5-setup/) | YOLOv5 환경 구축(선택) |
| 18 | [18-yolov5-realtime-detection](18-yolov5-realtime-detection/) | YOLOv5 실시간 감지 |
| 19 | [19-yolov5-tensorrt](19-yolov5-tensorrt/) | YOLOv5 + TensorRT 가속 |
| 20 | [20-yolov5-tensorrt-deepstream](20-yolov5-tensorrt-deepstream/) | YOLOv5 + TensorRT + DeepStream |
| 21 | [21-mediapipe-setup](21-mediapipe-setup/) | MediaPipe 환경 구축(선택) |
| 22 | [22-mediapipe-development](22-mediapipe-development/) | MediaPipe 개발 |
| 23 | [23-user-manual](23-user-manual/) | 사용 설명서 |
| 24 | [24-yolo11-setup](24-yolo11-setup/) | YOLOv11 환경 구축 |
| 25 | [25-yolo11-cli](25-yolo11-cli/) | CLI 사용 |
| 26 | [26-yolo11-object-detection](26-yolo11-object-detection/) | 물체 감지 |
| 27 | [27-yolo11-instance-segmentation](27-yolo11-instance-segmentation/) | 인스턴스 분할 |
| 28 | [28-yolo11-pose-estimation](28-yolo11-pose-estimation/) | 자세 추정 |
| 29 | [29-yolo11-image-classification](29-yolo11-image-classification/) | 이미지 분류 |
| 30 | [30-yolo11-obb-detection](30-yolo11-obb-detection/) | 방향성 경계 상자 감지 |
| 31 | [31-yolo11-model-conversion](31-yolo11-model-conversion/) | 모델 변환 |

## 사용법
각 폴더의 README.md를 순서대로 학습하면 됩니다. (선택) 항목은 시간/목적에 따라 생략 가능합니다.

## 참고
- [Yahboom 공식 튜토리얼](https://www.yahboom.net/study/jetson-nano/6818)
