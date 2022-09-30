# Trouble Shooting
## 🔗 Singleton pattern 지양하고 여러 ViewController에서 Data 처리를 어떻게 할 지.
- 아래와 같은 이유로 가능하면 Singleton pattern을 사용하지 않기 위해서 고민을 했습니다.
    1. Singleton pattern을 사용해 클래스간 결합도가 높아지게 되면, 유지보수가 힘들고 테스트도 원활하게 진행할 수 없는 문제점이 발생한다.
    2. 멀티 스레드 환경에서 동기화 처리를 하지 않았을 때, 인스턴스가 2개가 생성되는 문제도 발생할 수 있습니다.
- UpdateViewController를 분리하면서 Data 처리를 어떻게 할 지 고민을 하다 Delegate pattern을 사용해서 처리하였습니다.
## 🔗 TextView 클릭 시 나타나는 경고메세지.
- TextView를 클릭 시 아래와 같은 경고가 나타났습니다.
![](https://i.imgur.com/TriXZCY.png)

![](https://i.imgur.com/FfQPwvq.png)
- 이 문제를 해결하기 위해 WTF에 메세지를 입력해봤으나 이해할 수 없어서 `TUISystemInputAssistantView` 키워드 검색을 통해 StackOverFlow에서 관련 문제에 대해 찾았습니다.

`The layout constraint error message has nothing to do with your layout.
It's an internal issue (could be considered a bug) with the Input Assistant View - the auto-complete options shown above the keyboard.`

- 자동완성 뷰 내부에서 생기는 문제라는 글을 보고 텍스트 뷰에 **textView.autocorrectionType = .no** 옵션을 추가하여 경고창이 뜨지 않도록 했습니다.

[참고사이트](https://stackoverflow.com/questions/61687035/swift-textfields-always-show-layout-constraint-error)
## 🔗 Network 연결을 끊은 상태에서 경고창이 나타난 후 재연결 시 경고창이 또 나타나는 문제.
```swift
if path.status == .unsatisfied {
                DispatchQueue.main.async {
                    self?.showNetworkUnsatisfiedAlert()
                }
            }
```
- 위와 같이 '.unsatisfied' 상태일때 경고창을 실행하도록 했지만 네트워크를 다시 연결한 시점에서 경고창이 한번 더 실행되는 문제가 있었습니다.
- 아직까지는 정확한 원인을 확인하지 못 했습니다..