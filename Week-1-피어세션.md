## Week1 피어세션 
> 2020.10.30 (금) <br>
> 11팀 J001 강경수, J189 조민재, J192 조정혜, S006 김근수, S030 양어진 <br>
> 12팀 : J013 구승효, J084 박재윤, J186 정수원, S017 박성민, S039 이승진

### 🍎 iOS

- PullUpView!?(밑에서 끌어올리는 창 구현) 어떻게? - Floating Panel
    - 라이브러리 or 직접 구현 (어떻게?)
    - [Floating Panel](https://github.com/SCENEE/FloatingPanel)
- 화면마다 View 구성이 비슷비슷한데, 다 나누는지 재사용 하는지
``` 저희 가게는 반찬재활용을 하지 않습니다!```
    - TableView or CollectionView
    - If CollectionView:
        - Differable? or Compositional?
            - 기본적인 Datasource 사용
        - Delete랑 Edit_mode에서의 checkbox 어떻게?
            - 라이브러리를 사용했음

- 이슈생성부분 Image
    - image picker에서 받아서 upload 요청 하고 url 받아와서 내용에 넣어줘야 할듯?
- CollectionView Swipe액션 (delete, issue close)
    - SwipeCellKit 라이브러리 사용
- Markdown Lenderer open source 있음 공유좀 해줘요 🙏
    - https://github.com/indragiek/MarkdownTextView
    - 아직 안써봤는데 써보고 소감좀......


### 🕸︎ WEB

- 서버 & DB에서 이미지 처리 어떻게
    - ncp storage service 이용할 예정
    - 이미지 업로드 API : imgur API 

- API 명세서 작성은 어떻게
    - Swagger 같은 서드파티 툴 사용했는지
    - postman에서도 명세서 자동으로 문서 만들어준다는 정보 입수!
    - Gitbook이라는 것도 많이 쓴다고 하네요! 버전관리도 가능하다는..
    - 취향 차이.......


- 클라이언트 배포 시, 80번 포트에서 3000번 포트로 리다이렉트 시켰는지...
    - 리다이렉트 안하면 URL에 포트번호 명시적으로 기입...??
    - iptable
    - 80번 포트로 처음부터 설정 but OS 가 허락해주지 않는다
        - https://hilzo.tistory.com/53
    - [관련 stackoverflow 질문](https://stackoverflow.com/questions/33272967/how-to-make-the-webpack-dev-server-run-on-port-80-and-on-0-0-0-0-to-make-it-publ)

- 이슈 Update API 
    - 제목, 마일스톤, 레이블, 개/폐, Assignees 목록 수정 따로?같이?
    - API는 동일하게, PATCH 처리

- Assignees 추천 목록에 노출되는 유저 기준?
    - 회원가입 된 모든 유저 

- bin, config, util 구분 
    - 예) sql query문 , db connection pool , 반복코드 단순화? , response 상태코드 등 
    - config : db connection, passport , query
    - util : 반복코드 단순화? 
        - 다른 프로젝트에서도 사용할 수 있는 범용적인 파일들이 있어야 한다고 압니다.
    
- CRA 사용 안 하고 리액트 프로젝트 초기화 하면서 겪은 어려움 같은게 없었는지
    - codesandbox 활용 : react project 구조를 자동으로 생성해주어서 참고
    - ⭐️Atomic pattern : directory 구조🤞 
    - webpack 돌릴 때 host 옵션 주기(옵션 주지않고도 시도..🔨)

### Ground Rule 공유
