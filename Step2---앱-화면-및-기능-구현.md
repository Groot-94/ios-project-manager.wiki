## 📌 배경
- 프로젝트를 관리 할 수 있는 앱 구현
## 📌 작업 내용
- Project를 관리하는 Model 구현 (CRUD)
- Project를 List로 보여주기 위한 TableView 구현
- Project를 생성 및 수정화면 구현
- Model의 Project CRUD를 뷰와 연결
- Data에 맞춰 뷰 상세 화면 구현
### 📍 화면구성
||
|:---:|
|프로젝트 추가 화면||
| <img src = "https://i.imgur.com/IHQMv8X.gif" width="800" height="500">|
|프로젝트 상태 이동 화면||
| <img src = "https://i.imgur.com/i74yEzg.gif" width="800" height="500">|
|프로젝트 편집 화면||
| <img src = "https://i.imgur.com/Ay55tR5.gif" width="800" height="500">|
|프로젝트 삭제 화면||
| <img src = "https://i.imgur.com/iUfo9mg.gif" width="800" height="500">|
## 📌 테스트 방법
- 아이패드 시뮬레이터를 사용하여 테스트합니다.
## 📌 리뷰 노트
### 📍 느낀 점
#### 🔗 MVC 패턴을 적용하여 구현하면서 느낀 점
- 저는 이번 프로젝트에서 함수는 최대 15줄, 파일은 최대 250줄을 지키려고 했으나 MVC 패턴을 적용하면서 viewController에서 굉장히 많은 일을 처리하고 있어 controller의 길이를 250줄 이하로 지키지 못 했습니다.
- tableView의 reloadData를 여러군데에서 호출하게되는 중복코드가 많았습니다.
- 기능을 분리하는 부분에서 controller의 많은 함수들이 서로 의존하고 있어서 리팩토링에 어려움이 많았습니다.
### 📍 고민했던 점
#### 🔗 비동기 처리를 어디서 사용해야 할 지.
- 이번 스텝은 어떤 부분에서 비동기 처리를 사용해야 하는지 감이 오지 않았습니다. 현재는 CoreData나 Firebase를 사용하지 않기 때문에 비동기 처리가 필요가 없다고 생각했습니다.