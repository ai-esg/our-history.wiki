# 팀 NLP 11조 Week18 Day2

## 목차
- [피어세션](#피어세션)
- [최종 프로젝트](#최종-프로젝트)
	- [실험할 사항](#실험할-사항)
	- [전처리](#전처리)
		- [google](#google)
		- [blog](#blog)
	- [google api 크롤링](#google-api-크롤링)


## 일자
- 2021.11.30 화

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/MVwtMXN.png)

## 피어세션
- 모델 최적화
    - 각자도생
    - 왠지 몰라도 데이터 변형을 주는 것의 효과가 없어보임
    - squeeze net 만들려고 했는데, module 추가 제대로 되지 않음

## 최종 프로젝트
[최종 프로젝트](/s_kXXdg_SmqCq8UDxRSr4A)에서 작성


### 실험할 사항


- Non in-batch / query, context top 10 pair
- In-batch / query(1), context(1)


- context 형식
    1. 하나의 명소에 개별 context
        - 모델을 돌려서 상위 N개 중 가장 많은 명소가 답
        - train pair를 만들어야 하는거 아닌가요??
            - 개별 내용 완전 딴판
            - google
            - blog
            - 하게된다면 그냥 각 context별로 score을 내는 방식? 곱보다는 합? 합이라고 하기에는 중복이 문제인데. train
            
    2. 하나의 명소를 합친 context
        - 모델을 돌려서 top 1이 답
            - blog 전부 합쳐진 상태
        
### 전처리


#### google
기준 Dense
- 길이
- 부정적인 리뷰(Dense 기준)
- 번역 문장 (자동번역)
    - (Google 번역 제공) 아주 멋지다!  (원문) Очень классно!


#### blog
- 해쉬태그 제거(한글만)
- @ 태그 제거
- 공백 2개 한개로 변경
- URL
- dict 형식 제거
- context = re.sub(r"""\.(?=[^ ])""", ". ", context)
- 아래 나온 문자외 전부 제거


### google api 크롤링
- 다 같이 돌리는 중 (time.sleep() <- 이거 줄이면 더 빨리 됨)
    - 다 되면?