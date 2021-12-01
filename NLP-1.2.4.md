# NLP 1.2.4 ✅

## [Refactor🛠]

* MyPage 구조 변경

![MyPageArchitecture-before](https://user-images.githubusercontent.com/40102795/141683261-0731d479-e233-4451-99db-23c278f04604.png)

기존의 구조에서는 MyPageViewController라는 이름으로 내부에서 MyPage를 보여주어야 하는지 확인하는 과정과 다른 유저의 UserProfile 을 보여주어야 하는지를 구분하는 로직이 존재하여 코드가 깔끔하지 않고 난잡하였다. 그렇기에 조금 분리하여 우선 정리를 하여 깔끔하게 구조를 변경해보았다.

![UserProfileArchitecture-after](https://user-images.githubusercontent.com/40102795/141683264-489ce70f-b188-41c1-902e-60ba7658c7ee.png)

여기서 더 개선하는 방법에 대해서는 더 공부를 하고 나서 개선을 해보아야 할 것 같다.

* 유저의 Profile을 읽어올 때 Data Loading중이라는 것을 유저에게 알려주기 위해 UIActivityIndicator를 활용하여 Data를 읽어오는 중이라는 것을 알려주었다.

* 유저 Profile에 관련한 Networking 로직 점검

* EditProfileViewController 정보 변경 이후 MyPageViewController를 업데이트 할 수 있게 구현
```swift
//EditProfileViewController.swift
case .success(let poem):
  self.showAlert(title: "✅", message: "업데이트 완료!") { _ in
   self.delegate?.createPoemViewController(self, didTapDone: poem)
   self.dismiss(animated: true, completion: nil)
  }
```
EditProfileViewController에서 유저의 정보를 업데이트 하여 성공하고 난 후, `self.delegate?.createPoemViewController(self, didTapDone: poem)` 를 통하여 
MyPageViewController에게 업데이트가 완료되었음을 알려주고,
```swift
//MyPageViewController.swift
extension MyPageViewController: EditProfileViewControllerDelegate {
  func editProfileViewController(_ viewController: EditProfileViewController,
                                 didFinishEditing user: NLPUser?) {
    fetchUserProfile()
  }
}
```
MyPageViewController는 `fetchUserProfile()`메서드를 호출하여 프로필 수정이 끝났을 때 프로필 정보를 Reload시켜주었다.

* PoemDetailViewController의 불필요한 Network 호출 정리