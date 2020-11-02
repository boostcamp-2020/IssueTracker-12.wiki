![IssueTracker](https://user-images.githubusercontent.com/46087226/97414841-d3b29280-1947-11eb-975d-57222681f193.png)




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
    - 댓글 가져오기(get) /api/issue/[이슈번호]/comments
        - 댓글 번호 | 작성자 | 내용 | 이슈번호(fk) | 작성시간 | 본문여부
    - 댓글 수정(patch) `/api/issue/[이슈번호]/comments/[댓글번호]`
        - 내용 
        - 댓글 작성자 본인만 수정 가능
    - 댓글 삭제(delete) `/api/issue/[이슈번호]/comments/[댓글번호]`
        - 삭제 불가 

- 레이블
    - 레이블 저장하기(post) 
        - 이름 | 내용 | 색상
    - 레이블 목록 가져오기(get)
        - 레이블 번호 | 이름 | 내용 | 색상
    - 레이블 삭제(delete) `/api/label/[label번호]`
        - 레이블 번호에 해당하는 것 삭제
    - 레이블 수정(put) `/api/label/[label번호]`
        - 레이블 번호 | 이름 | 내용 | 색상

- 마일스톤
    - 마일스톤 생성하기
        - 제목 | 완료일 (Optional- 연도.월.일) | 마일스톤 세부 내용
        - 마일스톤 open/close는 구현x 
    - 마일스톤 목록 가져오기
        - 번호(id) | 제목 | 완료일 | ~~open/close 이슈 개수~~
        - (참고) 이슈 open/close complete percent 계산 
    - 마일스톤 수정(put) `/api/milestone/[마일스톤번호]`
        - 마일스톤 번호 | 제목 | 완료일 | 내용
    - 마일스톤 삭제(delete) `/api/milestone/[마일스톤번호]`
        - 마일스톤 번호에 해당하는 것 삭제

- 유저 
    - ~~회원가입~~
    - SNS 로그인
       1. 프론트에서 SNS 로그인 해서 username 받아온다.
       2. 프론트에서 백엔드로 username, social 확인 api 호출 GET `/api/auth/:social/:username`
       3. 백엔드에서 username, social이 있다는 응답이 오면 프론트에서 토큰을 만든다.
       4. 프론트에서 다른 api 요청 보낼 때 토큰을 포함해서 api 요청을 보낸다.
    - 로그아웃 -> 프론트
       1. 프론트에서 토큰 삭제
    - 탈퇴 불가 


#### Rest API Response Example
``` json
{
    "issue_list": [
        {
            "issue_id": 123,
            "writer": "admin",
            "title": "my-title",
            "milestone": {
                "milestone_id" : 12,
                "title" : "milestone-title"
            },
            "label": {
                "label_id": 123,
                "name": "label-name",
                "description": "label-description",
                "color": "#ffffff",
            },
            "write_time": "2020-10-20 15:12:10",
            "is_opened": true,
            "is_assigned": true,
            "is_mentioned": true
        }, 
        {
            "issue_id": 1234,
            "writer": "admin",
            "title": "my-title",
            "milestone": {
                "milestone_id" : 12,
                "title" : "milestone-title"
            },
            "label": {
                "label_id": 123,
                "name": "label-name",
                "description": "label-description",
                "color": "#ffffff",
            },
            "write_time": "2020-10-20 15:12:40",
            "is_opened": true,
            "is_assigned": true,
            "is_mentioned": true
        }
    ]
}
```