# 팀 NLP 11조 Week13 Day4

## 목차


## 일자
- 2021.10.28 목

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

### 고려사항들
#### Reader
- answer를 뽑았을 때, exact match 특성상 조사가 있으면 틀린 것으로 판정될 확률이 높다고 생각됨.
    - konlpy의 mecab을 사용하여 의미 없는 조사 없애는 것 고려![](https://i.imgur.com/s01BG2C.png)
- No answer 추가? 답 없음 제외, 소프트 보팅을 하는 방향으로 고려.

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


#### 작업 우선순위 (목요일)
1. Inference (Spare , Dense)
    - top-k inference 는 start index와 end index의 logit값의 합으로 scoring
    - retrieval에서 topk passage dataset이 정상적으로 넘어온다면 정상적인 inference 가능할 것으로 기대
2. Sparse Top-N -> 데이터 로더 구성 (라벨, N개의 유사 문서, 랜덤) (아멘)
   - 에폭마다 랜덤이 달라지도록 수정할 것.
   - 코드 정리 필요
3. 전처리 (석암)
    - 성능 개선 없음, 특수 문자가 문제 되는 문서는 소수인 듯
    - 선행 실험자(전기수 등)들의 결과는 이 전처리가 성능에 부정적이었다고 함.
4. BM25 (동건)
    - train, val data 불러와서 작동하는지 테스트 완료
    - inference 부분 작성 예정
5. 토론게시판 dense retrieval 48%(val set) 벤치마크 (마루찬)
    - negative sample의 난이도가 낮아서 훈련 epoch 늘리는 것이 효과가 없음으로 보임.
    - 아멘님의 2번과 함께, positive sample보다 높은 score를 가진 context 로 negative sample 구축해서 훈련 난이도를 높이겠음.
6. hybrid (방법론이 많음)
   - 제시한 위의 것들이 선행된 후에 생각해보는게 좋을 것이다.
7. Parameter searching (마루찬)

#### 코드 작업
- dense retrieval에서 wiki 사용하게 수정
- get_item index 4 -> num_neg


#### Elastic Search
- [자료](https://www.elastic.co/kr/blog/text-similarity-search-with-vectors-in-elasticsearch)


### 멘토링
- Weight decay와 L2-정규화는 각자 컴퓨터공학/통계학에서 쓰던 용어이지만 알고 보니 동일한 케이스이다.
- 파이썬에는 GIL이 존재.
- 대체로 파이썬의 큰 작업시 멀티프로세싱, 라이트한건 멀티스레딩.
- ex) 인간의 뇌-시간별 변화. -> 사람당 멀티프로세싱, 시간당 멀티스레딩으로 나누는 방식으로 효과가 좋았다.
- 병렬화는 기여하기 쉬운 영역? 순차적으로 하는 것이 코드 작성에는 편하지만 병렬화가 실질적인 면에서 좋다. 특히 상품화에서 중요. 그 누구도 응답시간이 두자리수가 넘어가는 어플을 사용하지 않는다.
- CV 하나쯤은 갖고 있어야 한다. 한두장으로 연력?을 직관적으로 보여줄 수 있도록 작성해야 한다.
    - 사진을 넣으면 유럽쪽은 불법? 그래서 넣지 않는 추세. 학적, 경력, 관심분야, 실적? 관심분야 1번은 자신감 있는 키워드를 적는게 좋다. 경험보다는 경력? 활동, 수상내역, 기술/스킬, 대분야를 적는다면 별 질문이 다 날아올 수 있음.
