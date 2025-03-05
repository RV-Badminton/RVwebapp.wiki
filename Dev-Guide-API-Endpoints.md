# API 엔드포인트 개발 가이드

RV 배드민턴 스코어 트래커 앱은 Flask 기반의 REST API를 사용합니다. 이 문서는 사용 가능한 API 엔드포인트, 요청 및 응답 형식에 대한 정보를 제공합니다.

## 기본 정보

- **기본 URL**: `http://kyustorm7.iptime.org:62897` 또는 `https://kyustorm7.iptime.org:62898`
- **콘텐츠 타입**: `application/json`
- **인증 방식**: JWT 토큰 기반 (Authorization 헤더)

## 인증 관련 엔드포인트

### 1. 회원가입

```
POST /auth/register
```

#### 요청 예시
```json
{
  "username": "testuser",
  "password": "securepassword",
  "full_name": "홍길동",
  "gender": "M"
}
```

#### 응답 예시
```json
{
  "message": "회원가입 완료",
  "user_id": "12345"
}
```

### 2. 로그인

```
POST /auth/login
```

#### 요청 예시
```json
{
  "username": "testuser",
  "password": "securepassword"
}
```

#### 응답 예시
```json
{
  "message": "로그인 성공",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "12345",
    "username": "testuser",
    "full_name": "홍길동",
    "gender": "M",
    "is_admin": false
  }
}
```

### 3. 토큰 갱신

```
POST /auth/refresh
```

#### 요청 헤더
```
Authorization: Bearer [refresh_token]
```

#### 응답 예시
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## 경기 기록 엔드포인트

### 1. 경기 목록 조회

```
GET /matches
```

#### 응답 예시
```json
[
  {
    "id": 123,
    "date": "2024-05-01",
    "time": "19:30",
    "team1": {
      "players": [
        {"id": "1001", "name": "김철수"},
        {"id": "1002", "name": "이영희"}
      ],
      "score": 21
    },
    "team2": {
      "players": [
        {"id": "1003", "name": "박지민"},
        {"id": "1004", "name": "최민준"}
      ],
      "score": 19
    },
    "game_type": "MD"
  },
  // 더 많은 경기 데이터...
]
```

### 2. 경기 일자별 조회

```
GET /matches/dates/{date}
```

#### 요청 파라미터
- `date`: 조회할 날짜 (YYYY-MM-DD 형식)

#### 응답 예시
```json
{
  "matches": [
    // 해당 날짜의 경기 목록...
  ],
  "statistics": {
    "total": 10,
    "mens_doubles": 4,
    "womens_doubles": 2,
    "mixed_doubles": 4
  }
}
```

### 3. 새 경기 기록

```
POST /matches
```

#### 요청 예시
```json
{
  "team1_player1_id": "1001",
  "team1_player2_id": "1002",
  "team2_player1_id": "1003",
  "team2_player2_id": "1004",
  "team1_score": 21,
  "team2_score": 19,
  "match_date": "2024-05-02T19:30:00Z"
}
```

#### 응답 예시
```json
{
  "id": 124,
  "team1_player1_id": "1001",
  "team1_player2_id": "1002",
  "team2_player1_id": "1003",
  "team2_player2_id": "1004",
  "team1_score": 21,
  "team2_score": 19,
  "match_date": "2024-05-02T19:30:00Z",
  "game_type": "MD"
}
```

## 사용자 대시보드 엔드포인트

### 1. 사용자 정보 조회

```
GET /users/{user_id}/info
```

#### 응답 예시
```json
{
  "id": "12345",
  "username": "testuser",
  "full_name": "홍길동",
  "gender": "M",
  "men_league_level": "A",
  "women_league_level": null,
  "mixed_league_level": "B",
  "game_points": 1250
}
```

### 2. 사용자 경기 통계 조회

```
GET /users/{user_id}/stats
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항, 예: "MD", "WD", "XD", "ALL")

#### 응답 예시
```json
{
  "total_games": 50,
  "wins": 30,
  "losses": 20,
  "win_ratio": 0.6
}
```

### 3. 사용자 연승 정보 조회

```
GET /users/{user_id}/streaks
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항)

#### 응답 예시
```json
{
  "current_streak": 5,
  "best_streak": 8,
  "recent_results": ["W", "W", "W", "W", "W", "L", "W", "W", "L", "W"]
}
```

### 4. 사용자 월별 통계 조회

```
GET /users/{user_id}/monthly-stats
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항)

#### 응답 예시
```json
{
  "2024-01": {
    "total": 8,
    "wins": 5,
    "win_ratio": 0.625
  },
  "2024-02": {
    "total": 12,
    "wins": 7,
    "win_ratio": 0.583
  },
  // 더 많은 월별 데이터...
}
```

### 5. 사용자 일별 통계 조회

```
GET /users/{user_id}/daily-stats
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항)

#### 응답 예시
```json
{
  "2024-05-01": {
    "total": 5,
    "wins": 3,
    "win_ratio": 0.6
  },
  "2024-04-24": {
    "total": 4,
    "wins": 2,
    "win_ratio": 0.5
  },
  // 더 많은 일별 데이터...
}
```

### 6. 사용자 전체 통계 한 번에 조회

```
GET /users/{user_id}/all-stats
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항)

#### 응답 예시
```json
{
  "game_stats": {
    "total_games": 50,
    "wins": 30,
    "losses": 20,
    "win_ratio": 0.6
  },
  "streak_stats": {
    "current_streak": 5,
    "best_streak": 8,
    "recent_results": ["W", "W", "W", "W", "W", "L", "W", "W", "L", "W"]
  },
  "monthly_stats": {
    // 월별 통계 데이터...
  },
  "daily_stats": {
    // 일별 통계 데이터...
  }
}
```

## 기타 엔드포인트

### 1. 리더보드 조회

```
GET /leaderboard
```

#### 쿼리 파라미터
- `game_type`: 경기 유형 필터 (선택 사항)
- `sort_by`: 정렬 기준 (예: "win_ratio", "total_games", "points")

#### 응답 예시
```json
[
  {
    "user_id": "1001",
    "full_name": "김철수",
    "total_games": 60,
    "wins": 45,
    "win_ratio": 0.75,
    "points": 1500
  },
  // 더 많은 사용자...
]
```

### 2. 건의사항 제출

```
POST /suggestions
```

#### 요청 예시
```json
{
  "title": "앱 개선 제안",
  "content": "경기 기록 화면에 이전 경기의 스코어 표시 기능을 추가해주세요.",
  "category": "feature"
}
```

#### 응답 예시
```json
{
  "id": 42,
  "message": "건의사항이 성공적으로 제출되었습니다."
}
```

## 에러 응답 형식

에러가 발생할 경우 다음과 같은 응답이 반환됩니다:

```json
{
  "error": "error_code",
  "message": "에러 메시지"
}
```

### 공통 에러 코드
- `unauthorized`: 인증 실패 또는 토큰 만료
- `forbidden`: 권한 없음
- `not_found`: 리소스를 찾을 수 없음
- `invalid_input`: 잘못된 입력 형식
- `internal_error`: 서버 내부 오류

## API 사용 시 주의사항

1. 모든 요청에는 유효한 JWT 토큰이 필요합니다 (인증 엔드포인트 제외).
2. 토큰은 Authorization 헤더에 "Bearer [token]" 형식으로 포함되어야 합니다.
3. 응답 데이터의 구조는 API 버전 업데이트에 따라 변경될 수 있습니다.
4. 서버는 한국 표준시(KST)를 기준으로 날짜와 시간을 처리합니다.
5. 대량의 API 요청은 서버 부하를 줄이기 위해 제한될 수 있습니다.
