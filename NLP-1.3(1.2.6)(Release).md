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


* 이번 업데이트에서는 최근에 배운 Subject를 적극적으로 활용해보려고 노력
예를들어 현재 PoemListViewModel같은 경우 BehaviorSubject를 활용하여 fetchPoems(_:) 메서드를 호출할 시 poemListSubject에 event를 주는 형식으로 구현
```swift
final class PoemListViewModel {

  var poemListSubject: BehaviorSubject<[PoemViewModel]>

  //...

  func fetchPoems(
    _ date: Date) {
      let stringDate = date.toYearMonthDay()
      
      service
        .fetchPoems(query: (
          "createdAt", stringDate
        ))
        .map({ results in
          results.map({ poem in
            return PoemViewModel(poem)
          })
        })
        .subscribe(onNext: { [weak self] poemViewModels in
          guard let self = self else { return }
          self.poemListSubject.onNext(poemViewModels)
        }
  //...
}

```
* ViewModel들의 재구성
기존에 중복되는 ViewModel 들을 재구성
PoemListViewModel : 여러개의 Poem의 ViewModel
PoemViewModel : Poem 한개의 ViewModel
TopicViewModel : 추천 주제를 담은 ViewModel
UserViewModel : 유저들의 정보를 담은 ViewModel
CurrentUserViewModel : 현재 유저의 ViewModel

* CombineLatest를 활용하여 '오늘의 시' 화면 업데이트
```swift
combineObservable = Observable
  .combineLatest(
    topicViewModel.fetchTopic(Date()),
    poemListViewModel.poemListSubject)
```

topicViewModel의 fetchTopic(_ date: Date)메서드를 통해서 받아오는 Observable과 PoemListViewModel의 Subject를 combineLatest를 활용하여 합쳤다.

```swift
combineObservable
  .subscribe(on: globalScheduler)
  .observe(on: MainScheduler.instance)
  .subscribe(
    onNext: { [weak self] (topicViewModel, poemViewModels) in
      guard let self = self else { return }
      self.updateTableView(
        topic: topicViewModel.topicDescription,
        poemViewModels: poemViewModels
      )
      self.checkRefreshControlEnd()
    },
```
이후 이를 subscribe하여 받아온 topicViewModel과 poemViewModels를 활용하여 TableView를 업데이트 해주었다.