# JWT 인증 개발 가이드

RV 배드민턴 스코어 트래커 앱은 보안 인증을 위해 JWT(JSON Web Token) 기반 인증 시스템을 구현하고 있습니다. 이 문서는 JWT 인증의 구현 방식과 개발 시 주의사항을 설명합니다.

## JWT 개요

JWT(JSON Web Token)는 당사자 간에 정보를 JSON 객체로 안전하게 전송하기 위한 간결하고 독립적인 방법입니다. 이 정보는 디지털 서명이 되어 있어 신뢰할 수 있습니다.

JWT 토큰은 세 부분으로 구성됩니다:
1. **헤더(Header)**: 토큰 유형과 서명 알고리즘 정보
2. **페이로드(Payload)**: 클레임(사용자 ID, 권한 등) 정보
3. **서명(Signature)**: 토큰의 무결성을 검증하는 부분

## 백엔드 구현

### 의존성 및 설정

Flask 애플리케이션에서는 `flask-jwt-extended` 라이브러리를 사용합니다:

```python
from flask_jwt_extended import JWTManager, create_access_token, create_refresh_token, jwt_required, get_jwt_identity

app = Flask(__name__)
app.config['JWT_SECRET_KEY'] = os.getenv('JWT_SECRET_KEY')  # 환경 변수에서 비밀 키 로드
app.config['JWT_ACCESS_TOKEN_EXPIRES'] = timedelta(hours=1)  # 액세스 토큰 만료 시간 (1시간)
app.config['JWT_REFRESH_TOKEN_EXPIRES'] = timedelta(days=30)  # 리프레시 토큰 만료 시간 (30일)

jwt = JWTManager(app)
```

### 토큰 생성 (로그인 시)

```python
@app.route('/auth/login', methods=['POST'])
def login():
    try:
        data = request.get_json()
        username = data.get('username')
        password = data.get('password')
        
        # 사용자 검증
        user = Member.query.filter_by(username=username).first()
        if not user or not bcrypt.check_password_hash(user.password_hash, password):
            return jsonify({
                'error': 'invalid_credentials',
                'message': '아이디 또는 비밀번호가 올바르지 않습니다.'
            }), 401
        
        # 토큰 생성
        access_token = create_access_token(identity=str(user.id))
        refresh_token = create_refresh_token(identity=str(user.id))
        
        # 리프레시 토큰 데이터베이스에 저장 (선택적)
        store_refresh_token(user.id, refresh_token)
        
        return jsonify({
            'message': '로그인 성공',
            'access_token': access_token,
            'refresh_token': refresh_token,
            'user': {
                'id': str(user.id),
                'username': user.username,
                'full_name': user.full_name,
                'gender': user.gender,
                'is_admin': user.is_admin
            }
        }), 200
    except Exception as e:
        return jsonify({
            'error': 'internal_error',
            'message': '로그인 처리 중 오류가 발생했습니다.'
        }), 500
```

### 토큰 갱신

```python
@app.route('/auth/refresh', methods=['POST'])
@jwt_required(refresh=True)
def refresh_token():
    try:
        current_user_id = get_jwt_identity()
        
        # 사용자 존재 확인
        user = Member.query.get(current_user_id)
        if not user:
            return jsonify({
                'error': 'user_not_found',
                'message': '사용자를 찾을 수 없습니다.'
            }), 404
        
        # 새 액세스 토큰 생성
        new_access_token = create_access_token(identity=current_user_id)
        
        return jsonify({
            'access_token': new_access_token
        }), 200
    except Exception as e:
        return jsonify({
            'error': 'internal_error',
            'message': '토큰 갱신 중 오류가 발생했습니다.'
        }), 500
```

### 보호된 경로

```python
@app.route('/api/protected', methods=['GET'])
@jwt_required()
def protected():
    current_user_id = get_jwt_identity()
    user = Member.query.get(current_user_id)
    
    return jsonify({
        'message': '인증된 요청입니다.',
        'user_id': current_user_id,
        'username': user.username
    }), 200
```

### 관리자 전용 경로

```python
@app.route('/api/admin', methods=['GET'])
@jwt_required()
def admin_only():
    current_user_id = get_jwt_identity()
    user = Member.query.get(current_user_id)
    
    if not user or not user.is_admin:
        return jsonify({
            'error': 'forbidden',
            'message': '관리자 권한이 필요합니다.'
        }), 403
    
    return jsonify({
        'message': '관리자 요청이 승인되었습니다.'
    }), 200
```

## 프론트엔드 구현 (Flutter)

### 인증 서비스

Flutter 앱에서는 `AuthService` 클래스를 통해 JWT 인증을 관리합니다:

```dart
class AuthService {
  // 세션 저장소 (안전한 저장소)
  final FlutterSecureStorage _storage = FlutterSecureStorage();
  
  // 토큰 저장 키
  static const String _accessTokenKey = 'access_token';
  static const String _refreshTokenKey = 'refresh_token';
  static const String _userIdKey = 'user_id';
  static const String _usernameKey = 'username';
  
  // 로그인 요청
  Future<Map<String, dynamic>> login(String username, String password) async {
    try {
      final response = await http.post(
        Uri.parse('${ApiConfig.baseUrl}/auth/login'),
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode({
          'username': username,
          'password': password,
        }),
      );
      
      if (response.statusCode == 200) {
        final data = jsonDecode(response.body);
        
        // 토큰 및 사용자 정보 저장
        await _storage.write(key: _accessTokenKey, value: data['access_token']);
        await _storage.write(key: _refreshTokenKey, value: data['refresh_token']);
        await _storage.write(key: _userIdKey, value: data['user']['id']);
        await _storage.write(key: _usernameKey, value: data['user']['username']);
        
        return data;
      } else {
        final error = jsonDecode(response.body);
        throw Exception(error['message'] ?? '로그인에 실패했습니다.');
      }
    } catch (e) {
      throw Exception('로그인 처리 중 오류가 발생했습니다: $e');
    }
  }
  
  // 토큰 갱신
  Future<String?> refreshToken() async {
    try {
      final refreshToken = await _storage.read(key: _refreshTokenKey);
      
      if (refreshToken == null) {
        return null;
      }
      
      final response = await http.post(
        Uri.parse('${ApiConfig.baseUrl}/auth/refresh'),
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer $refreshToken',
        },
      );
      
      if (response.statusCode == 200) {
        final data = jsonDecode(response.body);
        final newAccessToken = data['access_token'];
        
        // 새 액세스 토큰 저장
        await _storage.write(key: _accessTokenKey, value: newAccessToken);
        
        return newAccessToken;
      } else {
        // 리프레시 토큰도 만료된 경우 로그아웃 처리
        await logout();
        return null;
      }
    } catch (e) {
      return null;
    }
  }
  
  // 액세스 토큰 조회
  Future<String?> getAccessToken() async {
    return await _storage.read(key: _accessTokenKey);
  }
  
  // 사용자 ID 조회
  Future<String?> getCurrentUserId() async {
    return await _storage.read(key: _userIdKey);
  }
  
  // 사용자명 조회
  Future<String?> getCurrentUsername() async {
    return await _storage.read(key: _usernameKey);
  }
  
  // 로그아웃
  Future<void> logout() async {
    await _storage.delete(key: _accessTokenKey);
    await _storage.delete(key: _refreshTokenKey);
    await _storage.delete(key: _userIdKey);
    await _storage.delete(key: _usernameKey);
  }
  
  // 로그인 상태 확인
  Future<bool> isLoggedIn() async {
    final token = await getAccessToken();
    return token != null;
  }
}
```

### API 요청 인터셉터

모든 API 요청에 자동으로 토큰을 추가하고, 토큰 만료 시 갱신을 처리하는 인터셉터:

```dart
class ApiInterceptor {
  final AuthService _authService = AuthService();
  
  // HTTP 클라이언트 생성
  http.Client createClient() {
    return InterceptedClient.build(
      interceptors: [
        AuthInterceptor(_authService),
      ],
    );
  }
}

class AuthInterceptor implements InterceptorContract {
  final AuthService authService;
  
  AuthInterceptor(this.authService);
  
  @override
  Future<RequestData> interceptRequest({required RequestData data}) async {
    final token = await authService.getAccessToken();
    
    if (token != null) {
      data.headers['Authorization'] = 'Bearer $token';
    }
    
    return data;
  }
  
  @override
  Future<ResponseData> interceptResponse({required ResponseData data}) async {
    // 401 응답(인증 실패)인 경우 토큰 갱신 시도
    if (data.statusCode == 401) {
      final newToken = await authService.refreshToken();
      
      // 토큰 갱신에 성공하면 요청 재시도
      if (newToken != null) {
        final req = data.request;
        req.headers['Authorization'] = 'Bearer $newToken';
        
        final client = http.Client();
        final response = await client.send(req);
        client.close();
        
        return ResponseData(
          await response.stream.bytesToString(),
          response.statusCode,
          headers: response.headers,
          request: req,
        );
      }
    }
    
    return data;
  }
}
```

## JWT 보안 고려사항

### 1. 토큰 저장

- **액세스 토큰**: 짧은 수명(1시간)이며, 메모리 또는 안전한 저장소에 저장
- **리프레시 토큰**: 긴 수명(30일)이며, 반드시 안전한 저장소(`FlutterSecureStorage`)에 저장

### 2. HTTPS 사용

모든 API 통신은 HTTPS를 통해 이루어지도록 설정하여 토큰 탈취를 방지합니다.

### 3. 비밀 키 관리

JWT 서명에 사용되는 비밀 키는 환경 변수로 관리하며, 소스 코드에 직접 포함하지 않습니다.

```
# .env 파일 예시
JWT_SECRET_KEY=your_generated_secret_key_here
```

### 4. 토큰 무효화

사용자 로그아웃이나 비밀번호 변경 시 리프레시 토큰을 데이터베이스에서 삭제하여 무효화합니다:

```python
def invalidate_refresh_tokens(user_id):
    """사용자의 모든 리프레시 토큰 무효화"""
    RefreshToken.query.filter_by(user_id=user_id).delete()
    db.session.commit()
```

### 5. 토큰 클레임 최소화

토큰에 포함되는 클레임(정보)는 필요한 최소한으로 제한합니다. 일반적으로 사용자 ID만 포함하고 기타 정보는 필요시 데이터베이스에서 조회합니다.

## JWT 디버깅

### 1. 토큰 디코딩

디버깅 목적으로 JWT 토큰을 디코드하는 방법:

```python
import jwt

def decode_token_for_debug(token):
    """디버깅용 토큰 디코드 함수"""
    try:
        # 서명 검증 없이 페이로드만 디코드
        header = jwt.get_unverified_header(token)
        payload = jwt.decode(token, options={"verify_signature": False})
        
        return {
            'header': header,
            'payload': payload
        }
    except Exception as e:
        return {'error': str(e)}
```

### 2. 토큰 상태 확인 엔드포인트

개발 환경에서 토큰 상태를 확인하는 엔드포인트:

```python
@app.route('/auth/token-info', methods=['GET'])
@jwt_required()
def token_info():
    """현재 토큰 정보 확인 (개발 전용)"""
    if not app.debug:
        return jsonify({'error': 'This endpoint is only available in debug mode'}), 403
        
    current_user_id = get_jwt_identity()
    
    return jsonify({
        'user_id': current_user_id,
        'expires_in': get_jwt_remaining_lifetime(),
    }), 200
```

## 단계별 인증 과정

### 1. 회원가입
1. 사용자가 회원가입 양식을 작성하고 제출
2. 서버에서 비밀번호 해싱 후 사용자 정보 저장
3. 성공 응답 반환

### 2. 로그인
1. 사용자가 로그인 양식을 작성하고 제출
2. 서버에서 사용자 검증 후 액세스 토큰과 리프레시 토큰 생성
3. 토큰과 함께 사용자 정보 반환
4. 클라이언트에서 토큰을 안전하게 저장

### 3. 인증된 요청
1. 클라이언트에서 API 요청 시 헤더에 액세스 토큰 포함
2. 서버에서 토큰 검증 후 요청 처리
3. 인증 실패 시 401 응답 반환

### 4. 토큰 갱신
1. 액세스 토큰 만료 시 클라이언트에서 리프레시 토큰으로 갱신 요청
2. 서버에서 리프레시 토큰 검증 후 새 액세스 토큰 생성
3. 새 액세스 토큰 반환

### 5. 로그아웃
1. 클라이언트에서 저장된 토큰 삭제
2. 서버에 로그아웃 요청 (선택적)
3. 서버에서 사용자의 리프레시 토큰 무효화
