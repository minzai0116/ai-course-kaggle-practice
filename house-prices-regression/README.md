# House Prices Regression

## 개요

Kaggle `House Prices: Advanced Regression Techniques` 대회를 기반으로 진행한 회귀 실습입니다. 주택의 다양한 속성 정보를 활용해 `SalePrice`를 예측하는 문제를 다룹니다.

## 사용한 기법

- 타깃 변수 `SalePrice`에 `log1p` 변환 적용
- 수치형 피처와 범주형 피처 분리 후 탐색
- 결측치 비율이 큰 피처 정리 및 결측값 처리
- 범주형 데이터 원-핫 인코딩(`get_dummies`)
- `RandomForestRegressor`, `XGBRegressor`, `LGBMRegressor`, `CatBoostRegressor` 비교

## 파일

- `notebooks/house_prices.ipynb`: 원본 실습 노트북

## 비고

공개 저장소에는 대회 데이터와 제출 파일을 포함하지 않았습니다.
