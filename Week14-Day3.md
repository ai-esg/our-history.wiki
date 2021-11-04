# 팀 NLP 11조 Week14 Day3

## 목차
  * [주간 일정](#주간-일정)
  * [Retrieval 성능](#retrieval-성능)
  * [할 일](#할-일)
  * [Ensemble 관련](#Ensemble-관련)
  * [bm25 이걸 기반으로 Dense](#bm25-이걸-기반으로-dense)
      * [가설 1](#가설-1)
      * [가설 2](#가설-2)
      * [epoch 1 가장 좋은 이유](#epoch-1-가장-좋은-이유)

## 일자
- 2021.11.3 수

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/yUdPZt1.png)


## Retrieval 성능
- Sparse : top5 ~ 58
- Elastic : top5(84.8), top10(89)
- Dense : top5 ~ 37

## 할 일
- K-fold
    - 적용하는 것에 큰 의미가 있을지 의문

- post processing 조사 제거
    - 오히려 성능 하락.

- Dense
    - Dense topk로 훈련 중

## Ensemble 관련
- Reader 앙상블
    - Hard voting
        - 투표 수가 같을 때, 해당 답을 뱉은 모델의 EM 성능을 지표로 이용.
    - KoELECTRA + Roberta-large + Roberta-base 효과 없음
        - 같은 모델로 여러 리트리버를 사용하여 앙상블을 할 경우, 같은 모델은 동일한 문제를 잘 맞추는 경향이 존재하기 때문에 앙상블의 효과가 없는 것으로 보인다.
    - Reader에 사용되는 모델의 다양성이 중요.



- 준비해야 하는 것:
    - Reader model ( batch size 4, epoch 5)
        - klue/roberta-large (완료)
        - klue/roberta-base (완료)
        - KoELECTRA (완료)
        - xlm-roberta-large (포함해야할 것으로 보임.)
        - 원진님 roberta-large backbone custom 모델
        - Bert-base
        - kobert

    - Retrieval model (top 5 60은 넘어야 할 것)
        - Elastic (완료)
        - Dense + elastic(top 100)
        - Sparse + BM25 (완료)


- sweep 파일
https://github.com/Hong-Hyun-Seung/upstage-basic-deeplearning/blob/main/Organizing_Hyperparameter_Sweeps_in_PyTorch_with_W%26B%EC%9D%98_%EC%82%AC%EB%B3%B8.ipynb

## bm25 이걸 기반으로 Dense

- bm25 top-k (from sparse)
    - 그냥 연관이 다 별로 없어짐 이란

- 큰 의미가 없다고 생각함 (유사한 doc)
    - epoch 20 - Dense 자체로 (from wiki randomly - epoch1이 가장 좋음)
        - 연관이 없는 doc 거리가 멀어진 상태지만 유사한 doc 를 분류하지 못함

- bm25 train_data 기준 최고 성능
 b1   k      top1        5       10        20        50        100       200
1.2  0.75   0.5509    0.8217   0.8661    0.8952    0.9264    0.9459    0.9570    (기존 성능)
0.6  0.9    0.5782    0.8441   0.8790    0.9073    0.9378    0.9509    0.9603    (갱신됨)

### 가설 1
- 충분히 거리가 멀어지고 유사한 문서의 거리가 너무 가깝거나 뭉쳐있다.
-> 유사문서를 통해 학습을 시켜서 유사한 문서끼리의 거리도 따로 벌린다.

### 가설 2
- 가까운 문서를 멀도록 학습시키면 다른 먼 문서가 가까워진다?
-> 프리즈 여부, 모델 변경 등을 고려해야 한다?
-> 또는 learning rate가 너무 크다?

### epoch 1 가장 좋은 이유
이론적으로 생각되는 문제
1. 벡터의 배치를 변경하는 것 -> Inbatch 거리를 멀리 두기 뿐
2. 문서끼리 얼마나 가까운지를 보는 것 -> 

이상한 점
- epoch1 미만에서의 성능은 어떤가?
- in batch sampling 중복 되는 것이 훈련에 악영향을 주는가?