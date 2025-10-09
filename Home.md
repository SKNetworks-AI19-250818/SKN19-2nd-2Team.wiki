Welcome to the SKN19-2nd-2Team wiki!

## 목차
[[1. 프로젝트 개요 (Overview)]]

[[2. 데이터 및 문제정의 (Data & Problem Definition)]]

[[3. 모델링 과정 (Modeling)]]

[[4. 결과 및 인사이트 (Results & Insights)]]

[[5. 산출물 정리 (Deliverables)]]

[[6. 협업 및 관리 (Collaboration)]]

### `개발계` 폴더 구조
```
notebooks/
 ├─ 팀원1/
 ├─ 팀원2/
 ├─ 팀원3/
 ├─ 팀원4/
 ├─ 팀원5/
 └─ team/
```

### `운영계` 폴더 구조 
```
smoke-churn-model/
 ├─ components/
 │   ├─ train.py      # 최종 모델 학습
 │   ├─ evaluate.py   # 최종 모델 평가
 │   ├─ predict.py    # 최종 모델 예측
 │   └─ cv.py         # 5개 모델 학습 및 평가 검증
 ├─ modules/
 │   ├─ config.py     # 경로 및 환경설정
 │   └─ preprocess.py # 데이터 로드 및 전처리 
 └─ resource/
     └─ columns.json  # 활용 피처 관리
```