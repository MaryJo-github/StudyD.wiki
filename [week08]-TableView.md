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

#### 📌 UITableViewDelegate 

#### 📌 IndexPath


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