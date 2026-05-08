# MyFirst-Spring-Boot
Dự án của công ty
# 🏗️ Cấu trúc Backend — employee-managecty

## Tổng quan

Backend được xây dựng bằng **Spring Boot 2.7.8** + **Java 17**, theo kiến trúc **RESTful API** phân lớp chuẩn. Ứng dụng chạy trên cổng **8085**, kết nối **MySQL** qua HikariCP và xác thực bằng **JWT**.

---

## Stack công nghệ

| Thành phần | Công nghệ |
|---|---|
| Framework | Spring Boot 2.7.8 |
| Ngôn ngữ | Java 17 |
| Database | MySQL 8.0.32 |
| ORM | Spring Data JPA + Hibernate |
| Connection Pool | HikariCP 5.0.1 |
| Migration DB | Flyway |
| Auth | JWT (Auth0 `java-jwt 4.0.0`) + Spring Security |
| Code generation | Lombok, MapStruct 1.5.3 |
| Build tool | Maven |

---

## Cấu trúc thư mục

```
04.Back-end/
├── pom.xml                         # Maven dependencies
├── setup-database.sql              # Script tạo DB thủ công
└── src/main/
    ├── resources/
    │   ├── config/
    │   │   ├── application.yaml          # Config chung (port 8085, JPA, Flyway)
    │   │   ├── application-dev.yaml      # Config dev (DB credentials, logging)
    │   │   └── application-prod.yaml     # Config production
    │   └── db/migration/                 # Flyway SQL migration scripts
    └── java/com/luvina/la/
        ├── MainApplication.java          # Entry point
        ├── config/                       # Cấu hình ứng dụng
        ├── controller/                   # REST Controllers (API layer)
        ├── service/                      # Business Logic (interfaces)
        │   └── impl/                     # Service implementations
        ├── repository/                   # Data Access Layer (Spring Data JPA)
        ├── entity/                       # JPA Entities (ánh xạ bảng DB)
        ├── dto/                          # Data Transfer Objects (query result mapping)
        ├── payload/                      # Request/Response models
        ├── mapper/                       # MapStruct mappers
        └── exception/                    # Global exception handler
```

---

## Kiến trúc phân lớp

```
HTTP Request
     │
     ▼
┌──────────────────────────────────────┐
│  Security Layer (JWT Filter + CORS)  │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│         Controller Layer             │  ← Nhận request, gọi Service
│  AuthController, EmployeeController  │
│  DepartmentController, HomeController│
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│          Service Layer               │  ← Business logic, Validation
│  EmployeeServiceImpl                 │
│  DepartmentServiceImpl               │
│  CertificationServiceImpl            │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│         Repository Layer             │  ← Truy vấn DB (Spring Data JPA)
│  EmployeeRepository                  │
│  EmployeeCertificationRepository     │
│  DepartmentRepository                │
│  CertificationRepository             │
└──────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────┐
│    MySQL Database (user-manage)      │
│  employees, departments,             │
│  certifications, employees_certif... │
└──────────────────────────────────────┘
```

---

## API Endpoints

### 🔐 Auth — `AuthController`
| Method | Path | Mô tả |
|---|---|---|
| `POST` | `/login` | Đăng nhập, trả về JWT token |
| `GET/POST` | `/test-auth` | Kiểm tra token hợp lệ |

### 👥 Employee — `EmployeeController`
| Method | Path | Screen | Mô tả |
|---|---|---|---|
| `GET` | `/employee` | ADM002 | Danh sách nhân viên (filter + sort + phân trang) |
| `GET` | `/employee/{employeeId}` | ADM003 | Chi tiết nhân viên |
| `DELETE` | `/employee/{employeeId}` | ADM003 | Xóa nhân viên |
| `POST` | `/employee/validate` | ADM004 | Validate dữ liệu (không INSERT) |
| `POST` | `/employee` | ADM005 | Thêm mới nhân viên |
| `PUT` | `/employee` | ADM005-Edit | Cập nhật nhân viên |

### 🏢 Department — `DepartmentController`
| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/departments` | Lấy danh sách phòng ban |

### 📜 Certification — `CertificationController`
| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/certifications` | Lấy danh sách chứng chỉ |

---

## Database Schema

### Bảng `employees`
| Column | Type | Mô tả |
|---|---|---|
| `employee_id` | BIGINT PK AUTO_INCREMENT | ID nhân viên |
| `department_id` | BIGINT FK | ID phòng ban |
| `employee_name` | VARCHAR(255) NOT NULL | Tên nhân viên |
| `employee_name_kana` | VARCHAR(255) | Tên Kana (tiếng Nhật) |
| `employee_birth_date` | DATE | Ngày sinh |
| `employee_email` | VARCHAR(255) NOT NULL | Email |
| `employee_telephone` | VARCHAR(50) | Số điện thoại |
| `employee_login_id` | VARCHAR(50) UNIQUE NOT NULL | Username đăng nhập |
| `employee_login_password` | VARCHAR(255) | Mật khẩu (BCrypt) |
| `employee_role` | INT NOT NULL | 0=Admin, 1=User |

Quan hệ: `employees` ←ManyToOne→ `departments`  
Quan hệ: `employees` ←OneToMany→ `employees_certifications` ←ManyToOne→ `certifications`

---

## Bảo mật (Security)

```
config/
├── Constants.java              # JWT_SECRET, JWT_EXPIRATION, endpoints
├── SecurityConfiguration.java # Spring Security: Filter Chain, CORS, BCrypt
└── jwt/
    ├── JwtTokenProvider.java   # Tạo & xác thực JWT token
    ├── JwtTokenFilter.java     # Filter kiểm tra token mỗi request
    ├── AuthEntryPoint.java     # Xử lý 401 Unauthorized
    ├── AuthUserDetails.java    # UserDetails wrapper
    └── UserDetailsServiceImpl  # Load user từ DB theo username
```

**Luồng xác thực:**
1. Client `POST /login` với username/password
2. `AuthController` → `AuthenticationManager.authenticate()`
3. `UserDetailsServiceImpl` load user từ DB, so sánh BCrypt password
4. Thành công → `JwtTokenProvider.generateToken()` → trả về Bearer token
5. Mọi request tiếp theo: `JwtTokenFilter` extract & validate token trước khi vào controller

**JWT config:**
- Secret: `"Luvina-Academe"` (HMAC512)
- Expiration: `160 * 60 * 60` giây ≈ 160 giờ (~6.7 ngày)

**CORS:** Cho phép tất cả origins (`IS_CROSS_ALLOW = true`)

**Public endpoints:** `/`, `/login/**`, `/error/**`

---

## Config & Profiles

| Profile | Mặc định | DB URL |
|---|---|---|
| `dev` | ✅ active | `jdbc:mysql://localhost:3306/user-manage` |
| `prod` | ❌ | Cấu hình riêng |

**Dev DB credentials:**
- Username: `root`
- Password: `LA.luvina1234`
- Pool size: 20 connections max

---

## Luồng xử lý nghiệp vụ điển hình

### Thêm nhân viên (ADM004 → ADM005)
```
1. [ADM004] FE gọi POST /employee/validate
   → Service validate: loginId trùng? departmentId tồn tại? certId tồn tại?
   → Trả lỗi nếu có, không INSERT

2. [ADM005] FE xác nhận → gọi POST /employee
   → Service validate lại toàn bộ
   → INSERT employees
   → INSERT employees_certifications (nếu có chứng chỉ)
   → Rollback nếu lỗi DB (ER015)
   → Trả về {code:200, employeeId, message:"MSG001"}
```

### Cập nhật nhân viên
```
PUT /employee (body có employeeId)
→ Service validate + UPDATE employees
→ DELETE cert cũ → INSERT cert mới
→ Rollback nếu lỗi (ER015)
→ Trả về {code:200, employeeId, message:"MSG002"}
```

---

## Payload / Response format

Tất cả response đều có field `code`:
- `code: 200` → Thành công
- `code: 500` → Lỗi (nghiệp vụ hoặc hệ thống)

Lỗi trả về dạng:
```json
{
  "code": 500,
  "errors": [
    { "code": "ER003", "params": [] }
  ]
}
```

