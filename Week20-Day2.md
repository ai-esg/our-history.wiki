https://magnetikonline.github.io/markdown-toc-generate/

# 팀 NLP 11조 Week20 Day2

## 목차


## 일자
- 2021.12.14 화

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/SBJCjfy.png)
- [x] 1주차 멘토링 12/10(금) 16:00
- [ ] 2주차 멘토링 12/15(수) 16:30
- [ ] 3주차 멘토링 12/20(월) 16:00

## 피어세션

## 최종프로젝트

### 협업 링크
[최종 프로젝트](/s_kXXdg_SmqCq8UDxRSr4A)에서 작성

[구글드라이브 링크](https://drive.google.com/drive/u/1/folders/1HkCFJ4kXdlGrLSts6nDhfs7LwoOhCVWl)

[피그마 링크](https://www.figma.com/file/d91bMBuPWj7HaT3DcjdcE6/Untitled?node-id=0%3A1)

[프로토타입 링크](http://seokam.asuscomm.com:8088/)


### 개선해야 하는 것
- pair.json 관광지 대전 : 16, 대구 32, 광주 16, 울산 27
    - 너무 적지 않은가?
    - 원본 데이터 갯수가 144 개정도인데 길이 100 제한이랑 구글 리뷰 랑 같이 있어야 해서 
    - 아마 손보면 글자 수 ? 이걸 손봐야 할거 같긴하네요 
    - 7글자에서 MK pair 만들때 5 단어로 변경하는데 이부분이 리뷰가 사라지는 이유가 좀 될 거 같긴해요
    - 그런데 Sparse 결과만 보면 5글자 미만인 경우 성능이 너무 안좋아서 pair 가 이상한것때문에 저렇게 했는데 흠...
    - 음.. 몇 개 지역은 좀 수작업으로라도 데이터를 정리해서 추가해줄 수 있지 않을까? 생각도 들었어요 ㅋㅋ
    - Sparse의 경우 지역 갯수를 전국으로 테스트 했을 때도
    - 등장했던 곳이 또 등장하는 경우를 봤는데요,
    - Sparse의 성능 자체가 저희 태스크에 좀 안맞지 않나 싶기도 해요
    - 근데 덴스로 하려니 데이터를 어떻게 할지는 좀 더 생각해봐야겠어요

- 유사명소 검색 (retrieval_similar.py) area에 전국도 넣을 것
    - 피어세션 끝나고 하겠음 (박마루찬) -> 석암님 한테 전달
- 명소 검색 (Dense) area specific inference 코드 필요
    - retrieval_similar.py의 함수를 재활용 할 수 있게 수정하고 같이 import 해서 쓰는 방향으로 오늘 적용해보기 <- 어떨까요?

### 작업 순서
#### 유사 명소 검색
- [ ] Key error (location 입력되지 않음)
- [ ] body -> 횟수 때문 (1000번 풀어달라 얘기하기)
- [ ] 특정 장소 들어가면 source 다 보임 (http://seokam.asuscomm.com:8088/page=2&target=%EC%9D%B8%EC%99%95%EC%82%B0&location=%EC%84%9C%EC%9A%B8)
    - 석모도

#### 명소 검색
- 명소 검색 (전국)
    - 1. Dense PR 브랜치 적용 (석암)
- 명소 검색 (지역)
    - 2. Sparse의 지역에 대한 score 계산 방식 Dense와 같이 사용할 수 있게 함수 수정 (영훈, 마루찬)
    - 3. 지역 드랍다운 적용 (석암)

#### 유사 명소 검색
- area 전국 입력 받고 처리하게 수정 (마루찬)
- 명소 갯수가 적은 지역 '도'로 합치기 (유사 명소 검색)
    - 1. Sparse 에서 데이터 읽는 방식 변경 (마루찬)
    - 2. 드랍다운 변경 (석암)
- 유사 명소 검색 입력 장소 리스팅 전국에 대해서
    - 3. (석암)

**install_requirements 작성을 생활화합시다~!**

### PR
### 알파 -> 목요일까지 피드백 받고 금욜날 
1. Dense

### FE
- [x] 컴포넌트 구조로 변경
- [x] 드랍다운 추가 필요
- [ ] 유사 명소 검색에서 드랍다운 조건 변경
- [ ] 응답 보여주기
- [ ] Logging page 또는 컴포넌트
- [ ] error page

### BE
- [ ] cookiecutter 프로젝트 구조 github 업로드
- [ ] API 문서
- [ ] Model API
- [ ] Tour API
- [ ] Log API
    - 여기에 추후 작업
    - 꾸준한 feedback data
- [ ] DB 구축
    - cloud storage


### Model
- [x] Sparse 
- [x] Dense

### 하면 좋은거
- [x] Load balancing
- [ ] Docker
- [ ] Kubernetes