# 프로젝트 관리 앱 PR

안녕하세요 제이크 
Step3가 많이 늦어졌네요!
시간이 늦어져서 일단 최소 요구사항을 기준으로 제출 후 리팩토링 해보겠습니다!

## 📌 배경
- 프로젝트를 관리 할 수 있는 앱 구현
## 📌 작업 내용
- 네트워크를 통해 데이터를 관리 할 수 있는 FirebaseManager 구현
- FirebaseManager를 객체로 사용해 ProjectRepository 프로토콜을 채택한 firebaseRepository 구현
- 로컬영역을 통해 데이터를 관리 할 수 있는 CoreDataManager 구현
- CoreDataManager를 객체로 사용해 ProjectRepository 프로토콜을 채택한 CoreDataRepository 구현
- Network 연결상태를 감시하는 NetworkObserver 클래스 구현
- History 기능 구현을 위한 HistoryTableViewController 구현
### 화면구성
||
|:---:|
|로컬 캐시와 네트워크 저장소 동기화 ||
| <img src = "https://i.imgur.com/L96uSo4.gif" width="800" height="500">|
|네트워크 연결 종료 및 재 연결 시||
| <img src = "https://i.imgur.com/ivG6otZ.gif" width="800" height="500">|
|히스토리 내역 ||
| <img src = "https://i.imgur.com/yzYqrP3.gif" width="800" height="500">|
## 📌 테스트 방법
- 아이패드 시뮬레이터를 사용하여 테스트합니다.
## 📌 리뷰 노트
### 📍 느낀 점
#### 🔗 Clean Arcitecture
- 이번에 여러가지 DB를 활용해보면서 Protocol로 추상화 하고 갈아끼우는 형식으로 사용해보니 확실히 테스트에 용이하고 각각 분리가 되서 수정해야 하는 소스의 양이 적었습니다.
- 아쉬운 점은 Completion Handler를 처음부터 적용해서 사용했어야 함을 늦게 깨달아서 이 부분이 많이 아쉬웠습니다. 네트워크를 사용해야 하기 때문에 Completion이나 Bindindg을 통해 데이터의 변화를 적용시켜야 했는데 이 부분을 미리 적용했다면 수정에 더 용이했을 것 같다고 생각 했습니다. 
### 📍 고민했던 점
#### 🔗 Local DB와 Remote DB를 어떻게 사용할 지
- 처음에는 Local DB를 기본 DB로 사용하고 Remote DB는 동기화만 해주려고 생각을 했습니다. 하지만, Remote DB에 계속 동기화 해줘야 하기 때문에 데이터를 실시간으로 읽어오지도 않는데 괜히 네트워크 자원이 낭비되는게 아닌가 라는 생각이 들었습니다.
- 고민을 하다가 firebase에서 자동으로 로컬 캐시를 지원 하는 걸 알 수 있었습니다. 그래서 CoreData를 사용하지 않고 Firebase의 로컬 캐시 기능을 사용하는 방법으로 구현했습니다.
### 📍 해결하지 못 한 점
#### 🔗 Network 연결을 끊은 상태에서 경고창이 나타난 후 재연결 시 경고창이 또 나타나는 문제
```swift
if path.status == .unsatisfied {
                DispatchQueue.main.async {
                    self?.showNetworkUnsatisfiedAlert()
                }
            }
```
- 위와 같이 '.unsatisfied' 상태일때 경고창을 실행하도록 했지만 네트워크를 다시 연결한 시점에서 경고창이 한번 더 실행되는 문제가 있었습니다.
- 아직까지는 정확한 원인을 확인하지 못 했습니다..