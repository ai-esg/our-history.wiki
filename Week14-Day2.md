# 팀 NLP 11조 Week14 Day2

## 목차
  * [주간 일정](#주간-일정)
  * [Retrieval 성능](#retrieval-성능)
  * [진행 상황](#진행-상황)
  * [할 일](#할-일)
  * [Ensemble 관련](#ensemble-관련)

## 일자
- 2021.11.2 화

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
        - 투표 수가 같을 경우를 처리해주는 알고리즘만 작성하면 될 것 같음.

- 준비해야 하는 것:
    - Reader model ( batch size 4, epoch 5)
        - klue/roberta-large (완료)
        - klue/roberta-base
        - KoELECTRA
        - xlm-roberta-large (제외해야 할 수도)

    - Retrieval model (top 5 60은 넘어야 할 것)
        - Elastic (완료)
        - Dense + elastic(top 100)
        - Sparse + BM25 (완료)


- sweep 파일
https://github.com/Hong-Hyun-Seung/upstage-basic-deeplearning/blob/main/Organizing_Hyperparameter_Sweeps_in_PyTorch_with_W%26B%EC%9D%98_%EC%82%AC%EB%B3%B8.ipynb