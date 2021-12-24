# 팀 NLP 11조 Week21 Day4

## 목차

- [피어세션](#피어세션)
- [최종프로젝트](#최종프로젝트)
	- [협업 링크](#협업-링크)
	- [To DO](#to-do)
	- [하면 좋은거](#하면-좋은거)
	- [dotenv 사용법](#dotenv-사용법)

## 일자
- 2021.12.23 목

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/Z0BCNSk.png)
- [x] 1주차 멘토링 12/10(금) 16:00
- [x] 2주차 멘토링 12/15(수) 16:30
- [x] 3주차 멘토링 12/20(월) 16:00

## 피어세션

## 최종프로젝트

### 협업 링크
[최종 프로젝트](/s_kXXdg_SmqCq8UDxRSr4A)에서 작성

[구글드라이브 링크](https://drive.google.com/drive/u/1/folders/1HkCFJ4kXdlGrLSts6nDhfs7LwoOhCVWl)

[피그마 링크](https://www.figma.com/file/d91bMBuPWj7HaT3DcjdcE6/Untitled?node-id=0%3A1)

[프로토타입 링크](http://seokam.asuscomm.com:8088/)


**install_requirements 작성을 생활화합시다~!**

### To DO
- [ ] 엘라스틱 서치 결과랑 비교해서 Dense의 유효성 검사 
- [x] 9,10번 모델 돌리기 -> 바로
- [ ] 최종프로젝트 문서 정리
    - [ ] Readme
- [x] tutorial page
    - ![](https://i.imgur.com/pTbrvsS.png)

- [ ] 유사명소 검색 sparse -> elastic
- [ ] 유사명소 검색 context 모조리 사용하기



### 하면 좋은거
- [x] Load balancing
- [x] tutorial page
- [ ] Docker
- [ ] Kubernetes


### dotenv 사용법

``` python
import os
from dotenv import load_dotenv

env_path = os.path.expanduser("~/final-project-level3-nlp-11/code/.env")
load_dotenv(dotenv_path=env_path, verbose=True)

code_path = os.getenv("DATA_GEN_CODE_PATH") 
```
