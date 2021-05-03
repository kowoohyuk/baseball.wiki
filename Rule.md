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
