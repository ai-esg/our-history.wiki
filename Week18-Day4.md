# 팀 NLP 11조 Week18 Day4

## 목차
- [피어세션](#피어세션)
- [최종 프로젝트](#최종-프로젝트)
	- [ToDo](#todo)
		- [전처리](#전처리)


## 일자
- 2021.12.02 목

## 팀원
- 문석암_T2075
- 박마루찬_T2078
- 박아멘_T2090
- 우원진_T2137
- 윤영훈_T2142
- 장동건_T2185
- 홍현승_T2250

## 주간 일정
![](https://i.imgur.com/MVwtMXN.png)

## 피어세션
- 모델 최적화
    - 각자도생
    - squeeze net 만들려고 했는데, module 추가 제대로 되지 않음
    - 장동건님 서버에 기록하며 AutoML 시도

## 최종 프로젝트
[최종 프로젝트](/s_kXXdg_SmqCq8UDxRSr4A)에서 작성
[구글드라이브 링크](https://drive.google.com/drive/u/1/folders/1HkCFJ4kXdlGrLSts6nDhfs7LwoOhCVWl)
[피그마 링크](https://www.figma.com/file/d91bMBuPWj7HaT3DcjdcE6/Untitled?node-id=0%3A1)
### ToDo
#### 전처리
- 기준
구글 리뷰 : query, 네이버 블로그 : context

지역 하나당 query 몇 개?

코드를 수정가능하게 작성
- 최소 query 기준
- 최소 context 기준
- 최소 query 글자 기준 (최소 7자?)

- context 합치기 or 원본


blog google 이랑 합치기 (둘다 살아있는 기준)


data_gen.py -> 이것도 짜야함
``` python
데이터 1,2



blog_cr.py
cafe_cr.py // blog 데이터에 같이 들어가는???
google_cr.py


전처리 1 -> google_pre.py                 // ? txt 처리 제거할거 바꿔줄 것
    입력 : 서울/관광지/간데메공원.csv, ~~~
    -> google_review.json
    return    ->?
    
전처리 2 -> blog_pre.py                  // ? txt 처리
    입력 : tour_spot.json
    return    ->?
    
최종 데이터 (csv?) -> ??.py              // ? 데이터 2개를 보고 작업할 내용이 있는 것 ex)pair
arg

```



```json=
// train.json
{
    '서울' : {
        '관광지' : {
            '간데메공원' :[
                {
                    'query': "", // 선택
                    'context':"", // 종류 합친거 // 개별
                },
                {
                    'query': "", // X1
                    'context':"", // Y1
                },
                {
                    'query': "", // X2
                    'context':"", // Y2
                },
                {
                    'query': "", // X1
                    'context':"", // Y2
                },
                {
                    'query': "", // X2
                    'context':"", // Y1
                },
            ]
        },
        '레포츠' : {
            ...
        },
        '행사' : {
            ...
        }
    }
}
```

```json=
// blog.json
{
    "지역":{
        "테마":{
            "장소명":[
                {
                    "context": context,
                    "url": url,
                    "type": google / blog
                }
            ]
        }
    }
}
```


- 문석암 - blog 리뷰 전처리
- 박마루찬 - dense, 제외 해야 하는 장소 전처리
- 박아멘 
- 우원진 - 코드 모듈화 해서 정리, 구글데이터 전처리
- 윤영훈 - dense
- 장동건 - 디자인 조사
- 홍현승 - 구글 데이터 전처리(일단), 디자인 조사



프론트 디자인
