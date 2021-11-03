# NLP 1.2

### 1.2.1 Update ✅
* 인기있는 N행시를 확일할 수 있는 기능 추가 (30개 정도?) ✅
* 주제 검색 기능 ✅

## TODO


## RxSwift의 활용
FirebaseAuth 와 FirebaseFirestore 중 유저 Database에 대한 부분에 대해서만 RxSwift를 적용해 보았다. 
아래는 Auth의 기능인 StateChangeListener를 활용하여 Observable<User>를 반환해주는 메서드를 작성
```swift
//Auth+Rx.swift
extension Reactive where Base: Auth {
  public func configureStateChangeListener() -> Observable<User> {
    return Observable.create({ observer in
      let handler = self.base.addStateDidChangeListener { auth, user in
        if let user = user {
          observer.onNext(user)
        } else {
          observer.onError(AuthError.userMissing)
        }
      }
      return Disposables.create {
        self.base.removeStateDidChangeListener(handler)
      }
    })
  }
}
```

```swift
func createAuthStateChangeHandler() -> Observable<User> {
  Auth.auth().rx.configureStateChangeListener()
}
```

User의 정보를 들고오기 위한 메서드 구현
```swift
extension Reactive where Base: DocumentReference {
  public func getDocument() -> Observable<DocumentSnapshot> {
    return Observable.create({ observer in
      self.base.getDocument { documentSnapshot, error in
        if let error = error {
          observer.onError(error)
        } else if let documentSnapshot = documentSnapshot,
                  documentSnapshot.exists {
          observer.onNext(documentSnapshot)
          observer.onCompleted()
        } else {
          observer.onError(DocumentError.documentNotFound)
        }
      }
      return Disposables.create { }
    })
  }
}
```

```swift
func fetchUserInfo(with email: String) -> Observable<NLPUser?> {
  userDatabaseReference.document(email).rx.getDocument()
    .map({ snapshot in
      try snapshot.data(as: NLPUser.self)
    })
    .catchAndReturn(nil)
}
```

## 인기 있는 N행시 목록을 보여주기
오늘의 시 뿐만 아닌 Hot한 N행시를 함께 보여주기 위해 HomeViewController의 수정이 필요했다. 
HomeViewController
|
 --TodayViewController
|
 --HotViewController
이런 방식으로 HomeViewController 의 내부에 ContainerView를 두고 여기에 TodayViewController 와 HotViewController를 addChild, remove를 하며 구현 하였다. 

```swift
//오늘의 시를 눌렀을 때
if containerViewController.children.first == viewControllers[0] { return }
  containerViewController.add(viewControllers[0])
  animateTransition(fromViewController: viewControllers[1],
                    toViewController: viewControllers[0]) { isTransitionDone in
    if isTransitionDone { self.viewControllers[1].remove() }
}
```
```swift
//Hot을 눌렀을 때
if containerViewController.children.first == viewControllers[1] { return }
  containerViewController.add(viewControllers[1])
  animateTransition(fromViewController: viewControllers[0],
                    toViewController: viewControllers[1]) { isTransitionDone in
    if isTransitionDone { self.viewControllers[0].remove() }
}
```

전환시 멋진 애니메이션을 주고 싶어 frame의 변화를 통해 애니메이션 구현
```swift
  private func animateTransition(fromViewController: UIViewController,
                                 toViewController: UIViewController,
                                 completion: @escaping ((Bool) -> Void)) {
    guard let fromView = fromViewController.view,
          let fromIndex = getIndex(forViewController: fromViewController),
          let toView = toViewController.view,
          let toIndex = getIndex(forViewController: toViewController) else {
      return
    }
    
    let frame = fromView.frame
    var fromFrameEnd = frame
    var toFrameStart = frame
    fromFrameEnd.origin.x = toIndex > fromIndex ? frame.origin.x - frame.width : frame.origin.x + frame.width
    toFrameStart.origin.x = toIndex > fromIndex ? frame.origin.x + frame.width : frame.origin.x - frame.width
    
    UIView.animate(withDuration: 0.5) {
      fromView.frame = fromFrameEnd
      toView.frame = frame
    } completion: { success in
      completion(success)
    }
  }
```

## 검색 기능 구현
RxSwift를 활용하여 검색 기능을 구현했다.

search 라는 BehaviorSubject를 생성하여
```swift
private let search = BehaviorSubject(value: "")
```
Configure
```swift
  private func configureSearchBehaviorSubject() {
    search
      .filter { $0.count >= 1 }
      .throttle(.milliseconds(300), scheduler: MainScheduler.instance)
      .distinctUntilChanged()
      .flatMapLatest({ [weak self] query -> Observable<[NLPPoem]> in
        guard let self = self else { return .empty() }
        return self.searchViewModel.search(topic: query)
          .catchAndReturn([])
      })
      .observe(on: MainScheduler.instance)
      .subscribe(onNext: { [weak self] poems in
        self?.resultPoems = poems
      })
      .disposed(by: disposeBag)
  }
```

search에 이벤트는 extension을 통해 전달해주었다.
```swift
extension SearchViewController: UISearchResultsUpdating {
  func updateSearchResults(for searchController: UISearchController) {
    search.onNext(searchController.searchBar.text ?? "")
  }
}
```

## Refactor
기존에 모두 MainScheduler에서 돌아가던 코드들을 SerialDispatchQueueScheduler를 활용하여 리팩토링
```swift
homeViewModel?.createAuthStateChangeHandler()
  .subscribe(on: SerialDispatchQueueScheduler(qos: .userInitiated))
```
```swift
homeViewModel?.fetchUserInfo(with: email)
  .subscribe(on: SerialDispatchQueueScheduler(qos: .utility))
```

```swift
viewModel.fetchHotPoems()
  .subscribe(on: SerialDispatchQueueScheduler(qos: .utility))
```

## 1.2.2 DataSource의 분리.
기존에 '오늘의 시'를 보여주던 TodayViewController에서 extension으로 UITableViewDataSource를 구현해주고 있었는데, TodayTableViewDataSource를 따로 생성하여 
```swift
final class TodayTableViewDataSource: NSObject, UITableViewDataSource {
  //...
}
```

```swift
tableview.dataSource = todayTableViewDataSource 
```
이런 형식으로 변경시켜주었다.

## 1.2.2 CombineLatest를 활용한 User Profile Header정보와 Poem정보를 가져오는 2가지 네트워크 요청을 합치기
UserProfile View의 Header와 CollectionView에 필요한 네트워크 요청이 2가지가 나누어져있었다. 이를 combineLatest()를 활용하여 두가지 요청을 합쳐 한번에 업데이트 해주게 구현
```swift
  Observable
      .combineLatest(userProfileService.fetchUser(with: email),
                     userProfileService.fetchPoems(with: email)) { userResults, poemsResult in
        switch userResults {
        case .success(let userViewModel):
          self.userViewModel = userViewModel
        case .failure(let error):
          print(error.message)
        }
        
        switch poemsResult {
        case .success(let poemsViewModel):
          self.poemsViewModel = poemsViewModel
        case .failure(let error):
          print(error.message)
        }
      }.subscribe({ _ in
        self.userProfileCollectionView?.reloadSections(IndexSet(integer: 0))
      }).disposed(by: bag)

```
