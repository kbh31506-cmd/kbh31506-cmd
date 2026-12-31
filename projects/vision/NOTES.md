# 졸업작품 개발 노트 | 탐지 이후의 기록 연결

[상세 소개](README.md) · [실제 화면](docs/demo/README.md) · [원본 후보 노트북](https://github.com/kbh31506-cmd/Graduation_Project/blob/main/notebooks/Untitled43.ipynb)

## 1. 왜 탐지 결과를 프레임 간 연결했는가

YOLOv4는 각 프레임에서 사람으로 판단한 영역의 경계 상자를 출력합니다. 이 결과만으로는 앞 프레임과 현재 프레임의 사람이 같은 객체인지 알 수 없습니다. 매 프레임을 새 객체로 처리하면 체류 시간을 이어서 계산하기 어렵습니다.

이를 위해 이전 프레임의 상자와 현재 프레임의 상자 사이의 IoU를 계산했습니다. 탐지에는 OpenCV DNN으로 불러온 사전 학습 모델을 사용했으며, 별도의 모델 학습은 진행하지 않았습니다.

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

`tracked_objects`: ID별 최초 OpenCV tick, 좌표(x, y, w, h), lost_count를 튜플로 저장한 이전 상태입니다.

`current_objects`: 현재 프레임에서 매칭한 객체와 잠시 탐지되지 않은 일부 기존 객체의 기록입니다. 프레임 처리가 끝나면 tracked_objects를 이 기록으로 갱신합니다.

`next_id`: 매칭할 기존 객체가 없을 때 새 ID를 발급하기 위한 값입니다.

### 기존 ID 유지 / 새 ID 발급

- 기존 객체와 IoU를 비교해 0.25를 넘는 값 중 가장 높은 값을 선택합니다.
- 매칭할 ID가 없으면 next_id를 증가시키고 현재 tick을 최초 시각으로 저장합니다.
- 기존 객체와 매칭되면 최초 tick을 유지합니다.
- 현재 코드에는 기존 ID의 일대일 배정 제약이 없으므로 여러 사람의 상자가 동일 ID에 연결될 수 있습니다.

### 미탐지 기록

현재 프레임에서 탐지되지 않은 이전 객체는 lost_count를 증가시킵니다. lost_count가 10 미만이면 기록을 보관하고, 그 이후에도 최초 시각부터 3초가 지나지 않았다면 유지할 수 있습니다. 다시 매칭될 때 기존 lost_count를 그대로 가져오는 구조이므로 연속 미탐지 횟수를 올바르게 초기화하는 로직은 보완이 필요합니다.

## 3. 통계가 실제 화면과 달라지는 이유

사람이 잠시 화면에서 사라지거나 가려져도 기존 기록이 남기 때문에 화면에 표시되는 상자 수와 통계의 객체 기록 수가 다를 수 있습니다. 원본의 person_count 계산은 현재 class_ids의 존재 여부에도 영향을 받습니다. 12/30 보존 영상 재실행에서 677개 프레임의 기록 수와 표시 상자 수가 달랐습니다.

![실제 500번째 프레임 검증 화면](docs/demo/runtime-20261230/frame-0500.jpg)

![같은 프레임의 실제 통계창](docs/demo/runtime-20261230/statistics-0500.png)

## 4. 시간 계산의 실제 구현과 보완 방향

객체의 경과 시간은 `(cv2.getTickCount() - stored_start_time) / cv2.getTickFrequency()`로 계산합니다. 처리 경과 시간을 기준으로 하므로 저장 영상의 실제 재생 시각과 일치한다고 볼 수 없습니다. 최근 5분 평균 계산에서는 time.time()과 새 ID 발급 시 tick으로 갱신하는 start_time을 함께 사용합니다. 프레임별 timestamp를 저장하지 않으며, 가장 긴 기록도 최근 5분 범위로 제한하지 않습니다.

개선한다면 영상 timestamp를 별도로 사용하고 정답 ID가 표시된 영상에서 ID 전환 및 추적 정확도, 체류 시간 오차를 측정할 계획입니다. 아직 해당 수치를 검증하지 않았습니다.

## 5. 검증 범위

![실행 검증 결과](docs/portfolio/diagrams/verification.png)

2026.12.30에 Python 3.12/OpenCV 4.10.0.84 CPU 환경에서 23.86초 분량의 저장 영상 1,193프레임을 모두 처리했습니다(약 398초). 원본 알고리즘을 유지하고 입력 경로와 GUI 캡처 방식만 조정해 사람의 경계 상자, 객체 기록 및 통계 출력을 확인했습니다. 웹캠 동작, 실시간 성능 및 정량 정확도는 아직 검증하지 않았습니다.
