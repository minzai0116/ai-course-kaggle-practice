# 학교 Kaggle 실습 모음

학교 `인공지능` 수업에서 진행한 Kaggle 실습 과제 중, 문제 유형이 겹치지 않고 설명 가능한 작업만 골라 정리한 레포입니다.

원래 과제 폴더에는 데이터, 제출 파일, 로그, 체크포인트가 함께 섞여 있었기 때문에 공개용 버전에서는 노트북과 핵심 설명만 남겼습니다.

## 포함한 프로젝트

| 프로젝트 | 문제 유형 | 활용 기법 | 링크 |
| --- | --- | --- | --- |
| House Prices | 회귀 | `log1p`, 결측치 처리, 원-핫 인코딩, 트리 기반 앙상블 | [Competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) |
| Digit Recognizer | 이미지 분류 | `TensorFlow/Keras`, CNN, `BatchNormalization`, `Dropout`, `EarlyStopping` | [Competition](https://www.kaggle.com/competitions/digit-recognizer) |
| Store Sales | 시계열 예측 | 날짜 파생 변수, 외부 데이터 결합, 집계 피처, `LightGBM` 기반 회귀 | [Competition](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) |

## 디렉터리 구성

```text
kaggle-practice
├─ house-prices-regression/
├─ digit-recognizer-cnn/
└─ store-sales-forecasting/
```

각 폴더에는 과제 당시 작성한 노트북과 간단한 설명 문서를 포함했습니다.

## 정리 원칙

- Kaggle 원본 데이터셋과 제출용 CSV는 포함하지 않았습니다.
- `catboost_info`, 체크포인트, 폰트 파일 같은 로컬 산출물은 제외했습니다.
- 이 레포는 제출 재현보다 학습 과정과 문제 접근 방식을 보여주는 데 초점을 맞춥니다.
