# NLP 1.2.5 (진행중....)

## [Refactor🛠]
* 곳곳에서 `navigationController.navigationBar.tintColor = .label` 해주던 부분을 `SceneDelegate.swift` 에서 `UINavigationBar.appearance().tintColor = .label` 로 한꺼번에 처리할 수 있도록 수정
* Completion Handler DispatchQueue 수정 
```swift
//TodayViewController+Firebase.swift
DispatchQueue.global(qos: .utility).async {
      ToopicDatabaseManager.shared.read(date: Date()) { [weak self] result in
        defer { self?.dispatchGroup.leave() }
```
기존의 네트워크 요청 시 요청은 global 큐에서 진행하였지만, 응답을 받고 Completion Handler를 받는 부분은 따로 설정해주지 않아 Main Thread에서 값을 받아 설정하는 부분을 발견하고 이를 수정
```swift
  func read(date: Date, completed: @escaping (Result<String, TopicFirestoreError>) -> Void) {
    //...
    reference.document(stringDate).getDocument { document, error in
     //...
      DispatchQueue.global(qos: .utility).async {
            completed(.success(data.topic))
    //...
```
이렇게 global 큐에서 값을 받아오고 이후 원하는 값들을 모두 global 큐에서 받으면
```swift
    dispatchGroup.notify(queue: .main, execute: { [weak self] in
      guard let self = self else { return }
      self.updateTableViewContents()
```
Main 큐에서 UI를 업데이트 해주었다.