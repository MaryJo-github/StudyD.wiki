# 📖 SOLID

Week06 에서는 SOLID 원칙을 준수하도록 기존에 작성했던 코드를 리팩토링 해봤습니다. 스터디가 끝난 후, 팀원들과 같이 스터디내용을 정리했고, 각자 느낀 점을 작성했습니다.

<br/>

## ⏳ Time Table

09:00 ~ 10:00 - 👨‍🔬실험 1: SOLID 원칙을 준수하도록 코드 리팩토링

10:00 ~ 11:30 - 👨‍🔬실험 2: 각자의 코드 발표 및 상호 리뷰

11:30 ~ 12:00 - SOLID 원칙 개념 정리

<br/>

## 🗒️ 배운 점

### ✅ SOLID 원칙
- 

### ✅ 실험 1
#### Mary
1. 기존에는 ContactBook 타입에서 메뉴 출력 및 사용자 입력, 입력 유효성 검사 등 모든 기능을 해주었습니다.
이는 SRP 원칙에 어긋난다고 생각하여 하나의 책임만 가질 수 있도록 분리하였습니다.
<details>
<summary>기능 분리 예시(ContactParser)</summary>
<div markdown="1">
``` swift
enum ContactParser {
    static func parse(from input: String) throws -> Contact {
        let contactArray = input.components(separatedBy: " ")
            .joined()
            .components(separatedBy: "/")
        
        guard contactArray.count == 3 else { throw ContactBookError.invalidInput }
        guard isValidAge(contactArray[1]) else { throw ContactBookError.invalidAge }
        guard isValidNumber(contactArray[2]) else { throw ContactBookError.invalidNumber }
        
        return Contact(name: contactArray[0], age: contactArray[1], number: contactArray[2])
    }
    
    private static func isValidAge(_ age: String) -> Bool {
        guard let _ = Int(age), age.count <= 3 else {
            return false
        }
        return true
    }
    
    private static func isValidNumber(_ number: String) -> Bool {
        let onlyNumber = number.components(separatedBy: "-").joined()
        
        guard onlyNumber.count >= 9, number.count - onlyNumber.count == 2 else {
            return false
        }
        return true
    }
}
```
</div>
</details>
<details>
<summary>코드 구조 변경</summary>
<div markdown="1">
- 기존 구조 <br/>
. <br/>
└── ios-career-9_refactoring <br/>
    ├── ContactBook.swift <br/>
    └── main.swift <br/>
</br>
- 수정 구조 <br/>
. <br/>
└── ios-career-9_refactoring <br/>
    ├── Contact.swift <br/>
    ├── ContactBook.swift <br/>
    ├── ContactBookError.swift <br/>
    ├── ContactBookManager.swift <br/>
    ├── ContactBookable.swift <br/>
    ├── ContactParser.swift <br/>
    └── main.swift <br/>
</div>
</details>
2. DIP 원칙을 지키기 위해 ContactkBookManager에서 ContackBook 인스턴스를 생성하는 것 대신 ContactBookable 프로토콜을 준수하는 프로퍼티를 생성하였습니다. 이렇게 하면 ContackBook과 ContackBookManager가 직접 의존하지 않고 추상화 시킨 객체인 ContackBookable 프로토콜에 의존하게 됩니다.
<details>
<summary>ContactBookable 프로토콜 생성 및 의존성 주입</summary>
<div markdown="1">
``` swift
protocol ContactBookable {
    var contactList: [Contact] { get }
    mutating func add(_ contact: Contact)
}

struct ContactBookManager {
    var contactBook: ContactBookable
    
    init(contactBook: ContactBookable) {
        self.contactBook = contactBook
    }
    ...
}
```

</div>
</details>



#### ✅ 참고 링크

<br/>

## 💭 느낀 점

### Mary 🐿️
- 

### Karen 🦦
- 

### Kyungmin 🐼
- 