# API Endpoint Fuzzing Report – Fix-and-Ride Web Application

API endpoint fuzzing is a well-known security testing technique. It refers to finding vulnerabilities, crashes, or unintended behavior in an API endpoint by sending a large number of unexpected, malformed, random, or extreme inputs. Fuzzing systematically explores how an application behaves under abnormal or malicious input conditions.

Fix-and-Ride uses a modern decoupled architecture where the frontend and backend communicate only through **RESTful APIs**. This separation improves scalability but also facilitates attacks via API endpoints.

Using **Burp Suite** as the primary testing tool, multiple fuzzing strategies were applied: input fuzzing, parameter tampering, authentication token manipulation, and Insecure Direct Object Reference (**IDOR**) testing.

**Conclusion**: While authentication and validation mechanisms are largely effective, certain logical and access-control weaknesses can still be identified through systematic fuzzing.

The application was deployed locally and proxied through Burp Suite for interception and fuzz testing.

## 1. Importance of API Endpoint Fuzzing

API endpoint fuzzing is important for several reasons:

- **Exposure of backend logic** — APIs directly expose internal logic
- **Authentication bypass attempts** — JWT manipulation or header tampering
- **Authorization flaws (RBAC errors)** — Improper role enforcement
- **Business logic abuse** — Manipulating booking costs or user identifiers
- **Input validation weaknesses** — Oversized payloads, invalid formats

Even when using frameworks like **Spring Security** and **Hibernate validation**, misconfigurations or logical gaps may remain exploitable.

## 2. System Architecture and Environment Setup

The Fix-and-Ride application follows a client-server architecture:

- **Frontend**: Pure JavaScript, HTML, CSS
- **Backend**: Spring Boot (MVC architecture)
- **Security**: Spring Security with JWT authentication
- **Database**: JPA/Hibernate with relational DB

**Authentication Flow**:
- Access token: `Authorization: Bearer <token>`
- HTTP-only refresh token cookie

## 3. API Endpoints

### User Authentication
- `POST /api/user/auth/signup`
- `POST /api/user/auth/login`
- `POST /api/user/auth/refresh`
- `POST /api/user/auth/logout`
- `GET  /api/user/auth/me`

### User Booking
- `POST /api/user/booking/create`
- `GET  /api/user/booking/my`
- `GET  /api/user/booking/{id}`

### Admin
- `POST /api/admin/login`
- `POST /api/admin/booking/{id}/status`

**Additional endpoints discovered**:
- `/api/user/service/{keyName}`
- `/api/user/service/{keyName}/price`
- `/api/user/service/confirm-booking`

## 4. Tools Used

The assessment was conducted using **Burp Suite**.

- Configured as an intercepting proxy between browser and backend API
- **Intruder** module → used for fuzzing operations
- **Repeater** → used for manual payload manipulation

## 5. Types of Fuzzing Conducted

1. Input Fuzzing – malformed JSON and oversized strings
2. Parameter Tampering – modifying `userEmail` and `cost` fields
3. JWT Manipulation Testing – altering token claims
4. IDOR Testing – accessing other users’ booking IDs
5. Role Escalation Testing – modifying JWT role claim

## 6. Methodology – Fuzzing Process

### 6.1 Input Fuzzing – Signup Endpoint

**Target**: `POST https://localhost:9090/api/user/auth/signup`

**Normal request**:
```bash
curl -k -v -X POST https://192.168.1.143:9090/api/user/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"firstName": "John", "lastName": "Doe", "address": "Street 1", "houseNo": "10A", "post": "12345", "city": "Berlin", "email":"jonny@test.com","password":"SecurePass123"}'
```
result: `HTTP/1.1 201 created`

Fuzzed example:
```bash
curl -k -v -X POST https://192.168.1.111:9090/api/user/auth/signup \
  -H "Content-Type: application/json" \
  -d '{  "firstName": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",  "lastName": "\'' OR 1=1 --",  "address": "",  "houseNo": null,  "post": "!!!",  "city": "%%%%", "email": "invalid-email",  "password": ""}'
```

result: 
```bash
< HTTP/1.1 401
<
    { "error": "Unauthorized" }
```

![signup-fuzzing](screenshots/signup-fuzzing.png)


**Observation**: 
 - Bean Validation annotations (@NotBlank, @Email, etc.) correctly rejected malformed input. 
 - No SQL injection was possible due to JPA parameterized queries.

### 6.2 Parameter Tampering – Booking Creation

**Target**: `POST https://192.168.1.111:9090/api/user/booking/create`

**Normal booking data (example values)**:  
```json
{
  "serviceId": "S1",
  "serviceName": "Taxi",
  "userEmail": "user@test.com",
  "startDate": "2026-01-10",
  "startTime": "10:00",
  "endDate": "2026-01-10",
  "endTime": "12:00",
  "cost": "100"
}
```

**Tampered example values**:  
```json
{
  "serviceId": "S1",
  "serviceName": "Cleaning",
  "userEmail": "victim@test.com",
  "startDate": "2026-01-10",
  "startTime": "10:00",
  "endDate": "2026-01-10",
  "endTime": "12:00",
  "cost": "1"
}
```

**Observation**:  
The backend validates userEmail against the authenticated user (principal). Requests are rejected if they do not match.  
However, the cost field is client-controlled → price manipulation is possible unless the server re-calculates the cost.

### 6.3 IDOR Testing (Booking Retrieval)

**Target**: GET https://localhost:9090/api/user/booking/{id}

Tested sequential IDs via Burp Intruder (e.g. 1001, 1002, 1003, …)

**Observation**: Ownership is validated when retrieving booking details from the database. Therefore, no Insecure Direct Object Reference (IDOR) vulnerability exists.

### 6.4 JWT Role Manipulation

**Original token claims (example)**:  
```json
{
  "sub": "user@test.com",
  "role": "USER"
}
```

**Locally modified claims (attempted)**:  
```json
{
  "sub": "user@test.com",
  "role": "ADMIN"
}
```
**Result**: Modification failed due to HMAC signature validation in JwtService. Privilege escalation is prevented unless the secret key is weak or has been leaked.

## 7. Results

| Vulnerability Type    | Result                                                  |
|-----------------------|---------------------------------------------------------|
| SQL Injection         | Not exploitable due to JPA parameterization             |
| Input Validation      | Properly enforced with Bean Validation                  |
| JWT Tampering         | Prevented via HMAC signature verification               |
| IDOR                  | No risk — ownership is validated                        |
| Price Manipulation    | Possible if cost is not recalculated server-side        |










```bash
curl -k -v -X POST https://192.168.1.143:9090/api/user/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"cena@fix.com","password":"password123"}'
```