### 바닐라JS 프로젝트의 **MarkKarly** wiki페이지에 오신걸 환영 합니다 👩🏻‍💻

<br/>

## 최강오윤안 - 팀원소개 
|최동현([donghyeon413](https://github.com/donghyeon413))|강지윤([eeeyooon](https://github.com/eeeyooon))|오소민([somin00](https://github.com/somin00))|윤성민([sm022](https://github.com/sm022))|안유진([Anyudbwls](https://github.com/Anyudbwls))|
|:---:|:---:|:---:|:---:|:---:|
|![최동현](https://user-images.githubusercontent.com/102462534/217584049-7d6aa088-72e9-4467-a13b-23d873f23584.png)|![강지윤](https://user-images.githubusercontent.com/102462534/217584013-0e173a6c-a9fb-4611-b5e6-eefebf6cc506.png)|![오소민](https://user-images.githubusercontent.com/102462534/217584041-79d8a4fc-0339-4d20-9d50-d1623d81cc60.png)|![윤성민](https://user-images.githubusercontent.com/102462534/217584045-4b0d6322-583e-4aab-a508-10750023e088.png)|![안유진](https://user-images.githubusercontent.com/102462534/217584038-9d3b41d4-2369-41ce-b7d0-789eba0d7e7c.png)

<br/>
<br/>

## Team Rule
- 매일 데일리스크럼 진행. 오전 9시에는 전날의 작업과 오늘의 목표를 얘기하고, 논의사항이나 질의응답의 시간을 갖는다. 오후 5시 반에는 오늘 하루의 목표 달성량과 내일의 계획 등에 대해 논의한다.
- 다함께 정한 컨벤션과 템플릿을 최대한 사용한다.
- 각자 구현해야 할 백로그를 추가하고, 이슈에 등록하여 세분화하도록 한다.
- 무엇이든 잘 모르는 부분이 생기면 우선 질문을 한다.

<br/>
 
## 회의 및 데일리 스크럼 
1월 

|일|월|화|수|목|금|토|
|---|---|---|---|---|---|---|
| | | | | | [27](https://github.com/sm022/marketkarly/wiki/230127-1%EC%B0%A8-%ED%9A%8C%EC%9D%98) | 28 |
| [29](https://github.com/sm022/marketkarly/wiki/230129-2%EC%B0%A8-%ED%9A%8C%EC%9D%98) | [30](https://github.com/sm022/marketkarly/wiki/230130-3%EC%B0%A8-%ED%9A%8C%EC%9D%98) | [31](https://github.com/sm022/marketkarly/wiki/230131-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC) | | | | |

2월

|일|월|화|수|목|금|토|
|---|---|---|---|---|---|---|
|  |  |  | [1](https://github.com/sm022/marketkarly/wiki/230201-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC) | [2](https://github.com/sm022/marketkarly/wiki/230202-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC) | [3](https://github.com/sm022/marketkarly/wiki/230203-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC) | 4 |
| 5 | [6](https://github.com/sm022/marketkarly/wiki/230206-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC) | [7](https://github.com/sm022/marketkarly/wiki/230207-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | **8** | 9 | 10 | 11 |


<br/>
 

## 컨벤션 

### 커밋 컨벤션 

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `test` : 테스트 코드 작성 및 수정
- `style` : 컴포넌트 스타일 및 테마 변경 등의 수정 사항
- `chore` : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경)
- `setting` : Eslint, dependency, config 파일 등의 수정 사항
- `docs` : README 파일 수정
- `refactor`: 코드를 리팩토링 (함수 분리 포함)
- `modify`: 코드 변경.

<br/>
 

### 코드 컨벤션

- 변수명은 카멜 표기법(abCde) 사용
- tab-size: 2
- 이미지명은 스네이크표기법 (단어와 단어 사이에 _를 사용)
- 세미콜론은 필수적으로 붙이기 (프리티어 사용하기)
- 주석으로 함수에 대한 설명 간단히 적어놓기 (취합 시 이해를 돕기 위해)
- 이벤트 핸들러는 on + 메소드명 + Handler로 정의하기 (ex. onClickHandler)
-클래스명, 아이디명은 케밥 표기법으로(- 하이픈 사용)

<br/>
 

### 브랜치 컨벤션 

- main : 프로덕트의 메인 브랜치, 실제 배포되는 브랜치 (main은 공동 협의 전까지 함부로 머지하지 않기!!)
- develop : 개발 소스 코드들을 관리하는 브랜치
- feature : 작업 단위들을 나누는 브랜치. 단어의 구분이 필요할 땐 카멜 케이스로 구분한다. (ex. git flow feature start buttonComponent)
- fix: 버그에 대한 수정 작업을 하는 브랜치, 단어의 구분이 필요할 땐 카멜 케이스로 구분


<br/>
 
## 이슈 템플릿 

```
## 변경사항
(여기에 커밋 단위들 = 구체적인 백로그들 적으시면 됩니다)
<br/>

## 작업 유형
(커밋 작업시 여기 신규 기능 추가에 체크 부탁드려요)

- [ ]  신규 기능 추가
- [ ]  버그 수정
- [ ]  리팩토링
- [ ]  문서 업데이트
- [ ]  단순 코드 스타일 변경(세미콜론 추가 등)
```

<br/>
 
## PR(PullRequest)템플릿

```
## 제목 (PR 제목 작성하는법 아래에 추가해놓음)

<br/>

## close #이슈 번호
(close#이슈번호 하면 머지시, 이슈 자동으로 닫힘)

<br/>

## 작업 내용
(세부적인 백로그들 = 커밋 단위들 작성)


<br/>

## 주의사항

<br/>
```

<br/>
 