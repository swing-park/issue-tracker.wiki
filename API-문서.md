|Method|URL|Feat|
|--|--|--|
|GET|`/issue`|이슈 목록 불러오기|
|PATCH|`/issue`|여러개의 이슈 상태(isOpen) 변경|
|POST|`/issue`|이슈 등록|
|GET|`/issue/{issueId}`|이슈 상세보기|
|POST|`/issue/{issueId}`|코멘트 등록|
|GET|`/issue/label`|레이블 목록 불러오기|
|POST|`/issue/label`|레이블 등록|
|GET|`/issue/milestone`|마일스톤 목록 불러오기|
|POST|`/issue/milestone`|마일스톤 등록|


1. 이슈 목록 불러오기(GET `/issue`)

Request
- 쿼리스트링(dataType)으로 필터
  - is_open(boolean), created_by(String 유저네임), assignee(String), commented_by(String), label(?), milestone(?)

Response
```
{
    "issue" : [
        {
            "id" : Long,
            "title" : String,
            "number" : int,
            "writer" : String,
            "created_time" : timestamp,
            "milestone" : String,
            "isOpen" : True | False,
            "assignee" : [
                {
			'username' : String, (아이디값)
			'img' : String
		}
            ],
            'label' : [
		{
			'title' : String,
			'color' : String
		}
            ]
        }
    ]
}
```


2. 여러개의 이슈 상태 변경(PATCH`/issue`)

Request
```
{
	"issueNumber" : [1, 9, 11],
	"isOpen" : True | False
}
```

Response: Status Code 200 Ok


3. 이슈 등록(POST `/issue`)

Request:
```
{
	"title" : String,
	"writer" : String,
	"comment" : String,
	"label" : [],
	"milestine" : String,
	"assignee" : []
}
```

Response: Status Code 201 Created


4. 이슈 상세보기(GET`/issue/{issueId}`)

Response:
```
{
	"title" : String,
	"issueNumber" : int,
	"isOpen" : 0 | 1,
	"created_time" : timestamp,
	"author" : String,
	"label" : [],
	"assignee" : [],
	"milestone" : 이름, 퍼센티지(전체이슈#, 닫힌/열린이슈#)?
	"comment" : [
		{
			"author" : String,
			"created_time" : timestamp,
			"comment" : String
		},
		{
			"author" : String,
			"created_time" : timestamp,
			"comment" : String
		}
	]
}
```


5. 코멘트 등록(POST `/issue/{issueId}`)

Request:
```
{
	"writer" : String,
	"comment" : String,
}
```

Response: Status Code 201 Created

6. 레이블 목록 불러오기(GET `/issue/label`)

Response:
```
{
    "label" : [
	{
            "title" : String,
            "description" : String,
            "color" : String
	}
    ]
}
```


7. 레이블 등록(POST`/issue/label`)

Request:
```
{
	"title" : String,
	"description" : String,
	"color" : String
}
```

Response: Status Code 201 Created


8. 마일스톤 목록 불러오기(GET`/issue/milestone`)

Response:
```
{
    "milestone" : [
	{
            "title" : String,
            "description" : String,
            "dueDate" : timestamp,
            "closedIssueCount" : int,
            "openedIssueCount" : int
	}
    ]
}
```


9. 마일스톤 등록(POST`/issue/milestone`)

Request:
```
{
    "title" : String,
    "description" : String,
    "dueDate" : timeStamp
}
```

Response: Status Code 201 Created