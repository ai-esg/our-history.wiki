# 팀 NLP 11조 Week14 Day5

## 목차

- [팀 회고](#팀-회고)
	- [팀 평가](#팀-평가)
	- [잘했던 것, 좋았던 것, 계속할 것](#잘했던-것-좋았던-것-계속할-것)
	- [잘못했던 것, 아쉬운 것, 부족한 것 -> 개선방향](#잘못했던-것-아쉬운-것-부족한-것---개선방향)
	- [도전할 것, 시도할 것](#도전할-것-시도할-것)
	- [개인 감상](#개인-감상)
- [랩업 리포트](#랩업-리포트)
	- [대회 개요](#대회-개요)
	- [팀 구성 및 역할](#팀-구성-및-역할)
	- [수행한 미니 프로젝트 및 결과 분석](#수행한-미니-프로젝트-및-결과-분석)
		- [Reader](#reader)
		- [Retriever](#retriever)
			- [Sparse](#sparse)
			- [Dense](#dense)
				- [구현](#구현)
				- [Top-5 retrieval 성능](#top-5-retrieval-성능)
				- [해결사항](#해결사항)
			- [Elastic](#elastic)
	- [최종 프로젝트 결과](#최종-프로젝트-결과)
		- [성능 향상에 관여한 적용](#성능-향상에-관여한-적용)
		- [최종 모델 ( 이하 모델 앙상블 )](#최종-모델--이하-모델-앙상블-)
		- [최종 점수](#최종-점수)
	- [자체 평가 의견](#자체-평가-의견)
		- [잘했던 것, 좋았던 것, 계속할 것](#잘했던-것-좋았던-것-계속할-것-1)
		- [잘못했던 것, 아쉬운 것, 부족한 것 -> 개선방향](#잘못했던-것-아쉬운-것-부족한-것---개선방향-1)
- [코드 정리](#코드-정리)
- [Open Domain Question Answering](#open-domain-question-answering)
	- [Content](#content)
	- [Background - MRC Tasks](#background---mrc-tasks)
	- [Project Outline](#project-outline)
	- [Team](#team)
		- [Members of Team AI-ESG](#members-of-team-ai-esg)
	- [Structure](#structure)
	- [Getting Started](#getting-started)
		- [Hardware](#hardware)
		- [Dependencies](#dependencies)
		- [Install Requirements](#install-requirements)
		- [Reader](#reader-1)
			- [Train](#train)
		- [Retriever](#retriever-1)
			- [Sparse Embedding (BM25)](#sparse-embedding-bm25)
			- [Elastic Search](#elastic-search)
			- [Dense Embedding](#dense-embedding)
				- [Train](#train-1)
				- [Inference](#inference)
		- [Inference](#inference-1)

## 일자
- 2021.11.08 월

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/6iyn7WH.png)


## 팀 회고

### 팀 평가

- 문석암
    - 뭔가 열심히 노력했는데 생각한 만큼 결과가 안나와서 많이 아쉬웠습니다.
- 박마루찬
    - 다른 팀원이 하는 작업의 개선사항을 같이 고민해보면 더 좋은 결과를 낼 수 있을 것 같습니다.
- 박아멘
    - 혼자서 하지 못하는 일을 서로의 힘을 합쳐서 해내었다. 충분히 팀이라 할 만 했다.
- 우원진
    - 다들 열심히 노력했지만 성과는 잘 안나와서 아쉽다. 하지만 노력한 만큼 함께 성장한것 같아서 좋았습니다.
- 윤영훈
    - 노력했던 것에 비해 프로젝트가 잘 진행되지 않아서 아쉬웠지만, 좋은 경험이 된 것 같다.
- 장동건
    - 어려운 문제에 대해서 서로 해결하려고 노력했던 것이 이번 대회 기간 중 가장 좋았던 점이었다. 구현에 어려움이 너무 많아서 여러가지 실험을 하지 못한 것은 아쉬웠다.
- 홍현승
    - 항상 어려운 문제들도 협업해서 해결해 나가는 모습이 인상적이였습니다. 역할분담도 확실히 된것 같아서 좋았습니다. 구현이 어려웠고, 어떻게 건드릴지 감을 못 잡았던점이 아쉬웠습니다


### 잘했던 것, 좋았던 것, 계속할 것
- 각자 일을 나눠서 책임감있게 진행했다.
- 잘 된 점과 잘 되지 못한 점을 분석해서 팀원과 잘 나누었다.
- HuggingFace의 Pretrained 모델에 Custom을 진행했다.
- 성공하지는 못했지만 다양한 가설을 세우고 실험을 진행했다.
- 문제점을 넘기지 않고 원인에 대해 신빙성있는 추정을 했다.
- 리더보드에 신경을 많이 쓰기 보다는 성능의 절대적인 목표치를 세우고 진행한 것.



### 잘못했던 것, 아쉬운 것, 부족한 것 -> 개선방향
- 작업속도가 너무 느렸다. -> 소통적 문제에서 대답이 실시간으로 이루어지지 않아서 느려진 점이 있다. 미리 표준 규격을 명확하게 해야 할 것이다.
- Retriever와 Reader로 나눠서 진행했지만 중간에 연결하는 pipeline이 잘 되지 않은 것 같다.
- 생각보다 프로젝트 전반을 넓게 보지 못한 부분도 크다고 생각한다. 
    - dense는 사실 retrieval에 한 부분일 뿐이였는데..
- 깃허브의 사용도 아쉬웠다. 브렌치 하나를 Merge했다가 Revert했는데 이 과정에서 무엇인가 문제가 있는 것인지 제대로 깃 관리가 되지 않았다.
- 기본적인 것만 적용해보려고 했던 것이 너무 제한적인 상황을 만든 것 같다. 다양한 실험을 시도라도 해보면 좋을 것 같다.
- 파이프라인 구현이 제대로 되었는지 정의를 하고, 확인하는 과정이 있어야 한다. 전체 과정을 세부적으로 나눠야 한다.



### 도전할 것, 시도할 것
- 좀 더 다양한 가설을 세우고, 많은 실험을 해보자
- 가설을 세울때 뇌피셜도 좋지만, 논문을 기반으로 가설을 세우는 습관을 키우자.
- 프로젝트 주제에 맞는 다양한 논문을 찾아보고, 적용하려고 노력하자.
- 새로운 실험에 대한 시도를 적극적으로 해보자
- 파이프라인 별 테스트!
- 실험 결과 공유가 잘 안 되었던 것 같다. 각 실험별 성능 공유를 더 잘 해보자

### 개인 감상

- 문석암
    - 생각보다 넓게 보지 못하고 진행했던 것 같다. 좀 더 넓게보고 효율적으로 작업을 배치하고 진행하는게 맞았다고 생각하며 좀 더 세심하지 못했다.
- 박마루찬
    - 베이스라인 코드를 직접 작성하지 않아서, 디버깅에 많은 시간을 소모했다. 중간 과정의 결과물을 제대로 나오는 것을 확인하면서 코드를 완성해야겠다.
- 박아멘
    - 너무 작업속도가 느렸다. 의욕 상실 때문인지 후반엔 무엇인가를 하는 것이 더 느려졌다. 아쉽다.
- 우원진
    - 모듈화를 끝낸 다음 프로젝트에 온전히 집중하지 못했다. 다양한 가설을 세웠지만 이를 다 실험해보지는 못했고, 성능에 영향을 주지는 못한것 같아서 아쉽다.
- 윤영훈
    - 기본 모듈화를 끝낸 직후에 더 이상 진척이 없는 기한이 너무 길었던 것 같다. 논문을 찾아본다고 찾아봤지만, 실험을 해본 것은 없었다. 다음엔 적용해볼 것들을 먼저 찾고 험을 다양하게 진행해봐야할 것 같다.
- 장동건
    - 처음부터 클래스 간 구조를 짜임새있게 코드를 짜는 건 역시 매우 어려운 일이었다. 객체지향 개발론, 추상화에 대한 공부를 더 해야겠다는 생각이 들었다. 또한, 상대적으로 쉽다고 넘어갔던 부분들을 다시 봐야겠다.
- 홍현승
    - 개념에 대한 이해보다는 베이스라인 코드부터 보는것이 좋았을것 같다. argparser에 익숙해져야할것 같고, 개발에 더 익숙해져야 한다는 생각이 들었다



## 랩업 리포트

### 대회 개요
- Open domain question answering 
    - 우리는 궁금한 것들이 생겼을 때, 아주 당연하게 검색엔진을 활용하여 검색을 한다. 이런 검색엔진은 최근 MRC (기계독해) 기술을 활용하며 매일 발전하고 있는데, 이 프로젝트에서는 우리가 당연하게 활용하던 검색엔진, 그것과 유사한 형태의 시스템을 만들어 본다. 


### 팀 구성 및 역할
- 문석암 Dense retrieval, bm25
- 박마루찬 Dense retrieval
- 박아멘 negative sampling, bm25
- 우원진 Custom-Reader model, ElasticSearch, Raytune실험
- 윤영훈 ElasticSearch, Raytune실험, preprocessing, postprocessing, Reader 모듈화 및 모델 실험
- 장동건 bm25 retrieval
- 홍현승 sweeper조사, koelctra 실험

### 수행한 미니 프로젝트 및 결과 분석

#### Reader
- Modularization
- Pretrained Model Custom(+ CLS_token, layer)
- Raytune(HyperParameter Optimization) -> 실패
- Postprocess에서 조사 제거
- Preprocess에서 학습 데이터의 답에 포함된 특수문자 외에 다른 특수문자 제거 후 실험
- top-k개의 문서에 대한 Concat의 성능과, 각각에서의 확률이 가장 큰 답으로 했을때의 성능 비교

#### Retriever
##### Sparse
- baseline
    - top-5 acc 50%
- bm25
    - k=1.2, b=0.75에서 top-5 acc 83.6%
    - k = 0.9, b = 0.6 에서 top-5 84.4% 
    - klue/bert-base tokenizer
    
##### Dense
###### 구현
![](https://i.imgur.com/T6WYDS5.png)

###### Top-5 retrieval 성능
- in-batch : Top-5 Acc ~40%
- negative sampling : Top-5 Acc ~30%

###### 해결사항
- 훈련 documents에서 중복문서가 있을 시에 negative sampling 훈련을 수행하면 positive sample을 오답으로 처리하게 되어 성능 하락이 발생
    - documents 중복, 특수문자 제거 전처리
    - in-batch 훈련으로 negative sample에 정답 문서가 들어가는 상황을 차단
- 전처리 적용, BM25 or elastic search top-N 문서로 negative sampling을 할 경우 더 높은 성능을 기대

##### Elastic
- 한국어 불용어 모음을 이용하여 필터링
- nori_tokenizer 사용
- top-5 : 85.5%

### 최종 프로젝트 결과
#### 성능 향상에 관여한 적용
- Retrieval로 하이 스코어를 기록한 Elastic Search, BM25의 Top-5 output을 사용하기로 결정하였다.
- klue/roberta-large, custom model로 MRC를 진행 했을 때 단일 모델 기준 EM ~72%를 달성하였다.
- Preprocess에서 학습 데이터의 답에 포함된 특수문자 외에 다른 특수문자 제거했을때 일부 모델에서 성능이 향상되었다.


#### 최종 모델 ( 이하 모델 앙상블 )
- xlm-roberta-large [BM25, Elastic]
- klue/roberta(base, large) [BM25, Elastic]
- klue/bert-base [BM25, Elastic]
- klue/roberta-large Custom [BM25, Elastic]

#### 최종 점수
- Public EM 65.830
- Private EM 65.280

### 자체 평가 의견

#### 잘했던 것, 좋았던 것, 계속할 것
- 각자 일을 나눠서 책임감있게 진행했다.
- 잘 된 점과 잘 되지 못한 점을 분석해서 팀원과 잘 나누었다.
- HuggingFace의 Pretrained 모델에 Custom을 진행했다.
- 성공하지는 못했지만 다양한 가설을 세우고 실험을 진행했다.
- 문제점을 넘기지 않고 원인에 대해 신빙성있는 추정을 했다.
- 리더보드에 신경을 많이 쓰기 보다는 성능의 절대적인 목표치를 세우고 진행한 것.

#### 잘못했던 것, 아쉬운 것, 부족한 것 -> 개선방향
- 작업속도가 너무 느렸다. -> 소통적 문제에서 대답이 실시간으로 이루어지지 않아서 느려진 점이 있다. 미리 표준 규격을 명확하게 해야 할 것이다.
- Retriever와 Reader로 나눠서 진행했지만 중간에 연결하는 pipeline이 잘 되지 않은 것 같다.
- 생각보다 프로젝트 전반을 넓게 보지 못한 부분도 크다고 생각한다. 
    - dense는 사실 retrieval에 한 부분일 뿐이였는데..
- 깃허브의 사용도 아쉬웠다. 브렌치 하나를 Merge했다가 Revert했는데 이 과정에서 무엇인가 문제가 있는 것인지 제대로 깃 관리가 되지 않았다.
- 기본적인 것만 적용해보려고 했던 것이 너무 제한적인 상황을 만든 것 같다. 다양한 실험을 시도라도 해보면 좋을 것 같다.
- 파이프라인 구현이 제대로 되었는지 정의를 하고, 확인하는 과정이 있어야 한다. 전체 과정을 세부적으로 나눠야 한다.



## 코드 정리

# Open Domain Question Answering
A solution for MRC Competition in the 2nd BoostCamp AI Tech by team AI-ESG 

## Content

## Background - MRC Tasks
Open Domain Question Answering (ODQA) is a task to find an exact answer to any question in Wikipedia articles. Thus, given only a question, the system outputs the best answer it can find. The default ODQA implementation takes a batch of queries as input and returns the best answer.



**This is an example:**

**Question**: 서울의 GDP는 세계 몇 위인가?
**Answer**: 세계 4위





## Project Outline


## Team

### Members of Team AI-ESG
| Name | github | contact |
| -------- | -------- | -------- |
| 문석암     | [Link](https://github.com/mon823) | mon823@naver.com |
| 박마루찬 | [Link](https://github.com/MaruchanPark) | shaild098@naver.com |
| 박아멘 | [Link](https://github.com/AmenPark) | puzzlistpam@gmail.com |
| 우원진 | [Link](https://github.com/woowonjin) | dndnjswls613@naver.com |
| 윤영훈 | [Link](https://github.com/wodlxosxos) | wodlxosxos73@gmail.com |
| 장동건 | [Link](https://github.com/mycogno) | jdg4661@gmail.com |
| 홍현승 | [Link](https://github.com/Hong-Hyun-Seung) | honghyunseung100@gmail.com |

## Structure
```
├── code
│   ├── read
│   │   ├── mrc_reader.py
│   │   ├── train.py
│   │   ├── arguments.py
│   │   ├── utils_qa.py
│   │   ├── utils_qa_save.py
│   │   └── trainers_qa.py
│   ├── reatrieval
│   │   ├── bm25.py
│   │   ├── elastic_search.py
│   │   ├── dense_train.py
│   │   ├── dense_inference.py
│   │   ├── dense_dataset.py
│   │   ├── dense_model.py
│   │   └── func.py
│   ├── ensemble.ipynb
│   ├── inference.py
│   └── arguments.py
└── data
    ├── wikipedia_document.json
    ├── test_dataset
    └── train_dataset
```

* ```read/``` : Train reader model
* ```retrieval/bm25.py``` : Make TF-IDF embedding and get bm25 scores
* ```retrieval/elastic_search.py``` : Build elastic search module
* ```retrieval/dense_*``` : Train, inference dense embedding retrieval


## Getting Started
### Hardware
- Ubuntu 18.04.5 LTS
- Intel(R) Xeon(R) Gold 5120 CPU @ 2.20GHz
- NVIDIA Tesla V100-SXM2-32GB

### Dependencies
- datasets==1.5.0
- transformers==4.5.0
- tqdm==4.41.1
- pandas==1.1.4
- scikit-learn==0.24.1
- konlpy==0.5.2
- wandb==0.12.4
- elasticsearch==7.9.2

### Install Requirements
```
pip install -r install/install_requirements.txt
source ./code/retrieval/elastic.sh
```

### Reader

#### Train
```
python train.py --model_name_or_path pre_xlm-roberta-large \
    --train_batch_size 4 \
    --epochs 5 --run_name {wandb run-name} 
```
### Retriever

#### Sparse Embedding (BM25)
```
python3 bm25.py --dataset_name ../../data/train_dataset \
    --model_name_or_path klue/bert-base --context_path wikipedia_documents.json
```

#### Elastic Search
```
python elastic_search.py (ElasticSearch 테스트때, 실제 사용할때는 실행할 필요없음.)
```

#### Dense Embedding
##### Train
in_batch - False(default) : training over negative docs from wiki
in_batch - True : in-batch training

```
python3 dense_train.py --p_enc_name_or_path klue/bert-base \
    --q_enc_name_or_path klue/bert-base \
    --run_name dense_train --tokenizer_name klue/bert-base \
    --save_path_p ./encoder/p_enc --save_path_q ./encoder/q_enc \
    --save_pickle_path ../../data/refac_test --num_neg 3  --in_batch True \
    --dataset_name ../../data/train_dataset \
    --context_path ../../data/preprocess_wikipedia_documents.json \
    --save_epoch 10 --batch_size 2 --num_train_epochs 10 --random_seed 452
```
##### Inference
```
python3 dense_inference.py --load_path_q klue/bert-base \
    --tokenizer_name klue/bert-base \
    --pickle_path ../../data/refac_test.bin \
    --context_path ../../data/preprocess_wikipedia_documents.json \
    --dataset_name ../../data/train_dataset
```
### Inference
```
python inference.py --output_dir ./outputs/test_dataset/ \
    --dataset_name ../data/test_dataset/ \
    --model_name_or_path {모델저장된 path} \
    --retrieval_name elastic --do_predict
```
- 만약 custom모델을 사용해 inference하는 경우 "--model_name custom_{custom모델 모듈 이름}"을 추가


