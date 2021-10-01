# 팀 NLP 11조 Week9 Day4

## 목차
- [피어세션](#피어세션)
	- [TODO](#todo)
	- [토론해야 할 것](#토론해야-할-것)
	- [앞으로 할 일](#앞으로-할-일)
	- [메트릭 정보](#메트릭-정보)
	- [Naming 컨밴션](#naming-컨밴션)
- [멘토링](#멘토링)
	- [질문](#질문)
	- [내용](#내용)
	- [면접](#면접)

## 일자
- 2021.09.30 목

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

- 실험
    1. roberta-base ✅
    2. roberta-large ✅
    3. roberta-small ✅
        - config 수정
        - return_token_type_ids=False 추가 필요 
    4. bert-base val 테스트 
        - submit val test score 차이

-  TODO
    1. 데이터 서플
    2. 시드 맞추기
    3. K-fold 관련 문제
    4. Early stopping 추가


### 토론해야 할 것

- KLUE paper랑 결과 일치하지 않는데 왜 인가?
    - max_sequence_length 어떻게 설정되어 있나?
    - 오버 피팅 문제??

- K-fold 랜덤은 구현 필요
    - pandas 데이터를 random으로 섞어주는 과정이 필요.

- 시드 맞추기
    - 데이터 셔플
    - trainer

- Github PR은 관련된 부분의 코드만 올리기

### 앞으로 할 일
- 실험 분배 하기
    - Seed number : 211
    - 모델 : bert-base, roberta-base, roberta-large (3개)
    - learning rate : 10−5, 5 × 10−5
    - warm up ratio : 0., 0.6
    - weight decay : 0.0, 0.01
    - batch size : 32 (시간 이득)
    - epcohs : 10 (check point 에 따라 저장)
    - 총 경우의 수 : 3 * 2 * 2 * 2 * 1 * 1 = 24가지. 인당 4개. 시간에 따라서 분배.   
- 문석암 - bert-base (10-5, 0, 0)(10-5, 0, 0.01)(10-5, 0.6, 0)(10-5, 0.6, 0.01)
- 박마루찬 - bert-base (5e-5, 0, 0)(5e-5, 0, 0.01)(5e-5, 0.6, 0)(5e-5, 0, 0.01)
- 박아멘 - roberta-base (10-5, 0, 0)(10-5, 0, 0.01)(10-5, 0.6, 0)(10-5, 0.6, 0.01)
- 우원진 - roberta-base (5e-5, 0, 0)(5e-5, 0, 0.01)(5e-5, 0.6, 0)(5e-5, 0.6, 0.01)
- 윤영훈 - roberta-large (10-5, 0, 0)(10-5, 0, 0.01)(10-5, 0.6, 0)
- 장동건 - roberta-large (10-5, 0.6, 0.01)(5e-5, 0, 0)
- 홍현승 - roberta-large (5e-5, 0, 0.01)(5e-5, 0.6, 0)

- 데이터 분석
    - 게시판에 여러 정보가 있어서 참고하시면 편합니다

- 여유 있으신 분들은 data augmentation 관련 파일 

- Early Stopping 추가?
    - [참고자료](https://wandb.ai/wandb_fc/korean/reports/HuggingFace-early-stopping---Vmlldzo1MDIyMzM)

### 메트릭 정보
AUPRC는 x축을 Recall, y축을 Precision으로 설정하여 그린 곡선 아래의 면적 값인 모델 평가 지표입니다.
두 값은 서로 반비례하는 관계를 가지고 있기 때문에 x축 오른쪽으로 갈 수록 하향하는 곡선을 가지게 됩니다.
Precision과 Recall 두 지표다 1에 가까우면 좋은 모델이기 때문에 AUPRC의 값도 1에 가까울 수록 좋은 모델입니다.
[참고 자료 링크](https://velog.io/@anjoy/ML-%EA%B8%B0%EC%B4%88-%EC%8C%93%EA%B8%B02)

### Naming 컨밴션
- snake_case // 함수, 변수 ex) snake_case 
- 상수는 대문자 + _ ex)MODEL_NAME
- camelCase // Class (Class 첫글자는 무조건 대문자) ex) CamelCase
- 파일명 ex) load_model
- 폴더명 ex) best_model

## 멘토링

### 질문
- for loop 안에서 trainer 여러번 돌리면 문제 없는지?
- data augmentation 어떤 방법이 있는지?
    - 랜덤한 단어를 그 단어와 Word2Vec을 통해 유사한 단어로 변경하는 것
    - 형태소를 보고 특정 형태소만 같은 품사의 유사한 단어로 변경하는 것
    - 한국어는 성능 향상이 보장되지도 않고 잘 안됨 - 동음이의어가 대표적인 이유.
    - ex) 그건(Gun 과 유사할 수 있음) 잘못됐어. -> 그 총은 잘못됐어.

### 내용
- Val set은 Submission 점수와 비교하여 가장 유사한 set이 좋음 (성능이 잘나온다고 좋은것이 아님)
    - 결국 private data 분포와 비슷해지는게 결과가 유사
- 모델링, 전처리, 후처리에 집중.
- Electra 는 왜 안썻는가?에 질문할 수 있어야한다.
- SVM을 안쓰고 왜 BERT를 썻는가? 와 같은 질문에도 대답할 수 있어야한다.
- WrapUP 리포트에 왜 BERT를 썻는지와 같은 고민에, 내 생각은요 라는 대답을 적어주면 좋다.
- 했던 실험들이나, 썻던 모델들, 라이브러리에 대해 대체할 수 있는것 대신 왜 사용했는지에 대해 고민해 보는것이 좋다.

### 면접
- 면접에서 중요한것
    - ML 기본 지식
    - DL 기본 지식
    - 내가 한 프로젝트에 대한 질문
- 예시
    - sigmoid와 hyperbolic tangent의 관계
    - sigmoid와 relu를 서로 비교했을 때 장단점
    - relu는 gradient vanishing이 일어나지 않는가?
    - relu를 왜 많이 쓰는가?
        - 가장 단순하고, conversion이 빠름 → DL로 풀 수 있는 문제인지 판단하기 쉬움
    - 알고 있는 Activation function을 relu, sigmoid, tanh 빼고 말해보세요
        - 질문 의도: 관심을 가지고 다른 걸 찾아본 경험이 있는지 → 자세히 공부했는지
    - batch normalization의 장단점, 쓰지 말아야할 상황
        - batch norm은 batch size가 작을 때 효과가 없다
        - 생성모델에서는 쓸 수 없다
        - RNN 계열 모델에서는 쓸 수 없다.


