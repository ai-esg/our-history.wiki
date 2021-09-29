# 팀 NLP 11조 Week9 Day3

## 목차
- [피어세션](#피어세션)
	- [TODO](#todo)
	- [토의 내용](#토의-내용)
		- [branch](#branch)
		- [train.py arg 문서화](#trainpy-arg-문서화)
	- [wandb 컨밴션](#wandb-컨밴션)
		- [항목](#항목)
		- [예시](#예시)
	- [git 컨밴션](#git-컨밴션)
		- [Commit](#commit)
		- [Issue](#issue)
		- [PR](#pr)



## 일자
- 2021.09.29 수

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 피어세션

### TODO

- wandb 테스트
    - 문석암_T2075 ✅
    - 박마루찬_T2078 ✅
    - 박아멘_T2090 ✅
    - 우원진_T2137 ✅
    - 윤영훈_T2142 ✅
    - 장동건_T2185 ✅
    - 홍현승_T2250 

- train.py
    1. 저희 모델 class 연결 (pre/custom 분류) ✅
    2. K-Fold로 진행할지, K-Fold를 이용하지 않고 진행할지 여부 입력하는 argparse 필요.
        - 혹은 2개의 정수에 대해 k -> train set : dev set = k-1 : 1이 되도록. default 5.
        - iteration_number -> 1일 경우 k-fold가 아닌 셈. k보다 작거나 같은 정수. default 1.
    3. validation set 분할 비율 입력할 argparse
    4. --fullname blabla 너무 깁니다. -f XX처럼 짧은이름 추가가 시급합니다.✅

- 실험
    1. roberta-base
    2. roberta-large
    3. roberta-small
        - config 수정
        - return_token_type_ids=False 추가 필요 
    4. bert-base val 테스트 
        - submit val test score 차이



### 토의 내용
#### branch
- 너무 많아서 이걸 합치고 지울지 말지
- 추후 결정

#### train.py arg 문서화
- help 존재로 인한 불필요
- 이후 필요시 또는 문서화가 더 필요할 경우 추가



### wandb 컨밴션

#### 항목
- 날짜
- model
- k-fold
- 8:2(val)
- tokenizer
- isPre


#### 예시
```
09/29_klue/bert-base_k-fold_8:2_XXX_isPre
```

### git 컨밴션
#### Commit
- prefix 
    - add
    - feat
    - fix
    - refactor
    - chore
    - docs
```
[type(prefix)] : title
[feat] : title

- 내용

```

#### Issue
- 제목
    - 기능이름
```
## 이슈 내용
- 해당 내용

## 작업 내용
- 

## 주의 사항
-
```

#### PR
- 제목
    - 내용

```
## 작업 내용
-

## 주요 로직
-

## 스크린샷 (필요시)
-

## 관련 이슈 ex) Close #1 (이대로 해야 명령어 인식됩니다.)
Close
```
