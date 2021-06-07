## 👉 Branch strategy

|Branch|Description|
|---|---|
|`team-10`|BE,FE,iOS 통합 브랜치|
|`dev/frontend` or `dev-frontend` |FE의 개발 브랜치|
|`dev/backend`|BE의 개발 브랜치|
|`dev/iOS`|iOS의 개발 브랜치|
|`class명/feature/issue Number/something`|feature 브랜치 (클래스명/feature/이슈넘버/작업명)|

ex ) FE/feature/21/mainService

-> feature브랜치에서 각 클래스에 맞는 dev브랜치로 PR & Merge후 배포 시기에 맞춰 통합 브랜치에 Merge한다.