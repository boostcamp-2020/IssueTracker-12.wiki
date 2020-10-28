## 커밋 되돌리기
참고 자료: http://www.devpools.kr/2017/01/31/%EA%B0%9C%EB%B0%9C%EB%B0%94%EB%B3%B4%EB%93%A4-1%ED%99%94-git-back-to-the-future/

### reset
```git
git reset [옵션] [commit]
```
이전 commit 시점으로 되돌릴 수 있습니다.
#### 옵션
- --hard : 이후의 커밋 내용들을 모두 없앱니다.
- --soft : commit된 파일들을 staging area로 돌려놓는다.

### revert
```git
git revert [commit]
```
이전 커밋 내역을 그대로 남겨둔 채 해당 커밋만을 지운 새로운 커밋을 생성한다.

### reset vs revert
reset은 커밋 로그를 더 단순하게 만들어주고, 남아있으면 안되는 커밋들을 없애는 장점이 있습니다.
반면 여러가지 커밋이 있고 중간의 커밋만을 없애고 싶다면 reset을 하는 경우 그 이후의 커밋이 모두 없어져버리는 단점이 있습니다.
따라서 이러한 경우에는 revert를 사용해야 이후의 변경 내용들을 유지할 수 있습니다.
또한 원격 레포지토리에 push를 한 상태라면 reset을 할 경우 force 옵션을 추가하여 push 해야하는데 이것은 아주 위험하다! 팀원들이 되돌리려는 커밋 이후에 팀원들이 pull을 하지 않았다는 것을 확인할 수 있는 경우에 진행해야한다.