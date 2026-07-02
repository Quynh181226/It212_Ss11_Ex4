# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt đề xuất
Dưới đây là một Mega-Prompt duy nhất áp dụng cấu trúc 5 thành phần để yêu cầu AI thực hiện toàn bộ chuỗi tác vụ một cách chính xác và tự động:

```text
Đóng vai Senior QA Automation Engineer.
Nhiệm vụ: Sinh dữ liệu giả lập (Mock Data) định dạng JSON và viết mã nguồn Unit Test bằng framework JUnit 5 cho phương thức `login(String username, String password)` thuộc class `UserAuthentication`. 
Ngữ cảnh: Hệ thống E-commerce hiện chưa có sẵn cơ sở dữ liệu test (Database) nên cần dùng Mock Data. Hàm `login` giả định có logic xử lý xác thực, kiểm tra khóa tài khoản, chống SQL Injection và trả về kết quả tương ứng.
Ràng buộc:
1. Dữ liệu giả lập (Mock Data): Tạo một file JSON chứa mảng gồm đúng 5 object đại diện cho 5 kịch bản test sau: 
   - (1) Đăng nhập thành công (Thông tin đúng).
   - (2) Đăng nhập thất bại (Sai mật khẩu).
   - (3) Đăng nhập thất bại (Tài khoản bị khóa).
   - (4) Đăng nhập thất bại (Chứa mã độc SQL Injection ở username).
   - (5) Đăng nhập thất bại (Mật khẩu rỗng).
   Mỗi object trong JSON cần có các trường: `scenario` (tên kịch bản), `username`, `password`, và `expectedResult` (kết quả mong đợi bằng String, ví dụ `SUCCESS`, `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED`, `SECURITY_VIOLATION`, `BAD_REQUEST`).
2. Mã nguồn JUnit 5: Viết một class test `UserAuthenticationTest` sử dụng `@ParameterizedTest` (Data-Driven Testing) và thư viện Jackson để đọc dữ liệu từ mảng JSON trên, sau đó truyền vào hàm test.
3. Class giả định: Hãy tự tạo nhanh mã nguồn giả định cho class `UserAuthentication` và kết quả trả về của hàm `login()` (sử dụng Enum) sao cho Unit Test có thể chạy và pass toàn bộ 5 kịch bản trên.
Định dạng: Trả về kết quả theo đúng trình tự 2 phần:
- Phần 1: Khối mã (code block) JSON chứa Mock Data.
- Phần 2: Khối mã (code block) Java chứa mã nguồn JUnit 5 và class giả định. Không cần chào hỏi hay giải thích thêm.
```

## 2. Kết quả AI trả về (Minh họa)

### Phần 1: Bộ Mock Data (JSON)
```json
[
  {
    "scenario": "Đăng nhập thành công (Thông tin đúng)",
    "username": "validUser",
    "password": "correctPassword123",
    "expectedResult": "SUCCESS"
  },
  {
    "scenario": "Đăng nhập thất bại (Sai mật khẩu)",
    "username": "validUser",
    "password": "wrongPassword!",
    "expectedResult": "INVALID_CREDENTIALS"
  },
  {
    "scenario": "Đăng nhập thất bại (Tài khoản bị khóa)",
    "username": "lockedUser",
    "password": "correctPassword123",
    "expectedResult": "ACCOUNT_LOCKED"
  },
  {
    "scenario": "Đăng nhập thất bại (Chứa mã độc SQL Injection ở username)",
    "username": "admin' OR '1'='1",
    "password": "anyPassword",
    "expectedResult": "SECURITY_VIOLATION"
  },
  {
    "scenario": "Đăng nhập thất bại (Mật khẩu rỗng)",
    "username": "validUser",
    "password": "",
    "expectedResult": "BAD_REQUEST"
  }
]
```

### Phần 2: Mã nguồn JUnit 5 Test Case (Java)
```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.InputStream;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

// 1. Giả định Enum kết quả trả về của quá trình đăng nhập
enum LoginResult {
    SUCCESS, INVALID_CREDENTIALS, ACCOUNT_LOCKED, SECURITY_VIOLATION, BAD_REQUEST
}

// 2. Giả định Class cần test
class UserAuthentication {
    public LoginResult login(String username, String password) {
        if (password == null || password.trim().isEmpty()) {
            return LoginResult.BAD_REQUEST;
        }
        if (username != null && (username.contains("'") || username.toUpperCase().contains("OR "))) {
            return LoginResult.SECURITY_VIOLATION;
        }
        if ("lockedUser".equals(username)) {
            return LoginResult.ACCOUNT_LOCKED;
        }
        if ("validUser".equals(username) && "correctPassword123".equals(password)) {
            return LoginResult.SUCCESS;
        }
        return LoginResult.INVALID_CREDENTIALS;
    }
}

// 3. Lớp DTO để ánh xạ dữ liệu từ JSON
class LoginTestCase {
    public String scenario;
    public String username;
    public String password;
    public LoginResult expectedResult;
}

// 4. Class Unit Test chính
public class UserAuthenticationTest {

    private UserAuthentication userAuth;

    @BeforeEach
    void setUp() {
        userAuth = new UserAuthentication();
    }

    // Hàm đọc mock data từ file JSON (giả định file tên là login-test-cases.json đặt trong src/test/resources)
    static Stream<LoginTestCase> provideLoginTestCases() throws Exception {
        ObjectMapper mapper = new ObjectMapper();
        InputStream is = UserAuthenticationTest.class.getResourceAsStream("/login-test-cases.json");
        List<LoginTestCase> cases = mapper.readValue(is, new TypeReference<List<LoginTestCase>>() {});
        return cases.stream();
    }

    @ParameterizedTest(name = "[{index}] {0}")
    @MethodSource("provideLoginTestCases")
    @DisplayName("Kiểm thử phương thức login với 5 kịch bản Mock Data")
    void testLoginWithMockData(LoginTestCase testCase) {
        // Thực thi hàm login
        LoginResult actualResult = userAuth.login(testCase.username, testCase.password);
        
        // Assert kết quả mong đợi
        assertEquals(testCase.expectedResult, actualResult, 
                "Fail tại kịch bản: " + testCase.scenario);
    }
}
```