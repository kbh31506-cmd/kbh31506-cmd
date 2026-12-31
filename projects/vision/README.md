# 매장 방문자 수 집계 | 2024 졸업작품

**실시간 웹카메라 영상을 활용한 매장 방문자 수 집계 및 출력 시스템**

영상에서 사람을 탐지한 뒤 프레임 사이의 위치 정보를 비교해 객체별 기록을 유지하고, 인원수와 체류시간을 통계 창에 출력하는 프로젝트입니다. 사람 탐지는 사전학습 YOLOv4, 추적과 통계는 Python 코드로 구현했습니다.

[원본 소스](https://github.com/kbh31506-cmd/Graduation_Project) · [실제 실행 화면](docs/demo/README.md) · [포트폴리오 PDF](docs/portfolio/portfolio.pdf) · [개발 노트](NOTES.md)

![보존 영상 500번째 프레임 실제 출력](docs/demo/runtime-20261230/frame-0500.jpg)

## 실행 검증

![원본 후보 노트북 전체 영상 재실행 결과](docs/portfolio/diagrams/verification.png)

2026.12.30 Python 3.12 및 OpenCV 4.10.0.84 CPU 환경에서 2024.11.14 저장 원본 후보 Untitled43.ipynb를 보존 MP4 영상으로 재실행했습니다. 영상 길이 23.86초(50 fps), 1,193프레임 전부 처리, CPU 처리 약 398초였습니다. 영상의 실제 시간과 처리 경과 시간을 구분하며 실제 웹캠과 실시간 성능, 고유 방문자 집계 정확도를 검증한 것은 아닙니다.

![실제 탐지 및 통계 출력 GIF](docs/demo/runtime-20261230/detection.gif)

[실제 MP4 발췌(약 14초)](docs/demo/runtime-20261230/detection.mp4) · 2026.12.31 같은 영상과 원본 코드로 다시 실행한 실제 탐지·통계 출력이며, 무료 사용 영상(사용자 확인)을 그대로 사용했습니다.

## 기술 스택과 구조

Python · Jupyter Notebook · OpenCV DNN · YOLOv4 · NumPy · Pillow

![원본 코드 기준 영상 처리 순서](docs/portfolio/diagrams/pipeline.png)

| 단계 | 구현 |
| --- | --- |
| 영상 입력 | VideoCapture로 저장 MP4 파일 읽기, blobFromImage 크기 224×224 |
| 탐지 | DNN forward 후 person, confidence > 0.45 |
| 중복 상자 제거 | NMSBoxes의 score threshold 0.5, NMS threshold 0.4 |
| 기록 연결 | 기존 경계 상자와 IoU 비교, 0.25를 초과하는 최댓값으로 ID 연결 |
| 시간·상태 | 최초 tick 보존, lost_count 관리, 경과시간 계산 |
| 표시 | OpenCV 상자·시간·라벨, Pillow 한글 통계 창 |

## 핵심 구현: 객체 기록 연결

사람이 다음 프레임에서도 나타났을 때 동일한 객체 기록을 이어 갈 수 있도록 이전 상자와 현재 상자의 교집합/합집합 비율을 계산했습니다. 대응하지 않으면 새 ID를 생성합니다. 얼굴 인식이나 개인 식별 기술이 아닙니다.

![IoU 계산 개념도, 실제 프레임이 아닌 코드 도식](docs/portfolio/diagrams/iou.png)

실제 구현 코드와 한계는 [개발 노트](NOTES.md)에 정리했습니다.

## 실제 통계 출력

![전체 재실행의 5번째 프레임 실제 탐지 출력](docs/demo/cover.jpg)

![같은 검증에서 5번째 프레임의 실제 통계창](docs/demo/statistics.png)

당시 통계창의 10은 객체 기록 수입니다. 잠시 탐지되지 않아도 보관되는 객체가 있으므로 현재 표시 상자 수나 고유 방문객 누적 수와 일치한다고 볼 수 없습니다. 전체 영상 검증에서도 677개 프레임에서 보관 기록 수와 표시 상자 수가 달랐습니다.

## 소스와 재현 범위

- [Untitled43.ipynb](https://github.com/kbh31506-cmd/Graduation_Project/blob/main/notebooks/Untitled43.ipynb): 원본 후보
- [실행 방법](https://github.com/kbh31506-cmd/Graduation_Project/blob/main/docs/RUN_GUIDE.md): Windows 경로, Python 패키지, 사전학습 모델, 본인이 사용할 권한이 있는 영상 필요
- [Releases](https://github.com/kbh31506-cmd/Graduation_Project/releases): 실행 준비 패키지

원본과 검증본의 알고리즘은 동일하며 입력 경로와 GUI 출력 캡처만 검증 환경에 맞췄습니다. 전시 당일 실제 코드와 일치 여부, 새 Windows PC, 웹캠, 장시간 추적 정확도는 확인하지 않았습니다. C++ 초기 얼굴·전신 탐지 실험은 Python 졸업작품과 별개입니다.
