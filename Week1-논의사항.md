# Group12 Week1 

## 논의사항 
- 그라운드 룰
    - 협업포인트
    - 미팅 방법, 지각, 활동, 코딩 컨벤션 등
    - 브랜치 관리 규칙
- 기능 요구사항 정리


### Ground Rule
#### 협업
- 깃헙 관련
    1. 브랜치 : master | release | web-FE web-BE ios | hotfix
        - 필요하면 추가
    2. 커밋메세지 : "[feat] 이런저런내용, 커밋타이틀" 멀티라인으로 상세 내용 기재
        - feat, refactor, style, docs, chore, test
    3. 프로젝트/이슈관리 
        - 깃 프로젝트를 web-BE,web-FE,iOS 로 나누어 관리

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
- CRUD API
    - 이슈 등록(저장)하기
        - 작성자 | 제목 | 마일스톤 | 레이블 | 이슈번호 | 작성시간
    - 이슈 목록 가져오기
        - 제목
        - 마일스톤
        - 레이블
        - 이슈 번호
        - 작성 시간
        - 작성자
        - open/close 여부
        - 할당된 사용자들
        - 댓글들
    - 레이블 저장하기
        - 이름
        - 내용
        - 색상
    - 레이블 목록 가져오기
        - 이름
        - 내용
        - 색상
    - 마일스톤 생성하기
        - 제목
        - 완료일 (Optional)
        - 마일스톤 세부 내용
    - 마일스톤 목록 가져오기
        - 마일스톤 이름
        - 완료일 or "No due date"
        - open/close 이슈 개수


### 논의사항 
- iOS 요청사항 : BE에서 데이터 구조를 우선, 로그인은 나중에
    - ERD 작성이 우선, JSON 데이터구조 협의해서 공유 드릴게요!

