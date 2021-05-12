### [기획서 링크](https://docs.google.com/presentation/d/1KY4myrtBFlvr6eKvgl-CVv5Cbk1zQlo1GkTz4hNjXqE/edit#slide=id.g833b662f6c_0_0)

> path는 임시

### 1. 초기에 보여줄 리스트 (기획서 2p)

> path : get: /games

```js
{
  "game_list" : [
    {
      "home" : "captin",
      "away" : "marvel",
      "game_id" : 0
    },
    {
      "home" : "twins",
      "away" : "tigers",
      "game_id" : 1
    },
    {
      "home" : "rockets",
      "away" : "dodgers",
      "game_id" : 2
    }
  ]
}
```

### 2. 경기 시작 (기획서 3p)

> path : get: /games/{game_id}

```js
{
  "round" : 4,  // 게임 시작시는 round,turn X
  "turn" : true,//(false : 말)
  "home": {
    "name" : "아몬드 봉봉",
    "member_list" : [
      {
        "name": "김광진",
        "plate_appearance": 0, // 타석
        "at_bat": 0, // 안타
        "out": 0, // 아웃
        "id": 0, // 번호
        "status" : true //현재 타자인지?
      },
      // ...
    ],
    "pitcher": 3,
    "score": 0 // 재접속 시에도 유지할 수 있도록 팀 별 점수를 받을 수 있어야 합니다!
  },
  "away":{
    "name" : "베리베리 스토로베리",
    "member_list" : [
      {
       "name": "류현진",
        "plate_appearance": 0, // 타석
        "at_bat": 0, // 안타
        "out": 0, // 아웃
        "id": 0, // 번호
        "status" : false //현재 타자인지?
      },
      // ...
    ],
    "pitcher": 3,
    "score": 2 // 재접속 시에도 유지할 수 있도록 팀 별 점수를 받을 수 있어야 합니다!
  }
}
```

### 3. 타자가 출루 했을 때

> path : put: /players/{player_id}

```js
{
  "game_id": 6,
  "at_bat": true // true: 안타, false: 아웃
}
```

### 4. 점수가 발생 할 때

> 공수교대가 7번으로 이동

> path : put: /games/{game_id}

```js
{
  "game_id": 7,
  "home": 1, // 현재 라운드 점수를 보내기
  "away": 2, // 현재 라운드 점수를 보내기, 초에는 null로 보냄
  "round": 3
}
```

### 5. 상세 점수 팝업 (기획서 6p)

> path : get: /games/{game_id}/detail-score

```js
{
  "home": [1, 0, 0, 0],
  "away": [1, 2, 2]
}
```

### 6. 선수 명단 팝업 (기획서 7p)

> path : get: /games/{game_id}

```js
{
  // 평균은 fe에서
  "home": {
    "member_list" : [
      {
        "name": "김광진",
        "at_bat": 2, // 타석
        "safety": 1, // 안타
        "out": 1, // 아웃
      },
      // ...
    ],
    "team_name" : "베리베리 스트로베리", // 팀 이름 추가!
    "player_name" : "추신수"
  },
  "away":{
    "member_list" : [
      {
        "name": "김광진",
        "at_bat": 2, // 타석
        "safety": 1, // 안타
        "out": 1, // 아웃
      },
      // ...
    ],
    "team_name" : "아몬드 봉봉", // 팀 이름 추가!
    "player_name" : "이대호"
  }
}
```

### 7. 공수교대

> path : post:/games/{game_id}

```js
{
  "game_id": 7,
  "team_id": 1, 종료된 팀 아이디
  "round" :3, 종료된 라운드 
  "player_id": 3, 마지막 아웃 된 타자
}
```


**아무말 대잔치**
1. 현재 게임에서 어떻게 했는지 데이터
2. 점수, 현재 어떤 상황인지 (n회 초, sb)
3. 현재 타자, 투수가 누구인지 (정보?)
4. 현재 어느 팀의 차례인지