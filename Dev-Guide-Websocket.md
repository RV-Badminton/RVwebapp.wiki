# 웹소켓 구현 개발 가이드

RV 배드민턴 스코어 트래커 앱은 실시간 업데이트와 알림을 위해 Flask-SocketIO를 사용하여 웹소켓 기능을 구현했습니다. 이 문서는 웹소켓 구현에 대한 상세 정보와 개발자가 이를 활용하는 방법을 설명합니다.

## 기본 정보

- **웹소켓 서버**: Flask-SocketIO 라이브러리 사용
- **웹소켓 URL**: `ws://kyustorm7.iptime.org:62897/socket.io/` 또는 `wss://kyustorm7.iptime.org:62898/socket.io/`
- **클라이언트 라이브러리**: Flutter에서는 `socket_io_client` 패키지 사용

## 서버측 구현

### 웹소켓 초기화

Flask 애플리케이션에서 SocketIO는 다음과 같이 초기화됩니다:

```python
from flask_socketio import SocketIO

# CORS 설정으로 허용된 출처에서만 연결 가능
socketio = SocketIO(app, cors_allowed_origins=allowed_origins, async_mode='eventlet')
```

### 연결 및 인증 처리

```python
@socketio.on('connect')
def handle_connect(auth=None):
    """클라이언트 연결 처리 및 인증"""
    try:
        # 인증 정보 확인
        if not auth or 'token' not in auth:
            disconnect()
            return False
            
        # JWT 토큰 검증
        token = auth['token']
        try:
            decoded_token = decode_token(token)
            user_id = decoded_token['sub']
            
            # 사용자 정보 조회
            user = Member.query.get(user_id)
            if not user:
                disconnect()
                return False
                
            # 사용자를 자신의 개인 룸에 조인시킴
            join_room(f"user_{user_id}")
            
            # 관리자는 admin 룸에도 조인
            if user.is_admin:
                join_room("admin")
                
            return True
        except Exception as e:
            disconnect()
            return False
    except Exception as e:
        disconnect()
        return False
```

### 연결 해제 처리

```python
@socketio.on('disconnect')
def handle_disconnect():
    """클라이언트 연결 해제 처리"""
    # 연결 해제 로깅 등 필요한 처리
    pass
```

### 이벤트 브로드캐스트

여러 이벤트에서 클라이언트에게 데이터를 브로드캐스트합니다:

#### 1. 새 경기 기록 알림

```python
def broadcast_new_match(match_data):
    """새 경기가 기록되었을 때 모든 연결된 클라이언트에 알림"""
    socketio.emit('new_match_recorded', match_data)
```

#### 2. 개인별 알림

```python
def send_personal_notification(user_id, notification_data):
    """특정 사용자에게만 알림 전송"""
    socketio.emit('personal_notification', notification_data, room=f"user_{user_id}")
```

#### 3. 관리자 알림

```python
def send_admin_notification(notification_data):
    """관리자에게만 알림 전송"""
    socketio.emit('admin_notification', notification_data, room="admin")
```

## 클라이언트측 구현 (Flutter)

### 소켓 매니저 클래스

Flutter 앱에서는 웹소켓 연결을 관리하는 `GlobalSocketManager` 클래스를 구현했습니다:

```dart
class SocketService {
  Socket? socket;
  final StreamController<bool> _connectionStatusController = StreamController<bool>.broadcast();
  Stream<bool> get connectionStatus => _connectionStatusController.stream;
  
  bool _isConnected = false;
  bool get isConnected => _isConnected;

  Future<void> initialize(String token) async {
    // 소켓 초기화 및 연결
    try {
      socket = io('http://kyustorm7.iptime.org:62897', 
        OptionBuilder()
          .setTransports(['websocket'])
          .disableAutoConnect()
          .setAuth({'token': token})
          .build()
      );
      
      _setupSocketListeners();
      socket?.connect();
    } catch (e) {
      print('Socket connection error: $e');
      _connectionStatusController.add(false);
    }
  }
  
  void _setupSocketListeners() {
    socket?.onConnect((_) {
      print('Socket connected');
      _isConnected = true;
      _connectionStatusController.add(true);
    });
    
    socket?.onDisconnect((_) {
      print('Socket disconnected');
      _isConnected = false;
      _connectionStatusController.add(false);
    });
    
    socket?.onError((error) {
      print('Socket error: $error');
      _isConnected = false;
      _connectionStatusController.add(false);
    });
  }
  
  void disconnect() {
    socket?.disconnect();
  }
  
  // 이벤트 리스너 등록
  void onNewMatchRecorded(Function(dynamic) callback) {
    socket?.on('new_match_recorded', callback);
  }
  
  void onPersonalNotification(Function(dynamic) callback) {
    socket?.on('personal_notification', callback);
  }
  
  // 추가 이벤트 리스너...
  
  void dispose() {
    socket?.disconnect();
    socket?.dispose();
    _connectionStatusController.close();
  }
}
```

### 웹소켓 Provider 설정

앱 전체에서 소켓 서비스에 접근할 수 있도록 Provider를 설정합니다:

```dart
class GlobalSocketManager extends ChangeNotifier {
  final SocketService socketService = SocketService();
  
  // 인증 토큰이 변경될 때 소켓 연결 업데이트
  Future<void> initialize() async {
    final authService = AuthService();
    final token = await authService.getAccessToken();
    
    if (token != null) {
      await socketService.initialize(token);
    }
  }
  
  // 소켓 상태 스트림 제공
  Stream<bool> get connectionStatus => socketService.connectionStatus;
  
  @override
  void dispose() {
    socketService.dispose();
    super.dispose();
  }
}
```

## 이벤트 목록 및 데이터 형식

### 서버에서 클라이언트로 전송되는 이벤트

#### 1. `new_match_recorded`

새 경기가 기록되었을 때 전송됩니다.

```json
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
}
```

#### 2. `personal_notification`

특정 사용자에게 개인 알림이 있을 때 전송됩니다.

```json
{
  "type": "point_increase",
  "title": "포인트 획득",
  "message": "경기 승리로 20포인트를 획득했습니다.",
  "timestamp": "2024-05-01T19:45:00Z"
}
```

#### 3. `match_deleted`

경기 기록이 삭제되었을 때 전송됩니다.

```json
{
  "match_id": 123,
  "date": "2024-05-01"
}
```

#### 4. `admin_notification`

관리자에게만 전송되는 알림입니다.

```json
{
  "type": "user_report",
  "title": "사용자 신고",
  "message": "비정상적인 경기 기록이 감지되었습니다.",
  "user_id": "1001",
  "timestamp": "2024-05-01T20:00:00Z"
}
```

### 클라이언트에서 서버로 전송되는 이벤트

현재 버전의 앱에서는 클라이언트에서 서버로 소켓 이벤트를 직접 전송하지 않고, 대신 REST API를 통해 데이터를 전송합니다. 소켓 연결은 주로 서버에서 클라이언트로의 실시간 업데이트를 위해 사용됩니다.

## 웹소켓 구현 시 주의사항

1. **인증 처리**: 모든 웹소켓 연결은 유효한 JWT 토큰으로 인증되어야 합니다.
2. **연결 관리**: 클라이언트는 연결 상태를 모니터링하고 필요시 재연결을 시도해야 합니다.
3. **리소스 관리**: 불필요한 연결은 적절히 종료하여 서버 리소스 낭비를 방지해야 합니다.
4. **에러 처리**: 연결 실패나 메시지 처리 오류에 대한 적절한 에러 처리가 필요합니다.
5. **룸 관리**: 효율적인 메시지 전달을 위해 사용자별, 그룹별 룸을 적절히 활용해야 합니다.

## 웹소켓 테스트

개발 및 테스트 목적으로 다음과 같은 방법을 사용할 수 있습니다:

### 서버측 테스트

```python
# 테스트용 함수 예시
def test_socket_broadcast():
    test_data = {"message": "테스트 메시지"}
    socketio.emit('test_event', test_data)
    return {"success": True, "message": "Test event broadcasted"}
```

### 클라이언트측 테스트

```dart
// Flutter 앱에서 Socket.IO 연결 테스트
void testSocketConnection() {
  final socket = io('http://kyustorm7.iptime.org:62897',
    OptionBuilder()
      .setTransports(['websocket'])
      .disableAutoConnect()
      .build()
  );
  
  socket.onConnect((_) {
    print('Socket connected successfully');
    // 테스트 이벤트 구독
    socket.on('test_event', (data) {
      print('Received test event: $data');
    });
  });
  
  socket.onError((error) {
    print('Socket connection error: $error');
  });
  
  socket.connect();
}
```

## 웹소켓 성능 최적화

1. **이벤트 배치 처리**: 짧은 시간 내에 여러 개의 유사한 이벤트가 발생할 경우, 이를 배치로 처리하여 전송 효율성을 높입니다.
2. **메시지 크기 최소화**: 전송되는 JSON 데이터의 크기를 최소화하여 네트워크 대역폭을 절약합니다.
3. **불필요한 브로드캐스트 방지**: 모든 클라이언트에게 브로드캐스트하는 대신, 필요한 클라이언트에게만 메시지를 전송합니다.
4. **연결 상태 모니터링**: 클라이언트는 연결 상태를 모니터링하고 끊어진 경우 적절한 백오프 전략으로 재연결을 시도합니다.
