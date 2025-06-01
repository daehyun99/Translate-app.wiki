- Back-End 내부 계층 간의 DTO 정의 문서


## Presentation - Application
```mermaid
graph TD;
    Presentation["Presentation"] <--> |"DTO"| Application["Application"]; 
```
- DTO
```
None
```
## Application - Persistence
```mermaid
graph TD;
    Application["Application"] <--> |"DTO"| Persistence["Persistence"];
```
- DTO
```
None
```