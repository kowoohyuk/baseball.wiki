## Branch 
```                    
                       -- [기능별 PR]
                       |
              ----- [dev-fe] ------> PR
 [origin] ----|
              ----- [dev-be] ------> PR
                       |
                       -- [기능별 PR]
```

- 각 dev 브랜치는 배포 가능한 상태여야 한다. 
- origin 브랜치에서부터 dev-fe 와 dev-be 브랜치를 별도로 생성하여 프로젝트를 진행한다.
- 각 dev 브랜치에서 작업 브랜치를 Branch Convention에 따라 같이 생성한다.
- 해당 작업을 완료 후 작업 브랜치에서 각 dev branch로 PR을 보낸다, Reviewer는 자신의 팀원을 선택한다.
- dev-be 와 dev-fe 브랜치에 각각 rebase or merge 하면서 진행한다.

## Git Convention

|Commit 종류|이모지|Commit 타입|설명|
|-----------|--------------|----------|-------------------|
|New Feature|✨`:sparkles:`|feat:| 새로운 기능에 대한 커밋 |
|Chore|🔧`:wrench:` |chore:| 자잘한 수정에 대한 커밋
|Bug Fix |🐛`:bug:`|bug:| 버그 수정에 대한 커밋 |
|Working In Process | ⚙`:gear:`|wip:| 진행 중인 사항에 대한 커밋 |
|Refactor Code|🔨 `:hammer:`|refactor:| 코드 리팩토링에 대한 커밋 |
|Documentation|📚 `:books:`|docs:| 도큐먼트에 수정에 대한 커밋 |
|Styling UI| 🎨`:art:`|style:| 코드 문법 또는 포맷에 대한 수정에 대한 커밋 |

## Issue Convention

[BE|FE] {요구사항 제목 or 구현할 기능의 제목}

> example : [BE] Spring Data JDBC를 통한 데이터베이스 연동
