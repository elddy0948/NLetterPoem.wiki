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

* 위의 재구성을 활용하여 우선적으로 TodayViewController에 적용하여 현재 Topic을 보여주는 부분에서 생기는 에러를 해결할 예정
