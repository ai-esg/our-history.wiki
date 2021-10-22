https://magnetikonline.github.io/markdown-toc-generate/
# 팀 NLP 11조 Week12 Day4

## 목차
- [팀 NLP 11조 Week12 Day4](#팀-nlp-11조-week12-day4)
	- [목차](#목차)
	- [일자](#일자)
	- [팀원](#팀원)
	- [주간 일정](#주간-일정)
	- [피어세션](#피어세션)
		- [추가 결정사항](#추가-결정사항)
		- [팀 분배](#팀-분배)
			- [Retrieval](#retrieval)
			- [data 분석 (+ 각 페이즈별 input - output)](#data-분석--각-페이즈별-input---output)
		- [Retriever](#retriever)
	- [- Sparse embedding top-k 도 재검토 해보면 좋지 않을까?](#--sparse-embedding-top-k-도-재검토-해보면-좋지-않을까)
		- [Reader](#reader)
		- [Elastic Search](#elastic-search)
		- [General](#general)
	- [멘토링](#멘토링)


## 일자
- 2021.10.21 목

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/pdiUv6R.png)


## 피어세션
### 추가 결정사항
- 코드 이해를 위해 PR시 6명 approve를 기대해보자.
- 피어세션에서 코드리뷰를 해 보자 (최대한 빠르게)

### 팀 분배
- Reader
    - 우원진
    - 윤영훈
    - 홍현승
    
- Retrieval 
    - 문석암
    - 장동건
    - 박아멘
    - 박마루찬

#### Retrieval
- 성능이 너무 나쁘다. 빠르게 dense embedding을 구현하자.
- Dense embedding 공부하고 발표, 구현 (박마루찬)
- 목표
    1. retrieval 평가 척도
        - f1,re,pre,acc
    2. Refactoring (각자 적용하고 PR)
    2. elasticsearch 도입 후 기존과 비교
    3. 혼합해서 사용(elasticsearch, sparse, dense..)

- 학습이 잘 되지 않는다. 이상한걸 학습한다.
    - negative와 positive를 랜덤하게 섞어서 학습시켜보자

- 인코더를 학습시키느냐 마느냐에 따라서 실험을 할 필요가 있을지도?
- 전체 성능을 위해서 reader이 약간 희생해야 한다. 여러 문서를 넘겨줄 것이다.
- 앙상블을 할 만한 구간이기도 하다. 혹은 엘라스틱 서치 -> 이후 dense방식으로 줄이는 것도 가능.

#### data 분석 (+ 각 페이즈별 input - output)
- 시간이 남거나, 다음 도전이 어렵다면 짬을 내서 시도해 보자. 빠를수록 좋다.
- max_length retrieval 성능과의 관계?
- 외국어 10개 이상 문장은 제외 (전처리 진행)
- URL 태그등이 제거되지 않은 부분이 존재한다 (다시 전처리 한번은 해줄필요가 있다.)
- docs title 은 과연 어떻게 활용 수 있을까??


### Retriever

- retriever NLLLoss의 target index를 zeros로 주느냐 arange로 주느냐?
    - 왜 zeros로 했을 때 loss가 0이 되지?
        - 수렴이 iter 2번만에 된다
    - 어떤 쿼리를 넣던 간에 같은 context가 가장 유사한 context라고 뜬다.
        
        ![](https://i.imgur.com/Mi5b5rq.png)

    - 학습을 시키지 않은 모델도 똑같은 결과 → 코드 상의 문제?
    - NLLLoss의 target를 [1, 1]로 학습하면 단서를 얻을 수 있지 않을까? - 아멘님
        - 결과: 첫번째 인덱스를 0으로 보냄 [0, 0]의 경우와 똑같다?
        - batch 순서를 2번만에 알아냈다?
    - 여기서는 batch 중 정답을 찾는 과정이므로(하나만 정답 나머지 오답) → classification 문제 - 원진님
        - [0, 0]이면 결국 모두 오답으로 생각해서 loss가 0
    - negative sample의 개수를 늘려볼까? -원진님
    - 왜 실습코드와 똑같은 실행인데 왜 다른 결과가 나올까?
    - klue를 쓰든 bert-base-multilingual 쓰든 똑같은 현상

- Shuffle 후에 훈련
    - 5epoch
![](https://i.imgur.com/m3ZO0aH.png)
    - 20epoch
![](https://i.imgur.com/yLFZ982.png)

- Sparse embedding top-k 도 재검토 해보면 좋지 않을까?
- 
### Reader

- Roberta와 Bert의 차이 알아보기
- token 임베딩 + 문장 전체의 cls 토큰
- query의 임베딩을 토큰에다 concat → fully connected layer
- 단일 모델 성능은 klue/roberta-large
- klue + XLNet 앙상블 시도해보기
    - 한국어로 기학습된 모델들 중 성능이 준수한 모델들을 앙상블 고려해보면 좋을 것 같음.
    - 사용하면 안 되는 모델에 대한 주의가 필요
- Roberta가 왜 Bert보다 잘되는지 알기

### Elastic Search
- [자료](https://www.elastic.co/kr/blog/text-similarity-search-with-vectors-in-elasticsearch)
- Reader팀이 시간남으면 시도해보자

### General
- NLLLoss와 CrossEntropy와 뭐가 다른거지?

## 멘토링
- sigmoid -> dropout, dropout -> sigmoid 는 순서가 중요한가?
    - 중요하다. dropout을하면 0이 되는건데, sigmoid의 0은 1/2 이기 때문에 다르다.
    - 그래서 sigmoid는 순서를 생각해야한다. Relu와, tanh처럼 0은 0일때 순서과 상관없는것이다.

- 데이터 augmentation은 항상 좋은걸까?
    - 모델이 작아서 데이터를 감당할 수없을때 안쓰는게 좋다.

- 머신러닝 vs 딥러닝
    - 머신러닝은 통계학적인 지식을 위주로 진행
    - 딥러닝은 정말 파라미터를 학습 -> 러닝다운 러닝을 하는것

- 우리가 아는 loss, early stopping 그래프는 머신러닝에서 온것
    - 딥러닝은 그렇지 않은데 이걸 억지로 맞추고 있다.
    - double descent -> loss가 증가하다가 다시 떨어지는 형태 -> 모델이 너무 커서 나온다
    - ![](https://i.imgur.com/wr6SSgb.png)
    - 앞부분까지가 underfitting -> 뒤에 부분이 제대로 된 학습(파라미터로 이걸 해결하야겠다.)
    - 해결방법 -> Early stopping 또는, 더 큰 모델을 더 많이 학습해서 뒷부분까지 나오도록 한다.(epoch를 늘려준다.)
    - double descent의 원인중 하나가 모델에 비해 데이터가 너무 많을때 -> 모델을 크게한다.
    - metric는 우리가 가진 데이터에 대한 평가, loss는 모델에 대한 평가
- batch가 작을때, 클때 장단점
    - 배치 작을때 장점 -> gradient값이 noise가 생길수 있어서, local minimum을 빠져나갈수도 있을것이다 -> 좀더 정답이라고 믿는 local minimum가 될 것이다.
    - 배치가 클때 장점 -> 노이즈의 영향을 덜 받는다.(generalization이 잘 된다.)
    - 하지만 이것도 전부 머신러닝 이야기.
    - 딥러닝은 배치를 작게 했을때 잘된다.
    - 최근 논문에 따르면 ![](https://i.imgur.com/6FWuJPO.png)여기서 1, 2, 3, 4, 5 어디든 상관없다. -> 파라미터가 비슷할것이다.
    - 딥러닝을 분석할때 convex라는 가정을 넣어서 하는것이지 딥러닝은 절대 convex가 아니다.
    - 
