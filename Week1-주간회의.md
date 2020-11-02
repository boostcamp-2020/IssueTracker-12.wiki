# Group12 Week1 
> J013 구승효 (SeunghyoKu) <br>
> J084 박재윤 (j03y14) <br>
> J186 정수원 (JungSWon) <br>
> S017 박성민 (rnfxl92) <br>
> S039 이승진 (devilzcough) <br>

## 논의사항 
- 그라운드 룰
    - 협업포인트
    - 미팅 방법, 지각, 활동, 코딩 컨벤션 등
    - 브랜치 관리 규칙
- 기능 요구사항 정리


### Ground Rule
#### 협업
- 깃헙 관련
    1. 브랜치 : master | release | web-FE web-BE ios | hotfix | ios-login-성민 , iOS-auth, web-BE-API-승효 | 
    2. 커밋메세지 : "`[feat] 이런저런내용, 커밋타이틀`" 멀티라인으로 상세 내용 기재
        - feat, refactor, style, docs, chore, test, fix
        - 참고: [커밋 컨벤션](https://github.com/nhn/fe.javascript/blob/master/.github/commit-message-convention.md)
    3. 프로젝트/이슈관리 
        - 깃 프로젝트를 web-BE, web-FE, iOS 로 나누어 관리

### Requirements
#### iOS
- 로그인/회원가입
    - 화면
    - sign with github / apple
- 이슈 목록
    - 이슈 필터
    - 목록 수정
- 이슈 세부 페이지
    - Edit 기능
    - 댓글
- 새 이슈 등록
    - 마크다운 글쓰기
    - 미리보기
- 레이블
    - 추가/수정
- 마일스톤
    - 추가/수정 기능

- 이슈, 레이블, 마일스톤 화면은 TableView 대신 CollectionView
- 테스트 가능한 구조
- 매주 도전꺼리 하나씩

#### BE
- DB 설계 + ERD 작성 + 구현
- Apple, Github OAuth 연결
- API 문서 작성

### 논의사항 
- iOS 요청사항 : BE에서 데이터 구조를 우선, 로그인은 나중에
    - ERD 작성이 우선, JSON 데이터구조 협의해서 공유 드릴게요!

### 이번주 도전과제
- 후보 : 씨퀄라이즈, 스웨거 , ... 

### 고민거리 
#### Web 
- SNS 로그인시 DB 관리 방법 
    - SNS 로그인/회원가입 로직 정리
#### 공통 
- 일정관리 방법
