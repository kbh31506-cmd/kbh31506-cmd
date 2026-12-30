# 졸업작품 개발 노트 | 탐지 이후의 기록 연결

[상세 소개](README.md) · [실제 화면](docs/demo/README.md) · [원본 후보 노트북](https://github.com/kbh31506-cmd/Graduation_Project/blob/main/notebooks/Untitled43.ipynb)

## 1. 왜 탐지 결과를 프레임 간 연결했는가

YOLOv4의 출력은 개별 영상 프레임에서 사람으로 판단된 경계 상자입니다. 앞 프레임의 사람과 현재 사람이 같은 객체인지 자체적으로 보장하지 않습니다. 프레임마다 새 객체로 처리하면 체류시간을 이어 갈 수 없습니다.

원본 노트북은 이전 프레임의 상자와 현재 프레임의 상자 간 IoU를 계산했습니다. 사전학습 모델을 OpenCV DNN으로 사용했으며 직접 학습한 모델이 아닙니다.

![경계 상자 IoU 개념도](docs/portfolio/diagrams/iou.png)

실제 소스의 핵심 계산:
```python
inter_area = inter_width * inter_height
box1_area = w1 * h1
box2_area = w2 * h2
union_area = box1_area + box2_area - inter_area
iou = inter_area / union_area if union_area > 0 else 0
```

## 2. 상태 자료 구조

`tracked_objects`: 이전 상태. ID별 최초 OpenCV tick, 좌표(x,y,w,h), lost_count를 튜플로 보존.

`current_objects`: 현재 프레임에서 매칭한 상태 및 일부 잠시 미탐지된 기존 기록. 프레임 종료 시 tracked_objects로 교체.

`next_id`: 매칭 대상이 없을 때 증가하는 ID 발급 값.

### 기존 ID 유지 / 새 ID 발급

- 기존 객체와 IoU 계산 후 0.25보다 크고 가장 높은 값을 선택.
- 기존 ID가 없으면 next_id 증가, 현재 tick을 최초 시각으로 저장.
- 대응하면 기존 최초 tick 유지.
- 현재 코드에는 기존 ID의 일대일 배정 제약이 없으므로 여러 사람의 상자가 동일 ID에 연결될 수 있습니다.

### 미탐지 기록

현재 객체에 없는 이전 기록은 lost_count를 증가시킵니다. lost_count가 10 미만인 동안 보관하며 그 이후에도 최초 시각부터 경과가 3초 미만이면 유지할 수 있습니다. 다시 매칭되었을 때 원본은 기존 lost_count를 그대로 가져옵니다. 연속 미탐지 횟수의 정확한 재설정은 별도 보완이 필요합니다.

## 3. 통계가 실제 화면과 달라지는 이유

사람이 잠시 사라지거나 가려졌을 때 보관 중인 기록까지 포함될 수 있으므로 표시되는 상자 수와 통계의 객체 기록 수가 다릅니다. 원본의 person_count 식은 현재 class_ids 존재 여부에 의존합니다. 보존 영상 전체 재실행에서 677개 프레임에 기록 수와 표시 상자 수의 차이가 관찰되었습니다.

![실제 500번째 프레임 검증 화면](docs/demo/runtime-20261230/frame-0500.jpg)

![같은 프레임의 실제 통계창](docs/demo/runtime-20261230/statistics-0500.png)

## 4. 시간 계산의 실제 구현과 보완 방향

객체의 경과 시간은 `(cv2.getTickCount() - stored_start_time) / cv2.getTickFrequency()`로 계산합니다. 이는 CPU 처리 경과 시간이고 입력 영상의 재생 시각과 같다고 볼 수 없습니다. 최근 5분 평균은 time.time()과 새 ID를 발급할 때 tick으로 갱신하는 start_time을 함께 사용하며, 프레임별 실제 timestamp를 저장하지 않습니다. 가장 긴 기록 역시 5분 범위로 갱신하지 않습니다.

향후 영상 timestamp를 별도로 사용하고 정답 ID가 표시된 영상으로 ID 전환/정확도 및 체류시간 오차를 측정할 수 있습니다. 현재 구현 성능으로 주장하지 않습니다.

## 5. 검증 범위

![실행 검증 결과](docs/portfolio/diagrams/verification.png)

2026.12.30 Python 3.12/OpenCV 4.10.0.84 CPU에서 저장 영상 23.86초, 1,193프레임 전부를 처리했습니다(약 398초). 원본 알고리즘 변경 없이 입력 경로와 GUI 캡처만 변경. 사람이 표시되고 객체별 기록과 통계가 출력되는지 확인했습니다. 웹캠 및 실시간 성능이나 정량 정확도는 미검증입니다.
