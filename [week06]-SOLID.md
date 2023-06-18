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
- 객체지향 프로그래밍 및 설계의 다섯가지 기본 원칙

#### **S**(SRP): 단일 책임 원칙 (Single responsibility principle)
- 소프트웨어 요소(타입, 모듈, 함수 등)는 응집도 있는 하나의 책임을 갖는다. 타입을 변경하야하는 이유는 단지 응집도여야한다.
#### **O**(OCP): 개방-폐쇄 원칙 (Open/Closed principle)
- 소프트웨어 요소는 확장 가능하도록 열려있고, 변경에는 닫혀있어야한다. 새 기능을 추가할 때 변경하지말고 새 타입이나 함수를 만들어라.
#### **L**(LSP): 리스코프 치환 원칙 (Lskov substitution principle)
- 서브타입은 기본타입으로 대체가능해야한다. 자식 클래스는 부모클래스의 동작(의미)를 바꾸지 않는다.
** LSP는 실질적으로 잘 지켜지지 못한다. 현실과 개발에서의 추상화 방법이 반대이기 때문이다.
#### **I**(ISP): 인터페이스 분리 원칙 (Interface segregation principle)
- 클라이언트 객체는 사용하지 않는 메소드에 의존하면 안된다.
- 예시: UIKit의 TableView
#### **D**(DIP): 의존관계 역전 원칙 (Dependency inversion principle)
- 프로그래머는 추상화에 의존해야지, 구체화에 의존하면 안된다. 
- 상위레벨 모듈은 하위레벨 모듈에 의존하면 안된다. 둘 다 추상화된 인터페이스(프로토콜, 추상클래스 등)에 의존해야한다.
- 예시: delegate pattern
- 의존성 주입은 이 원칙을 따르는 방법 중 하나다
  - 의존성 주입: 객체를 필요로하는 클래스 내에서 직접 객체를 생성하는 것은 클래스를 특정 객체에 커밋하는 것이고 이후에 클래스로부터 독립적으로(클래스의 수정 없이) 인스턴스의 생성을 변경하는 것이 불가능하기 때문에 유연하지 못하다. 이는 다른 객체를 필요로하는 경우 클래스를 재사용할 수 없게하며, 실제 객체를 모의 객체로 대체할 수 없기 때문에 클래스를 테스트하기 힘들게한다. 

### ✅ 실험 1
#### Mary
1️⃣ 기존에는 ContactBook 타입에서 메뉴 출력 및 사용자 입력, 입력 유효성 검사 등 모든 기능을 해주었습니다.
이는 SRP 원칙에 어긋난다고 생각하여 하나의 책임만 가질 수 있도록 분리하였습니다.
<details>
<summary>기능 분리 예시(ContactParser)</summary>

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

- 기존 구조 <br/>

```
.
└── ios-career-9_refactoring
    ├── ContactBook.swift
    └── main.swift
```
</br>
- 수정 구조

```
.
└── ios-career-9_refactoring
    ├── Contact.swift
    ├── ContactBook.swift
    ├── ContactBookError.swift
    ├── ContactBookManager.swift
    ├── ContactBookable.swift
    ├── ContactParser.swift
    └── main.swift
```
</div>
</details>
2️⃣ DIP 원칙을 지키기 위해 ContactkBookManager에서 ContackBook 인스턴스를 생성하는 것 대신 ContactBookable 프로토콜을 준수하는 프로퍼티를 생성하였습니다. 이렇게 하면 ContackBook과 ContackBookManager가 직접 의존하지 않고 추상화 시킨 객체인 ContackBookable 프로토콜에 의존하게 됩니다.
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