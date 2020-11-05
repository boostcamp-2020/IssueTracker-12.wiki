# IssueTracker iOS

## 0. Git / 기타 문제
### 프로젝트 생성
- SwiftLint 적용.   

### gitIgnore
[gitignore.io - 자신의 프로젝트에 꼭 맞는 .gitignore 파일을 만드세요](https://www.toptal.com/developers/gitignore)

**사용한 Keyword**
- Xcode
- Swift
- CocoaPods
- MacOS

Github에 Push 했는데 새로운 gitignore 를 다시 적용하고 싶을 때,
```powershell
$ git rm -r --cached . 
$ git add . 
$ git commit -m "Apply .gitignore" 
$ git push
```

### GitHub에 올리는 이미지 사이즈
다음과 같은 형식으로 작성
`<img src="/img/myImg.png" width="40%">`

### Conflict 문제
- PR Merge 시, 충돌 발생 시, Github Web Editor 를 통해 파일 내용을 직접 수정할 수 있음
- git status 명령어를 통해 파일 수정가능
- <<<<<<<’ 부터 ‘=======‘ 사이의 구간 : 현재 체크 아웃된 파일의 내용
- ‘=======‘ 부터 ‘>>>>>>> ’ 사이의 구간 : 병합하려는 대상인 브랜치의 코드 내용

파일 수정 시, 코드 내용을 제외한 특수 기호 등은 제거해주어야 함!

**참고.**
- [How to Resolve Common Github Merge Conflicts - Rollout](https://rollout.io/blog/resolve-github-merge-conflicts/)
- [branch 병합 시 충돌해결 - 지옥에서 온 Git](https://opentutorials.org/module/2676/15275)

### Storyboard Error
<img width="536" alt="스크린샷 2020-10-28 오후 2 45 29" src="https://user-images.githubusercontent.com/33716159/97403854-7fec7d00-1938-11eb-9c05-ade32b00c8c9.png">

충돌 문제를 해결 중, 스토리 보드에 문제가 생겨 다음 에러창과 함께 스토리보드가 열리지 않는 문제 발생
- 스토리 보드를 코드로 확인하는 방법
: Storyboard 우클릭 -> Open As -> Source Code
-> 문제가 발생하는 부분 수정하기

### NetworkManager
Alamofire를 통해 각 메서드 구현
```swift
// 제네릭을 사용하여 여러가지 객체에 상관없이 사용 가능
func getRequest<T: Decodable>(url: URLs, type: T.Type, completion: @escaping (T?) -> Void) {
        let alamo = AF.request(url.rawValue, method: .get, parameters: nil).validate(statusCode: 200..<300)
        
        alamo.responseJSON { response in
            switch response.result {
            case .success(_) :
                guard let data = response.data else {return}
                let result = self.decodeJSON(data: data, type: type)
                completion(result)
            case .failure(let error) :
                print(error)
            }
        }
    }
```

## 1. Login
### Feature List
- [x] 로그인 화면 구성
- [x] GitHub OAuth 지원
- [x] Apple OAuth 지원
- [ ] 인증 되고 나면 `3. Issue List` 화면으로 이동
- [ ] 앱 시작 시, 이미 발행한 OAuth 토큰이 있는 경우, 로그인 화면 생략 후 바로 `3. Issue List` 화면으로 표시
- [ ] 아이디 : 최소 6자리 ~ 16자리 입력 가능
- [ ] 비밀번호 : 최소 6자리 ~ 12자리 입력 가능

**선택 사항**
- [ ] 아이디, 비밀번호 입력 후, 로그인 기능
- [ ] 회원 가입 버튼 누를 시, `2. Join` 화면으로 이동

### 화면 구성
<img width="357" alt="로그인" src="https://user-images.githubusercontent.com/28432479/97869681-36939780-1d55-11eb-91f8-3de3ac43e6ed.png">

- [2020.10.29 View 초기 버전]
- [2020.11.02 Login View 수정]


[2020.11.02 Sign in with Apple/Github]
### Sign in with Apple
- `AuthenticationServices` import 하기 
- `ASAuthorizationControllerDelegate` 및  `ASAuthorizationControllerPresentationContextProviding` 채택
- AppleIDButton 만들기
```swift
let appleIDButton = ASAuthorizationAppleIDButton()
appleIDButton.addTarget(self, action: #selector(handleAuthorizationAppleIDButtonPress), for: .touchUpInside)
self.oAuthStackView.addArrangedSubview(appleIDButton)
```
: `Sign in with Apple` 은 Apple 에서 버튼 디자인까지 제공이 되는데
: Sign in 버튼, black 색상, border 가 없는 것이 default 디자인

- Apple Button 눌렀을 때, Action
```swift
@objc
func handleAuthorizationAppleIDButtonPress() {
  
    let request = ASAuthorizationAppleIDProvider().createRequest()
    request.requestedScopes = [.fullName, .email]
    
    let controller = ASAuthorizationController(authorizationRequests: [request])
    controller.delegate = self
    controller.presentationContextProvider = self
    controller.performRequests()
}
```

- `ASAuthorizationControllerDelegate` 
```swift
extension LoginViewController: ASAuthorizationControllerDelegate {
    
    // 성공 시, 인증 정보 반환
    func authorizationController(controller: ASAuthorizationController, didCompleteWithAuthorization authorization: ASAuthorization) {
        
        switch authorization.credential {
        case let appleIDCredential as ASAuthorizationAppleIDCredential:
            let userIdentifier = appleIDCredential.user
            let fullName = appleIDCredential.fullName
            let email = appleIDCredential.email
            
        case let passwordCredential as ASPasswordCredential:
            let userName = passwordCredential.user
            let password = passwordCredential.password
            
        default:
            break
        }
    }
    
    // 인증 에러
    func authorizationController(controller: ASAuthorizationController, didCompleteWithError error: Error) {
        
        print(error)
    }
}
```
	- didCompleteWithAuthorization : 인증이 성공했을 때 호출
	-> user(Identifier), fullName, email 값을 얻을 수 있음
	- didCompleteWithError : 인증이 실패했을 때 호출

- `ASAuthorizationControllerPresentationContextProviding`
```swift
extension LoginViewController: ASAuthorizationControllerPresentationContextProviding {
    func presentationAnchor(for controller: ASAuthorizationController) -> ASPresentationAnchor {
        return self.view.window!
    }
}
```
	- presentationAnchor : presentation context UI를 어디에 띄울지 적합한 View Anchor 반환
	-> 일반적으로 view의 window를 반환함

- capability 추가
<img width="946" alt="스크린샷 2020-11-02 오후 8 31 52" src="https://user-images.githubusercontent.com/28432479/97869862-79556f80-1d55-11eb-953b-0d3cdbe88357.png">

: Project 에서 `Signing & Capabilities` -> `+ Capability` -> `Sign in with apple` 검색 후 추가
-> AppleLogin.entitlements 파일이 생김
<img width="845" alt="스크린샷 2020-11-02 오후 8 34 07" src="https://user-images.githubusercontent.com/28432479/97869871-7a869c80-1d55-11eb-8469-d82fcbdeee58.png">

- 실행 화면
<img src="https://user-images.githubusercontent.com/28432479/97850297-2e2c6400-1d37-11eb-8eb4-969c4f843af8.png" width="40%">

: `request.requestedScopes = [.fullName, .email]` 요청 범위에 fullName과 email을 요청했기 때문에 두 가지 정보가 나타나게 됨

: 요청 가능한 옵션은 fullName, email 두 개 뿐 임

**To-do**
- [ ] 사용자의 Credentials State 확인하기

**참고.**
- [iOS 애플 로그인 사용해보기(Sign in with Apple) :: jinnify 기술 블로그](https://jinnify.tistory.com/72)
- [Buttons - Sign in with Apple - Human Interface Guidelines - Apple Developer](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple/overview/buttons/)
- [Authentication Services Docs](https://developer.apple.com/documentation/authenticationservices)


### Sign in with Github

- [Sign in to GitHub · Register](https://github.com/settings/applications/new) 에서 깃헙 로그인을 사용할 앱 등록하기
<img width="437" alt="스크린샷 2020-11-02 오후 8 59 41" src="https://user-images.githubusercontent.com/28432479/97870125-d9e4ac80-1d55-11eb-9e6b-8f7259b92dfc.png">

	- Authorization callback URL : 사용자가 로그인 후 Authorize 버튼을 눌렀을 때, redirection 해주는 URL
	
- Register application 누르면 다음과 같은 화면을 볼 수 있음
<img width="581" alt="스크린샷 2020-11-02 오후 9 02 12" src="https://user-images.githubusercontent.com/28432479/97870129-dbae7000-1d55-11eb-9bab-9398d74954d4.png">

- Xcode -> Info -> URL Types 에서 `+` 버튼을 눌러 URL Scheme 등록하기
<img width="1131" alt="스크린샷 2020-11-02 오후 4 25 21" src="https://user-images.githubusercontent.com/28432479/97870139-df41f700-1d55-11eb-999d-22da0841ab5e.png">

- client  정보를 갖는 `GithubConstants` 구조체를 만들어 데이터를 저장

**To-do**
- [ ] [보안이슈] Github API 를 통해 값을 가져오도록 변경하기

- `LoginManager` 클래스 Singleton 으로 생성
- `Alamofire` import
(Podfile 에 추가하지 않았다면 추가 후, pod install)
```swift
func requestCode() {
    let urlString = "https://github.com/login/oauth/authorize?client_id=\(GithubConstants.clientID)&scope=\(GithubConstants.scope)"
    if let url = URL(string: urlString), UIApplication.shared.canOpenURL(url) {
        UIApplication.shared.open(url)
        
        // redirect to scene
    }
}
```

- `Sign in with Github` 버튼이 눌렸을 때, 위 함수 호출하기

- 실행 화면
<img src="https://user-images.githubusercontent.com/28432479/97850326-3ab0bc80-1d37-11eb-97bd-5006a18ad6bb.png" width="40%">

**참고.**
- [Authorizing OAuth Apps - GitHub Docs](https://docs.github.com/en/free-pro-team@latest/developers/apps/authorizing-oauth-apps)
- [iOS Github OAuth Access Token 얻기 (깃헙으로 로그인)](https://eunjin3786.tistory.com/211)
- [How to add GitHub Login button to your iOS app using Swift | John Codeos](https://johncodeos.com/how-to-add-github-login-button-to-your-ios-app-using-swift/)


## 3. Issue List
[마지막 수정일 2020.11.05]
### featureList 
- [x] Navigation ViewController로 생성 후, Tabbar embed
- [x] 첫번째 Tab
- [x] Issue List 화면 구성
	- [x] 이슈 리스트 부분은 collection view 사용
~~- [ ] Edit 화면과 공통된 cell 은 nib 파일로 만들어 재사용하기~~
추후에 시간이 된다면.....
	- [x] description 은 최대 2줄까지 가능
	- [x] 마일스톤과 레이블은 버튼을 이용하여 라벨처럼 사용하기
- [x] Edit 버튼 누르면 `4. Edit Issue List` 화면으로 이동
- [x] 이슈 선택 시, `5. Issue Detail` 화면으로 이동
- [x] 하단의 + 버튼 누르면 `7. New Issue` 화면으로 이동
- [x] 왼쪽 상단 Filter 버튼 누르면 `8. Filter` 화면으로 이동

- [x] Issue Data 를 받기 위한 Issue 모델 생성
	- [x] 받은 데이터 화면에 적용하기
- [ ] Issue 설명 부분은 Comment Data 를 받아와야 함
	- [ ] 받은 데이터 화면에 적용하기

**선택사항**
- [ ] 이슈를 우에서 좌로 드래그 시, Delete 와 Close 버튼 표시하기
	- [x] SwipeCellKit
	[GitHub - SwipeCellKit/SwipeCellKit: Swipeable UITableViewCell](https://github.com/SwipeCellKit/SwipeCellKit)
	- [ ] Delete : 빨간색, 선택 시 해당 이슈 제거
	- [ ] Close : 초록색, 선택 시 해당 이슈 닫기
     
![화면 녹화 2020-10-27 위치 오전 11 48 44](https://user-images.githubusercontent.com/33716159/97251041-800e4f00-184a-11eb-879c-66f0832c69df.gif)       
delete, close버튼의 기능 구현은 추후 데이터구조 확정 후 구현


### 화면 구성
- Issue List Cell 디자인 변경
<img width="387" alt="스크린샷 2020-11-03 오후 5 26 40" src="https://user-images.githubusercontent.com/28432479/98089853-a6755f80-1ec6-11eb-913e-513977247faa.png">

	- Open/Close 여부 라벨 표시, 마일스톤 라벨 위치 변경
	- 하단에 다중 레이블을 설정했을 때, 스크롤 뷰를 통해 확인 할 수 있도록 변경

**To-do**
- [x] cell 사이에 separator 필요
-> cell 사이 spacing 1로 변경
-> collection view 및 cell 의 배경 색을 변경하는 것으로 해결

- 전체 화면

	- [2020.11.04 이슈 리스트 화면 수정]
	- [2020.11.05 데이터를 받아와 적용된 화면, 디자인 일부 수정]
<img width="762" alt="스크린샷 2020-11-05 오후 8 27 46" src="https://user-images.githubusercontent.com/28432479/98237249-f24c0580-1fa7-11eb-8665-26054ebb68ed.png">

### Open/Close Label
- PaddedLabel 사용
-> text 중앙 정렬
- AttributedString을 이용하여 라벨에 이미지 추가
- 이미지와 텍스트의 높이를 맞추기 위해, y 값을 font의 descender 로 설정
```swift
guard let iconImage = UIImage(named: "openMark") else { return }
guard let issueFont = openLabel.font else { return }

let attributedString = NSMutableAttributedString(string: "")
let imageAttachment = NSTextAttachment()
imageAttachment.image = iconImage

imageAttachment.bounds = CGRect(x: 0, y: issueFont.descender, width: 15, height: 15)
attributedString.append(NSAttributedString(attachment: imageAttachment))
attributedString.append(NSAttributedString(string: " Open"))
openLabel.attributedText = attributedString
```

**To-do**
- [x] 데이터를 받아와 Open/Close 여부에 따라 라벨 설정
```swift
private func openLabelConfigure(isOpen: Int) {
    var imageName = "openMark"
    var text = " Open"
    var textColor = UIColor(named: "openIssueColor")
    var backgroundColor = UIColor(named: "openIssue Background Color")
    if isOpen == IssueOpen.closed.rawValue {
        imageName = "closeMark"
        text = " Closed"
        textColor = UIColor(named: "closeIssueColor")
        backgroundColor = UIColor(named: "closeIssue Background Color")
    }
    guard let iconImage = UIImage(named: imageName) else { return }
    guard let issueFont = openLabel.font else { return }
    
    let attributedString = NSMutableAttributedString(string: "")
    let imageAttachment = NSTextAttachment()
    imageAttachment.image = iconImage
    
    imageAttachment.bounds = CGRect(x: 0, y: issueFont.descender, width: 15, height: 15)
    attributedString.append(NSAttributedString(attachment: imageAttachment))
    attributedString.append(NSAttributedString(string: text))
    openLabel.attributedText = attributedString
    openLabel.textColor = textColor
    openLabel.backgroundColor = backgroundColor
}
```
- [ ] 다른 화면에서도 사용할 수 있도록 분리하기

### Labels ScrollView
- Horizontal ScrollView 에 Label 추가
```swift
let labels = ["ios", "test", "web", "dhdhdhdh", "dkkdslk", "fjk", "dkdkfjdl", "dlskjfkel"]
        
var xPosition: CGFloat = 0
labels.forEach { label in
    let newLabel = PaddedLabel()
    newLabel.text = label
    newLabel.backgroundColor = UIColor.green
    newLabel.textAlignment = .center
    newLabel.paddingWidth = 14
    newLabel.paddingHeight = 10
    newLabel.cornerRadius = 10
    let labelWidth = newLabel.intrinsicContentSize.width
    
    newLabel.frame = CGRect(x: xPosition, y: 0, width: labelWidth, height: 20)
    
    xPosition += (labelWidth + 6)
    labelScrollView.addSubview(newLabel)
    labelScrollView.contentSize.width = xPosition
}
```

**To-do**
- [x] 데이터를 받아와 라벨 속성을 설정할 수 있도록 수정
```swift
private func labelsConfigure(labels: [Label]) {
        
    var xPosition: CGFloat = 0
    labels.forEach { label in
        let newLabel = PaddedLabel()
        newLabel.text = label.labelName
        newLabel.backgroundColor = UIColor(hex: label.color)
        newLabel.textAlignment = .center
        newLabel.paddingWidth = 14
        newLabel.paddingHeight = 10
        newLabel.cornerRadius = 10
        let labelWidth = newLabel.intrinsicContentSize.width
        
        newLabel.frame = CGRect(x: xPosition, y: 0, width: labelWidth, height: 20)
        
        xPosition += (labelWidth + 6)
        labelScrollView.addSubview(newLabel)
        labelScrollView.contentSize.width = xPosition
    }
}
```

## 4. Edit Issue List
[마지막 수정일 2020.10.27]
### Feature List
- [x] 이슈 다중 선택 가능
- [x] 전체 선택 가능
    -[x] SelectAll, DeselectAll
- [x] cancel 시 아무 조건 없이 IssueList 화면으로 돌아감

### IssueListEdit화면에 TableView 추가 및 cell구현
![화면 녹화 2020-10-27 위치 오후 6 54 59](https://user-images.githubusercontent.com/33716159/97286260-9fc36880-1886-11eb-9d2e-9152408e18ee.gif)        
xib를 재활용 하고 싶었으나 constraint가 잘 안되서 그냥 storyboard로 구현 -> 추후 시간이 된다면 xib로 구현

### paddedLabel 구현
<img src="https://user-images.githubusercontent.com/33716159/97309240-1b341280-18a5-11eb-87df-dfa9f125e8da.png"  width="40%">

## 5. Issue Detail
### Feature List
- [ ] 이슈 상세 화면 구성
	- [x] 이슈 카드는 상단 고정
	- [x] 댓글들은 table view 이용
	- [x] 댓글은 scroll 가능
		- [ ] 댓글에서 이모티콘 추가 기능은 선택
- [x] ViewController 및 TableViewCell 파일 연결
- [x] Edit 버튼 클릭 시,  `7. Edit Issue` 화면으로 이동

### 화면 구성

- [2020.10.28 초기 화면 구성]
- [2020.11.05 화면 디자인 수정 및 데이터 받아서 적용하기]

<img width="690" alt="스크린샷 2020-11-05 오후 8 31 02" src="https://user-images.githubusercontent.com/28432479/98237574-74d4c500-1fa8-11eb-88a1-8951f1884ddb.png">

- 이슈 내용은 상단 고정
- 아래는 Scroll view에 table view를 추가함
	- 각 셀 간격을 나타내는 효과를 위해 아래에 view 를 하나 더 넣음
	- [x] 코멘트 내용이 들어갈 부분은 TextView 로 구현해두었는데, 글자 수가 길어지는 경우 셀 길이가 길어져야 함
	- [ ] 하단 버튼은 이모티콘 버튼 들어가는 부분
	- [ ] 우측 상단에도 버튼 추가적으로 필요

- [ ] Comment 데이터 받아와서 적용해야함
- [ ] Issue 데이터에 따라 Open/Close Label 디자인 적용하기
- [ ] 하단바 제거하기

### 댓글 길이에 따른 셀 사이즈 지정

- [2020.10.28 코멘트 내용에 따른 셀 크기 지정]
<img width="649" alt="스크린샷 2020-10-28 오후 6 14 52" src="https://user-images.githubusercontent.com/28432479/97531755-3499a380-19f8-11eb-8ebb-dab85f51306d.png">

- TextView 에 내용을 실시간으로 입력하는 것이 아닌 저장된 데이터를 가져오는 방식
- 현재 텍스트 뷰에 있는 내용에 따라 텍스트 뷰의 크기를 측정하고
	- [TextView — sizeThatFits](https://developer.apple.com/documentation/uikit/uiview/1622625-sizethatfits)
- 높이에 해당하는 오토레이아웃 값을 수정하는 방식

```swift
// 현재 텍스트 뷰의 width
let width = commentTextView.frame.width
// sizeThatFits : 가장 적합한 사이즈를 반환
// 해당 폰트에 맞는 사이즈로 계산 됨
let newSize = commentTextView.sizeThatFits(CGSize(width: width, height: .infinity))
// constraints 에 접근하는 것이 불가함
// 따라서 forEach 를 이용해 height 값을 변경해줘야 함
commentTextView.constraints.forEach { (constraint) in
    if constraint.firstAttribute == .height {
        constraint.constant = newSize.height
    }
}
```

**참고.**
- [Swift 4: Easy Trick to Auto Sizing UITextView in Real Time - YouTube](https://www.youtube.com/watch?v=0Jb29c22xu8)
- [iOS UITextView 높이를 동적으로 조절하기](https://baked-corn.tistory.com/83)

### Issue List 로 부터 데이터를 전달받기 위한 Delegate 채택

- [2020.11.05 Issue List 로 부터 데이터 전달 받기]
```swift
protocol SendIssueDataDelegate {
    
    func sendIssueData(issue: Issue)
}

extension IssueDetailViewController: SendIssueDataDelegate {
    
    func sendIssueData(issue: Issue) {
        
        self.issue = issue
    }
}
```

- 발생 문제

: 데이터를 전달 받고 바로 UI 적용 시, 해당 화면 요소가(ex. Label) nil 이라며 error 발생함

-> 데이터를 받아둔 뒤, viewDidLoad() 하는 시점에서 데이터를 넣어주도록 함

## 6. Issue Detail Floating Panel
### Feature List
- [x] Floating Panel 구현 방법 학습
	- [Create Floating Panel Controller in App (Swift 5) - Xcode 11 - YouTube](https://www.youtube.com/watch?v=bmYgQvfkk_w)
- [x] 하단 메뉴 화면 구성
- [ ] 댓글 추가 버튼 클릭  시, 댓글 작성 화면 -> How?
- [ ] 상 하 버튼 클릭 시, 댓글 스크롤 기능
	- [ ] 더이상 댓글이 없는 경우 스크롤 하지 않음
- [ ] 담당자, 레이블, 마일스톤 Edit 버튼 누를 시, 각각 목록 화면 보여주고 선택 가능 -> How? Pop up 형태?
- [ ] close issue 버튼 클릭 시, 이슈 닫기

### 화면 구성
<img width="873" alt="스크린샷 2020-10-29 오후 2 28 08" src="https://user-images.githubusercontent.com/28432479/97529314-fd74c380-19f2-11eb-8bcd-d1c0d47475bf.png">

- Issue Detail 화면을 띄웠을 때, 두번째 이미지가 디폴트 위치
	- [ ] 첫번째 이미지 위치로 변경
- [ ] view 의 코너 radius 설정
- [ ] 하단 바 제거하기

### 특정 ViewController 에 Floating Panel 띄우기
- Floating Panel Pod install 하기
	- `pod 'FloatingPanel'`
	- [GitHub - SCENEE/FloatingPanel: A clean and easy-to-use floating panel UI component for iOS](https://github.com/SCENEE/FloatingPanel#cocoapods)
- 다른 View Controller 와 마찬가지로 View Controller 에 화면 구성 및 UIViewController 연결
- Floating Panel 을 띄우고자 하는 ViewController에서 Floating Panel `import`  및 `FloatingPanelControllerDelegate` 채택
```swift
let attributeFloatingPanel = FloatingPanelController()
attributeFloatingPanel.delegate = self

guard let attributeVC = storyboard?.instantiateViewController(identifier: IssueAttributeFloatingViewController.reuseIdentifier) as? IssueAttributeFloatingViewController
else { return }

attributeFloatingPanel.set(contentViewController: attributeVC)
attributeFloatingPanel.addPanel(toParent: self)
```

## 7. New Issue / Edit Issue
### Feature List
- [x] Show 형태로 보여주기
- [x] 이슈 작성 화면 구성하기
- [x] Cancel 버튼 클릭 시, 화면 닫기
- [x] 새 이슈 작성화면과 수정 화면은 동일 화면 구성
- [ ] 상단 라벨
	- [x] 새 이슈 : `새 이슈` 로 표시
	- [ ] 수정 시 : `#1 이슈` 로 표시
- [ ] 이슈 작성
	- [ ] 세부 내용(코멘트)는 첫 댓글이 됨
	- [x] 여러 줄 입력 가능
	- [x] 마크다운 형태로 작성 가능
	- [x] 미리보기 탭 선택 시, 마크다운 항목을 렌더링 해서 표시
	- [ ] 세부 내용(코멘트) 작성란에서 선택 시, 메뉴 표시
		- [ ] 메뉴에 Insert Photo 항목 표시
		- [ ] 앨범에서 사진 선택하면 서버에 업로드
		- [ ] 저장된 이미지 주소를 마크다운 형식으로 추가
- [ ] 완료 버튼 클릭 시, 작성 사항 저장 후, 화면 닫기


```swift
// TextView에 markdown 렌더링된 AttributedString을 넣으니 그 설정이 남아있어서 아래와 같이 제거함
private func removeAttribute() {
        let font = UIFont.systemFont(ofSize: 17)
        let attributes = [NSAttributedString.Key.font: font]
        let removedAttributeString = NSMutableAttributedString(string: "remove attribute", attributes: attributes)
        issueContentTextView.attributedText = removedAttributeString
    }
```
#### 화면구성
![](https://user-images.githubusercontent.com/33716159/97870890-f7664600-1d56-11eb-9f4c-078d3eab692f.gif")

## 8. Filter
### Feature List
- [x] `3. Issue List` 화면에서 Filter 버튼 선택 시, modal 형태로 보여주기
- [ ] 필터 선택 화면 구성하기
- [ ] 필터 선택 시, 창을 닫으면서 해당 조건만 필터링해서 이슈 리스트 표시
- [ ] 세부 조건 항목을 선택하면 작성자/레이블/마일스톤/담당자 목록 표시 및 선택 기능
	- [ ] 서로 조합할 수 있음
	- [ ] 각각의 목록을 어떻게 표시할 건지?
	- [ ] 선택 시, 선택된 값들은 해당 화면에 보여주지 않는지
- [X] Cancel 버튼 클릭 시, 필터 적용되지 않고 닫기
- [ ] Done 버튼 클릭 시, 모든 조건을 적용하여 필터링

- Static Cell 을 가지는 TableView 는 UITableViewController 를 상속한 객체에서만 동작 가능하기 때문에 아래와 같이 UITableViewController 를 상속한 객체를 Container View 에 embed해서 보여주는 구조를 이용하는 것이 좋다.     
참고: https://fluffy.es/static-table-view/
<img src="https://user-images.githubusercontent.com/33716159/98229370-2837bc80-1f9d-11eb-99d0-1a97c235387a.png" width="40%">

#### 화면구성
<img src="https://user-images.githubusercontent.com/33716159/98216365-519c1c80-1f8c-11eb-9d15-7f8887238bcc.png" width="40%">


## 9. Label
### Feature List
- [x] 두번 째 Tab
- [x] 레이블 화면 구성
	- [x] 레이블 설명은 한 줄 만 표시
- [x] 레이블 목록은 Collection view 사용
- [x] + 버튼 누르면 `10. Add Label`  화면으로 이동
- [x] 해당 레이블 선택 시, `10. Edit Label` 화면으로 이동     
#### 화면구성
<img src="https://user-images.githubusercontent.com/33716159/97655436-6c602400-1aa8-11eb-9094-a3930fc243b4.png"  width="40%">
<img src="https://user-images.githubusercontent.com/33716159/98086748-85127480-1ec2-11eb-8a8d-c362f8c88c0a.gif"  width="40%">

NetworkManger를 통해 구현[2020.11.04]

## 10. Add Label / Edit Label
### Feature List
- [x] pop up 형태로 구성
- [x] 수정 시, 기존 저장 내용 보여주기
- [x] 제목, 설명, 색상 코드 입력 혹은 색상 선택 가능
	- [x] 리프레시 버튼 클릭 시, 랜덤하게 색상 코드와 색상 추천
- [x] 초기화 버튼 클릭 시, 입력한 값 모두 초기화
- [x] 저장 버튼 클릭 시, 입력한 값 저장
- [x] x 버튼 누르면, 조건 없이 화면 닫기

#### 화면구성
<img src="https://user-images.githubusercontent.com/33716159/97655440-6d915100-1aa8-11eb-9c9c-b8b1076e2a6b.png"  width="40%">
<img src="https://user-images.githubusercontent.com/33716159/97772279-f97aaa00-1b88-11eb-83da-519a9b602ae7.png"  width="40%">          

~~컬러픽커 실행시 UIColorPickerView에서 일부 오류가 있음 -> memory leak가 있으므로 추후 다른 라이브러리로 수정~~     
컬러픽커 제거 및 랜덤 색상 선택 [2020.10.31]

## 11. MileStone
### Feature List
- [x] 세번째 Tab
- [x] 마일스톤 화면 구성
	- [x] 마일스톤 이름, 완료일, 진행율, 열린 이슈 및 닫힌 이슈 개수 표시
	- [x] 마일스톤 설명은 한 줄만 표시
- [x] 마일스톤 목록은 Collection view 사용
- [x] + 버튼 누르면 `12. Add MileStone` 화면으로 이동
- [x] 해당 마일스톤 선택 시, `12. Edit MileStone` 화면으로 이동
#### 화면구성
<img src="https://user-images.githubusercontent.com/33716159/97656417-c95cd980-1aaa-11eb-8fff-043e42b20083.png"  width="40%"> 
![]("https://user-images.githubusercontent.com/33716159/98086753-86dc3800-1ec2-11eb-9464-8d5a3ba97fc0.gif")

NetworkManager를 통해 구현 [2020.11.04]

## 12. Add MileStone / Edit MileStone
### Feature List
- [x] pop up 형태로 구성
- [x] 수정 시, 기존 저장 내용 보여주기
- [x] 화면 구성
	- [x] 제목
	- [x] 완료 날짜 (선택 사항. 안 넣어도 돼야 함)
		- [x] yyyy-mm-dd 형식에 맞는 문자열인지 판단
		- [x] 형식에 맞지 않는 경우 “완료날짜” 라벨을 빨간색으로 표시
	- [x] 설명 (선택 사항. 안 넣어도 돼야 함)
	- [x] 초기화 버튼 누르면 입력한 값 모두 초기화
	- [x] 저장 버튼 투르면 입력한 값 저장
	- [x] x 버튼 누르면, 조건 없이 화면 닫기
```swift
    @IBAction func saveButtonDidTouch(_ sender: Any) {
        guard let title = titleTextField.text,
              let dueDate = dueDateTextField.text,
              let content = contentTextField.text else { return }
        //날짜 validation 확인해서 저장
        if !dueDate.isDate() {
            print("날짜가 올바르지 않습니다.") //toast같은걸 써서 표시?
            return
        }
        
        if isNew {
            newMilestoneSave(milestone: Milestone(title: title, dueDate: dueDate, content: content))
        } else {
            milestone?.title = title
            milestone?.dueDate = dueDate
            milestone?.content = content
            if let milestone = milestone {
                editMilesoneSave(milestone: milestone)
            }
        }
        dismiss(animated: true, completion: nil)
    }
```

#### 화면 구성
<img src="https://user-images.githubusercontent.com/33716159/97656422-c9f57000-1aaa-11eb-90ab-6ee2a97f16a7.png"  width="40%"> 

## 13. Setting
## 14. 도전기능

