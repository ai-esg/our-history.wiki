# 팀 NLP 11조 Week20 Day1

## 목차
- [팀 NLP 11조 Week20 Day1](#팀-nlp-11조-week20-day1)
	- [목차](#목차)
	- [일자](#일자)
	- [팀원](#팀원)
	- [주간 일정](#주간-일정)
	- [피어세션](#피어세션)
	- [최종프로젝트](#최종프로젝트)
		- [협업 링크](#협업-링크)
		- [PR](#pr)
		- [알파 -> 목요일까지 피드백 받고 금욜날](#알파---목요일까지-피드백-받고-금욜날)
		- [FE](#fe)
		- [BE](#be)
		- [Model](#model)
		- [하면 좋은거](#하면-좋은거)


## 일자
- 2021.12.13 월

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

**install_requirements 작성을 생활화합시다~!**

### PR


### 알파 -> 목요일까지 피드백 받고 금욜날 
1. Dense
2. tour api docs (박마루찬)
    - 사용해본 분 있으면 코드 받는게 빨라서
3. FE tour api 응답 보여주기
4. Sparse (윤영훈)

### FE
- [x] 컴포넌트 구조로 변경
- [x] 드랍다운 추가 필요
- [ ] 응답 보여주기
- [ ] Logging page 또는 컴포넌트
- [ ] error page

### BE
- [ ] API 문서
    - {homepath}/dense/?query={query}&location={loc}
        - response (Get)
            - body
            ``` json
            {
              
            }
            ```
    - {homepath}/sparse/?query={query}&location={loc}
        - response (Get)
            - body
            ``` json
            {
            
            }
            ```
    - {homepaht}/log/?{추후 결정}
        - 아마 post(cloud storage) -> 200ok
- [ ] Model API
- [ ] Tour API
- [ ] Log API
    - 여기에 추후 작업
    - 꾸준한 feedback data
- [ ] DB 구축
    - cloud storage


### Model
- [x] Sparse 
- [ ] Dense

### 하면 좋은거
- [x] Load balancing
- [ ] Docker
- [ ] Kubernetes