## 이슈 관련
| URL                                | 기능                      | status |
| ---------------------------------- | ------------------------- | ------ |
| GET `/issue`                       | 이슈 목록 조회(open=true) | 👍      |
| POST `/issue`                      | 이슈 생성                 | 👍      |
| PATCH `/issue`                     | 여러 이슈 상태 변경       | 👍      |
| GET `/issue/{issueId}`             | 이슈 상세 조회            | 👍      |
| PATCH `/issue/{issueId}/title`     | 이슈 타이틀 변경          | 👍      |
| PATCH `/issue/{issueId}/assignee`  | 이슈 담당자 변경          | 👍      |
| PATCH `/issue/{issueId}/milestone` | 이슈 마일스톤 변경        | 👍      |
| PATCH `/issue/{issueId}/label`     | 이슈 레이블 변경          | 👍      |

## 레이블 관련
| URL           | 기능             | status |
| ------------- | ---------------- | ------ |
| GET `/label`  | 전체 레이블 조회 | 👍      |
| POST `/label` | 레이블 생성      | 👍      |
| PUT `/label/{labelId}`  | 레이블 수정      | 👍      |
| DELETE `/label/{labelId}` | 레이블 삭제|👍}

## 마일스톤 관련
| URL               | 기능               | status |
| ----------------- | ------------------ | ------ |
| GET `/milestone`  | 전체 마일스톤 조회 | 👍      |
| POST `/milestone` | 마일스톤 생성      | 👍      |
| PUT `/milestone`  | 마일스톤 수정      | 👍      |
|DELETE `/milestone/{milestoneId}`|마일스톤 삭제|👍|

## 유저 관련
|URL|기능|status|
|--|--|--|
|GET `/user`|유저 조회|👍|
