# Store Sales Forecasting

## 개요

Kaggle `Store Sales: Time Series Forecasting` 대회를 기반으로 진행한 시계열 예측 실습입니다. 점포 및 품목별 판매량을 날짜 정보와 외부 보조 데이터를 활용해 예측하는 문제를 다룹니다.

## 사용한 기법

- `date` 컬럼에서 `year`, `month`, `dayofweek` 등 날짜 파생 변수 생성
- `oil`, `holidays_events`, `transactions`, `stores` 데이터 결합
- `groupby` 기반 집계와 평균 판매량 파생 피처 생성
- 시계열 추세와 계절성 탐색
- `LGBMRegressor`, `RandomForestRegressor` 기반 회귀 실험

## 파일

- `notebooks/store_sales.ipynb`: 원본 실습 노트북

## 비고

공개 저장소에는 대회 데이터와 제출 파일을 포함하지 않았습니다.
