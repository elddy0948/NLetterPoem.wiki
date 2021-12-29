# 진행중인 부분!
* FirestoreService protocol을 중심으로 RxSwift를 활용하여 네트워크 요청 재구성
```swift
protocol FirestoreService: AnyObject {
  associatedtype ResultType
  
  var database: Firestore { get set }
  var reference: CollectionReference { get set }
  
  //CRUD
  func create<T: Encodable>(_ object: T) -> Observable<Void>
  func read(_ id: String) -> Observable<ResultType>
  func update<T: Encodable>(_ object: T) -> Observable<Void>
  func delete(_ id: String) -> Observable<Void>
}
```
FirestorePoemService (진행중)
FirestoreUserService
FirestoreTopicService

* 기존에 Firebase extension을 Firestore+Rx.swift파일에 몰아서 구현하였는데 이를 각각 Query+Rx.swift, DocumentReference+Rx.swift, WriteBatch+Rx.swift로 나누어 구현


* 위의 재구성을 활용하여 우선적으로 TodayViewController에 적용하여 현재 Topic을 보여주는 부분에서 생기는 에러를 해결할 예정

* ViewModel들의 재구성
기존에 중복되는 ViewModel 들을 재구성
PoemListViewModel : 여러개의 Poem의 ViewModel
PoemViewModel : Poem 한개의 ViewModel
TopicViewModel : 추천 주제를 담은 ViewModel
UserViewModel : 유저들의 정보를 담은 ViewModel
CurrentUserViewModel : 현재 유저의 ViewModel

* ViewModel 재구성을 통한 리팩토링 진행
