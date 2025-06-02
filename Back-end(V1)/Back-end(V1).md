- Back-End 문서 설명
## 계층 구조
- Layered Architecture
```mermaid
graph TD;
    subgraph Back-End
        Presentation["Presentation"] <--> |"DTO(V1)"| Application["Application"]; 
        Application["Application"] <--> |"DTO(V1)"| Business["Business"];
        Business["Business"] <--> |"DTO(V1)"| Persistence["Persistence"]; 
        Persistence["Persistence"] <--> |"DTO(V1)"| Database["Database"]; 
    end

    Front["Front-End"] <--> |"API(V1)"| Back-End["Back-End"]
```
### 계층 간 역할
- Presentation : 
    - `FastAPI 라우터` : Front-End ↔️ Back-End
    - `입력 검증`
    - `에러 처리`
    - `의존성 주입`
    - `DTO` : Presentation ↔️ Application
- Application (Service) : 
    - `UseCase 수준의 서비스 로직`
    - `DTO` : Application ↔️ Persistence 
- Business (Domain) : 
    - `도메인 로직`
    - `VO`
- Persistence, Database : 
    - `Database 접근`
    - `CRUD`
    - `DAO`
    
### API(V1)
- Front-end와 Back-end 연결 정보 문서

### DIR(V1)
- 디렉토리 파일 정보 문서

### DTO(V1)
- 계층 간 연결 정보 문서

### OBJECT(V1)
- 객체 목록 문서

### INSTANCE(V1)
- 객체로 생성된 인스턴스 목록 문서

---

# Milesthone
## 시맨틱 버전닝(SemVer)
- `MAJOR.MINOR.PATCH` 형태로 구성됨.
    - `MAJOR` (X.0.0)
        - 기본적인 변화가 있을 때 증가
        - 기존 버전과 호환되지 않는 변경사항이 있을 때
        - 예: 1.0.0 → 2.0.0

    - `MINOR` (0.X.0)
        - 새로운 기능이 추가될 때 증가
        - 기존 기능과 하위 호환됨
        - 예: 1.1.0 → 1.2.0

    - `PATCH` (0.0.X)
        - 버그 수정이나 성능 개선 등의 작은 변화가 있을 때 증가
        - 기존 기능과 하위 호환됨
        - 예: 1.1.1 → 1.1.2

## 진행 상황
- ~~[v0.1.0](https://github.com/daehyun99/Using-AI-Tools/milestone/1)~~
- ~~[v0.2.0](https://github.com/daehyun99/Using-AI-Tools/milestone/2)~~
- ~~[v0.3.0](https://github.com/daehyun99/Using-AI-Tools/milestone/4)~~
- ~~[v0.4.0](https://github.com/daehyun99/Using-AI-Tools/milestone/6)~~
- ~~[v0.5.0](https://github.com/daehyun99/Using-AI-Tools/milestone/8)~~
- ~~[v0.6.0](https://github.com/daehyun99/Using-AI-Tools/milestone/10)~~
- ~~[v0.7.0](https://github.com/daehyun99/Using-AI-Tools/milestone/12)~~
- ~~[v0.8.0](https://github.com/daehyun99/Using-AI-Tools/milestone/16)~~
- [v0.9.0](https://github.com/daehyun99/Using-AI-Tools/milestone/17)
- [v1.0.0](https://github.com/daehyun99/Using-AI-Tools/milestone/3)
- [v1.0.1](https://github.com/daehyun99/Using-AI-Tools/milestone/5)
- [v1.0.2](https://github.com/daehyun99/Using-AI-Tools/milestone/7)
- [v1.0.3](https://github.com/daehyun99/Using-AI-Tools/milestone/9)
- [front](https://github.com/daehyun99/Using-AI-Tools/milestone/11)