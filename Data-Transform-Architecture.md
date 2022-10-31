# Entity
### 엔티티는 UIKit 을 포함해선 안된다.
UIKit 은 UI 구성에 필요한 오브젝트들을 지원하는 프레임워크이다.  
하지만 엔티티는 UI 와는 관련없이 독립된 존재로써 의미를 가져야하기 때문에 UIKit 을 포함하지 않아 가벼운 상태를 유지해야 한다.
### UIKit 의 오브젝트로 변환이 필요한 경우 ViewController 에서 변환하여 사용한다.
엔티티가 가지고 있는 데이터가 UIImage, UIColor 등 UIKit 오브젝트로 변환이 필요한 경우 View Layer 에서 변환하여 사용한다.  
ViewModel 은 UI 관련 프레임워크를 포함하지 않아서 하나의 ViewModel 로 여러 View 를 만들 수 있어야한다.  
그러므로 UI 관련 프레임워크의 오브젝트로의 변환 의무는 ViewModel 에게 없다.
#### ex)
``` mermaid
flowchart LR
  A[Entity] --> B(ViewModel)
  B --> C(View from 'UIKit')
  B --> D(View from 'SwiftUI')
```

# Request DTO(Encodable) / Response DTO(Decodable)
API 요청에 대한 Request / Response 와 매핑이 가능한 오브젝트를 의미한다.  
JSON Response 에 해당하는 DTO 의 경우 response 스펙과 연관이 없는 변수는 추가하지 않는다.

# Data Transform
### 각 Layer 에서 사용하는 데이터 타입
``` mermaid
flowchart LR
    subgraph View
    Entity,UI-Object
    end
    subgraph ViewModel
    Entity
    end
    subgraph Network
    Request/ResponseDTO
    end
    Request/ResponseDTO --> Entity --> Entity,UI-Object
    Entity,UI-Object --> Entity --> Request/ResponseDTO
```

