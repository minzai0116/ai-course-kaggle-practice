# AI Course Kaggle Practice

## 1. 소개

이 저장소는 학교 `인공지능` 수업에서 진행한 Kaggle 기반 실습 과제 중, 포트폴리오 관점에서 설명 가능하고 문제 유형이 서로 다른 작업만 선별해 정리한 저장소입니다.

원래 과제 폴더에는 대회 데이터, 제출 파일, 실험 산출물, 자동 생성 로그가 함께 섞여 있었기 때문에, 공개용 저장소에서는 노트북과 프로젝트 설명 중심으로 다시 구성했습니다.

## 2. 선별 기준

- 문제 정의와 접근 방식이 비교적 분명한 과제
- 서로 다른 유형의 머신러닝 문제를 보여줄 수 있는 과제
- 현재 남아 있는 산출물만으로도 설명 가능한 과제

## 3. 포함한 프로젝트

| 프로젝트 | 문제 유형 | 핵심 접근 | 링크 |
|------|------|------|------|
| House Prices | 회귀 | 로그 변환, 결측치 처리, 트리 기반 앙상블 | [Competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) |
| Digit Recognizer | 이미지 분류 | TensorFlow/Keras 기반 CNN | [Competition](https://www.kaggle.com/competitions/digit-recognizer) |
| Store Sales | 시계열 예측 | 시계열 특성 생성, 외부 데이터 결합, 트리 기반 회귀 | [Competition](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) |

## 4. 저장소 구조

```text
ai-course-kaggle-practice
├─ house-prices-regression/
├─ digit-recognizer-cnn/
└─ store-sales-forecasting/
```

각 폴더에는 과제 당시 작성한 노트북과 간단한 프로젝트 설명이 포함되어 있습니다.

## 5. 제외한 항목

- Kaggle 원본 데이터셋
- 제출용 CSV 파일
- `catboost_info` 같은 학습 로그 디렉터리
- 체크포인트, 폰트 파일, 로컬 환경 전용 산출물

이 저장소는 대회 제출 재현보다, 수업 과정에서 어떤 유형의 문제를 다뤘고 어떤 방식으로 접근했는지 보여주는 데 초점을 맞춥니다.
