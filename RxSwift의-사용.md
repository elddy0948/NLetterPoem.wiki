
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


Hello