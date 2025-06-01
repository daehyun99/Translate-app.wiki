## Presentation - Application
```mermaid
graph TD;
    Presentation["Presentation"] <--> |"DTO(V1)"| Application["Application"]; 
```

- DTO
```
None
```
## Application - Business
```mermaid
graph TD;
    Application["Application"] <--> |"DTO(V1)"| Business["Business"];
```
- DTO
```
None
```
## Business - Persistence
```mermaid
graph TD;
    Business["Business"] <--> |"DTO(V1)"| Persistence["Persistence"]; 
```
- DTO
```
None
```
#### Persistence - Database
```mermaid
graph TD;
    Persistence["Persistence"] <--> |"DTO(V1)"| Database["Database"]; 
```
- DTO
```
None
```