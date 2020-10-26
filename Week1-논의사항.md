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


#### BE - CRUD API
- 이슈
    - 이슈 등록(저장)하기(post)
        - 작성자 | 제목 | 마일스톤 | 레이블 | 작성시간 
        - 이슈번호 auto increment
    - 이슈 목록 가져오기(get)
        - 작성자 | 제목 | 마일스톤 | 레이블 | 작성시간 | 이슈 번호 |open/close 여부
        - 내가 할당이 되었는지(true/false)
        - 내가 댓글을 달았는지 여부(true/false)
    - 이슈 수정 : Update API 모두 따로 작성( 추후 리팩토링 여부 결정해요! )
        - 제목(patch)
        - 마일스톤(add/delete)
        - 레이블(add/delete)
        - open/close 여부(patch)
        - Assignees 목록
            - 가입 된 모든 유저를 후보 목록에 노출
        - 본인이 작성한 이슈만 수정 가능 
    - 이슈 삭제(delete)
        - 삭제 불가

- 댓글
    - 댓글 등록(post) 
        - 작성자 | 내용 | 이슈번호(fk) | 작성시간 | 본문여부
    - 댓글 가져오기(get)
        - 댓글 번호 | 작성자 | 내용 | 이슈번호(fk) | 작성시간 | 본문여부
    - 댓글 수정(patch)
        - 내용 
        - 댓글 작성자 본인만 수정 가능
    - 댓글 삭제(delete)
        - 삭제 불가 

- 레이블
    - 레이블 저장하기(post)
        - 이름 | 내용 | 색상
    - 레이블 목록 가져오기(get)
        - 레이블 번호 | 이름 | 내용 | 색상
    - 레이블 삭제(delete)
        - 레이블 번호에 해당하는 것 삭제
    - 레이블 수정(put)
        - 레이블 번호 | 이름 | 내용 | 색상

- 마일스톤
    - 마일스톤 생성하기
        - 제목 | 완료일 (Optional- 연도.월.일) | 마일스톤 세부 내용
        - 마일스톤 open/close는 구현x 
    - 마일스톤 목록 가져오기
        - 번호(id) | 제목 | 완료일 | open/close 이슈 개수
        - (참고) 이슈 open/close complete percent 계산 
    - 마일스톤 수정(put)
        - 마일스톤 번호 | 제목 | 완료일 | 내용
    - 마일스톤 삭제(delete)
        - 마일스톤 번호에 해당하는 것 삭제

- 유저 
    - 회원가입 
    - 로그인 
    - 로그아웃 (iOS 논의 후 결정)
    - 탈퇴 불가 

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
