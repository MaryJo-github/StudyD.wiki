# 📖 TableView

Week08 에서는 TableView의 Section과 Row의 개념을 이해하고, TableView와 Custom Cell을 생성하여 원하는 정보를 표현해보았습니다. 스터디가 끝난 후, 팀원들과 같이 스터디내용을 정리했고, 각자 느낀 점을 작성했습니다.

<br/>

## ⏳ Time Table

09:00 ~ 10:00 - 👨‍🔬실험 1: tableView과 CustomCell 만들기

10:00 ~ 10:40 - 👨‍🔬실험 1에 대한 논의

10:40 ~ 11:40 - 👨‍🔬실험 2: 원하는 정보를 Section에 맞게 tableView에 표시하기

11:40 ~ 12:20 - 👨‍🔬실험 2에 대한 논의

<br/>

## 🗒️ 배운 점

### ✅ TableView
#### 1️⃣ 정의
- 사용자 정의 가능한 행으로 구성된 단일 열에 데이터를 표시
- 테이블 뷰는 세로로 스크롤되는 내용을 단일 열로 표시하며, 행과 섹션으로 나뉘어 있음
- 각 행은 앱과 관련된 단일 정보를 표시하고, 섹션을 사용하여 관련된 행을 그룹화할 수 있음
#### 2️⃣ 구성
- 셀 (Cells) : 셀은 컨텐츠의 시각적인 표현을 제공하고, UIKit에서 제공하는 기본 셀을 사용하거나 앱의 요구에 맞게 사용자 정의 셀을 정의할 수 있음
- 테이블 뷰 컨트롤러 (Table view controller) : 일반적으로 UITableViewController 객체를 사용하여 테이블 뷰를 관리함. 다른 뷰 컨트롤러도 사용할 수 있지만, 일부 테이블 관련 기능을 사용하려면 테이블 뷰 컨트롤러가 필요함
- 데이터 소스 객체 (Data source object) : 이 객체는 UITableViewDataSource 프로토콜을 채택하고 테이블에 대한 데이터를 제공
- 델리게이트 객체 (Delegate object) : 이 객체는 UITableViewDelegate 프로토콜을 채택하고 사용자의 테이블 내용과의 상호작용을 관리
#### 📌 UITableViewDataSource 
- 테이블 뷰는 데이터 자체를 관리하지 않고 데이터의 표시만을 담당
- 데이터를 관리하기 위해 테이블에 데이터 소스 객체를 필수적으로 제공해야 함
>#### 필수 구현 메서드
>- `numberOfRowsInSection` : 해당 섹션의 표시할 행의 수를 반환하는 메서드
>- `cellForRowAt indexPath -> UITableViewCell` : 지정 인덱스 경로에 대한 해의 셀을 반환하는 메서드
- `numberOfSections` : 테이블뷰의 섹션의 갯수를 반환하는 메서드
- `titleForHeaderInSection section` : 테이블뷰 각 섹션의 헤더 타이틀을 반환하는 메서드

#### 📌 UITableViewDelegate
- 테이블 뷰에서 선택을 관리하고 섹션 헤더 및 푸터를 구성하며 셀을 삭제하고 재정렬하며 기타 작업을 수행하기 위한 메서드들로 이루어진 프로토콜 
- UITableView에서 발생하는 이벤트에 대한 응답을 처리
- 테이블 뷰의 동작을 커스터마이즈하고 사용자 상호 작용에 응답

#### 📌 IndexPath
- 테이블 뷰는 NSIndexPath 객체의 row와 section속성을 사용하여 셀의 위치를 알려줌
- 행과 섹션 인덱스는 0부터 시작
- 마찬가지로 각 섹션의 첫 번째 행은 인덱스 0에 위치하므로, 행을 고유하게 식별하려면 섹션과 행 값을 모두 사용해야 함
- 섹션이 없는 경우에는 행 값만 사용하면 됨

#### 🤔 셀 커스터마이징
- `UITableViewCell` 클래스를 상속받는 클래스를 생성
- `UITableViewCell`클래스에 대해 커스터마이징
- `Identifier`를 지정함
- `dequeueReusableCell(withIdentifier: "cellTypeIdentifier", for: indexPath)`메서드에서 지정한 `Identifier`로 접근 하여 커스터마이징 셀을 반환

#### ✅ 참고 링크
[🍎Apple Docs: UITableViewDelegate](https://developer.apple.com/documentation/uikit/uitableviewdelegate)

[🍎Apple Docs: UITableView](https://developer.apple.com/documentation/uikit/uitableview)

[🍎Apple Docs: Table views](https://developer.apple.com/documentation/uikit/views_and_controls/table_views)

[🍎Apple Docs: IndexPath](https://developer.apple.com/documentation/foundation/indexpath)
<br/>

## 💭 느낀 점

### Mary 🐿️
- 

### Karen 🦦
- 

### Kyungmin 🐼
- 모호했던 테이블뷰의 대한 개념을 파악하는데 도움이 됐습니다.
- 테이블뷰를 구성하는 셀을 커스터마이징 하는 법에 대해 알 수 있었습니다.