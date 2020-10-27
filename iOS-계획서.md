### 참석자 🤠
* S017_박성민
* S039_이승진

### 회의 시간 ⏰
> 2020.10.26

***

## 요구사항 (iOS)
자세한 feature list 는 projects 확인!

- 로그인 화면
    - GitHub / Apple OAuth 
    - 로그인 화면
    - 나중에 회원가입 구현
- 이슈 목록 화면
    - 이슈 목록
        - Collection View
        - swipe - delete : https://github.com/SwipeCellKit/SwipeCellKit
    - 새 이슈
    - 필터
    - Edit
        - cell 다중선택
    - tap bar
- 이슈 상세 화면
    - Comments 표시
    - modal → 댓글추가, 레이블, 마일스톤 편집 등
    - 선택 사항들 추가 - edit기호 / 이모지 등
    - Edit ⇒ 수정 화면
- 글 작성 화면 (← 새 이슈 + 수정 화면 재사용)
    - 마크다운 text field - 조사하기
    - UIMenuController ⇒ Cut, Copy, Insert Photo (미리보기+ 로딩바)
        - [참고](https://zeddios.tistory.com/607)
- 필터 화면
- 레이블 화면
- 마일스톤 화면
- 네트워크
    - Alamofire
    - Kingfisher

- Design Pattern
    - MVC
    - Test 용이하게

