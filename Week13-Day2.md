# 팀 NLP 11조 Week13 Day2

## 목차


## 일자
- 2021.10.26 화

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/JBeGEfb.png)



## 피어세션
### 논의
- 멀티프로세싱?
    - 공유점이 없다, 밥 짓기와 전화하기만큼이나 병행 가능하다면 좋은 방법.
- 멀티스레딩?
    - 동일 코어 사용. 같은 데이터를 사용한다면 이 방법이 좋다.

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

#### Reader
- answer를 뽑았을 때, exact match 특성상 조사가 있으면 틀린 것으로 판정될 확률이 높다고 생각됨.
    - konlpy의 mecab을 사용하여 의미 없는 조사 없애는 것 고려![](https://i.imgur.com/s01BG2C.png)


#### Retrieval

- 학습이 잘 되지 않는다. 이상한걸 학습한다.
    - negative와 positive를 랜덤하게 섞어서 학습시켜보자

- 모델이 학습하는 것은 Negative에 대해서 vector 거리를 두는건 맞지만 유사한 것 끼리 비교하는 성능이 비교적 너무 떨어짐

#### data 분석 (+ 각 페이즈별 input - output)
- 시간이 남거나, 다음 도전이 어렵다면 짬을 내서 시도해 보자. 빠를수록 좋다.
- max_length retrieval 성능과의 관계?
- 외국어 10개 이상 문장은 제외 (전처리 진행)
- URL 태그등이 제거되지 않은 부분이 존재한다 (다시 전처리 한번은 해줄필요가 있다.)
- docs title 은 과연 어떻게 활용 수 있을까??

- retrieval의 성능이 좋지 못하기 때문에 top k를 넘겨 주었을때 reader에서 어떻게 이를 활용해야 하는가?
    - top k를 모두 붙여서 하나의 문서로 만들어서 그 안에서 답을 찾는다.
        - 메모리 문제, 훈련 속도 문제 등의 이슈가 있음
    - top k를 하나씩 넘겨 답을 뽑고 그 중 하나를 고른다.
        - 정답 없음이라는 답을 도출하는 훈련도 필요.
        - 모든 문단에서 정답없음이면 어떻게 해야 하는가?
        - 여러 답이 나오면? 스코어, 가중치 등으로 선택하는 기준 생성이 필요.
    - 결국 다 해보는게 답이기는 하다. (뭐가 더 좋을지는 인간이 단언할 수 없다.)

### 상황

#### Test - set (Val)

TOP-5 30 (dense none in-batch)

TOP-5 28 (dense in-batch)

TOP-5 49.7 (sparse) (방금)


#### 작업 우선순위 (수요일)

1. dense_retrieval.py 코드정리 (오늘 같이) 진행후 PR
2. Inference (Spare , Dense)
    - top-k inference Reader에 입력을 어떻게 할까?
3. Sparse Top-N -> 데이터 로더 구성 (라벨, N개의 유사 문서, 랜덤) (아멘)
   - 실험에 대한 결과를 볼 수 있는게 아닌가
4. 전처리 (석암)
5. BM25 (동건)
    - 제공 라이브러리가 존재. 그냥 쓰는게 어떤가?
6. 엘라스틱 (원진, 영훈, 현승)
   - top-10 진짜 좋다
7. 토론게시판 dense retrieval 48%(val set) 벤치마크 (마루찬)
    - model 변경 (multi-lingual 써보면 어떨까?)
    - p_encoder 입력 전에 dimension차이 (실습 코드 간의 차이)를 확인해보겟음
8. hybrid (방법론이 많음)
   - 제시한 위의 것들이 선행된 후에 생각해보는게 좋을 것이다.



#### Elastic Search
- [자료](https://www.elastic.co/kr/blog/text-similarity-search-with-vectors-in-elasticsearch)



![](https://i.imgur.com/TDZBUr2.png)

![](https://i.imgur.com/BAsNRsI.png)

![](https://i.imgur.com/5obtj61.png)

![](https://i.imgur.com/rYgTHbS.png)

