# Digit Recognizer CNN

## 개요

Kaggle `Digit Recognizer` 대회를 기반으로 진행한 이미지 분류 실습입니다. 손글씨 숫자 이미지를 입력받아 `0`부터 `9`까지의 클래스를 분류하는 문제를 다룹니다.

## 사용한 기법

- 픽셀 값을 `0~1` 범위로 정규화
- 라벨 원-핫 인코딩(`to_categorical`)
- TensorFlow/Keras 기반 CNN 모델 구성
- `Conv2D`, `MaxPooling2D`, `Dropout`, `BatchNormalization` 활용
- `EarlyStopping`, `ModelCheckpoint`를 이용한 학습 관리
- `Adam` 옵티마이저 기반 학습

## 파일

- `notebooks/digit_recognizer.ipynb`: 원본 실습 노트북

## 비고

공개 저장소에는 대회 데이터, 제출 파일, 가중치 파일을 포함하지 않았습니다.
