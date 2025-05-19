### ⭐ 핵심 브랜치
  - `main` 브랜치: 실제 서비스에 배포가 될 브랜치
  - `develop` 브랜치: 새 버전 개발을 진행할 브랜치
### ☁️ 인스턴스 브랜치
  - `hotfix` 브랜치: main에서 생긴 버그를 해결하기 위한 브랜치
  - `feature` 브랜치: 개발의 기본 단위 기능을 추가하는 브랜치
  - `release` 브랜치: 새 버전에 대한 개발이 마무리되어 출시하기 위한 브랜치로, main 브랜치의 전 단계

![스크린샷 2025-05-19 122333](https://github.com/user-attachments/assets/9d9e96df-9b12-45d3-88cb-8fed1e5b0d0e)

> - 가장 먼저 생성될 브랜치는 main, develop 브랜치 <br/>
> - main 브랜치에서 개발할 버전 단위로 develop 브랜치 만들기 <br/>
> - develop 브랜치에서 feature 브랜치를 파생해 만듦 <br/>
> - feature 브랜치의 기능이 완료되면 develop 브랜치로 merge <br/>
> - 새 버전에 대한 개발이 마무리된다면 develop 브랜치의 코드를 release 브랜치로 merge하여 새 버전 개발을 마무리함 <br/>
> - release 브랜치에 있는 코드는 main 브랜치로 merge하기 위해 pr을 보내고, 모든 팀원이 accept해야 함 <br/>
> - main 브랜치에서 수정 사항이 생길 경우 hotfix 브랜치에서 코드 수정 <br/>


<br/><br/>

### 📜 Reference
- [git flow 이해하기](https://goo-gy.github.io/2022-07-24-git-flow)