## RxSwift Traits를 활용한 리팩토링
* 현재 commit() 메서드를 보면 `Observable<Void>` 의 형식으로 리턴해주고 있다. 하지만 실제로 이벤트는 completed인지, error가 발생했는지만 확인하면 된다.
```swift
  func commit() -> Observable<Void> {
    return Observable.create({ observer in
      self.base.commit(completion: { error in
        guard let error = error else {
          observer.onNext(())
          observer.onCompleted()
          return
        }
        observer.onError(error)
      })
      return Disposables.create { }
    })
  }
```
그러므로 Traits중 하나인 Completable을 활용하여 리팩토링 해주었다.
```swift
  func commit() -> Completable {
    return Completable.create(subscribe: { completable in
      self.base.commit(completion: { error in
        guard let error = error else {
          completable(.completed)
          return
        }
        completable(.error(error))
      })
      return Disposables.create { }
    })
  }
```
* 이외에도 DocumentReference+Rx,Networking의 CRUD 메서드들 역시 Single, Completable을 적절하게 활용하여 Refactoring 진행

* updateLikeCount, deletePoemFromUserAndPoemDB 메서드 재구현
```swift
  func updateLikeCount(_ id: String,
                       author: String,
                       isIncrease: Bool
  ) -> Completable {
   //...
  }

  func deletePoemFromUserAndPoemDB(
    poemID: String,
    userEmail: String
  ) -> Completable { 
   //...
  }
```
둘 다 Completable을 사용하여 Complete, Error의 여부만 확인하도록 구현

## PoemDatabaseManager.swift (Completion handler를 사용했었던 코드들)을 RxSwift를 활용하는 방식으로 변경
* CreateTopicViewController.swift 와 CreatePoemViewController.swift 의 로직들을 변경