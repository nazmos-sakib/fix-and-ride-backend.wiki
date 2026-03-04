
### **Target**: signup 

`POST https://localhost:9090/api/user/auth/signup`

**Request**:
```bash
curl -k -v -X POST https://192.168.1.143:9090/api/user/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"firstName": "John", "lastName": "Doe", "address": "Street 1", "houseNo": "10A", "post": "12345", "city": "Berlin", "email":"jonny@test.com","password":"SecurePass123"}'
```
Result:  `HTTP/1.1 201 created`


### **Target**: login

`POST https://localhost:9090/api/user/auth/login `

**Request**:
```java
curl -k -v -X POST https://192.168.1.111:9090/api/user/auth/login \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -c cookies.txt \
  -d '{"email":"jonny@test.com","password":"SecurePass123"}'
```
Result: <br>
the cookie will be saved to _cookies.txt_
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb25ueUB0ZXN0LmNvbSIsInJvbGUiOiJVU0VSIiwiaWF0IjoxNzcyNTgxMDg2LCJleHAiOjE3NzI1ODE2ODZ9.jLpv0N-9JvLnhL6fDBnBxLaslm2GXrdHAgdZfbPbLH4",
    "user": {
        "id": 4,
        "username": "John Doe",
        "email": "jonny@test.com",
        "address": "Street 1",
        "houseNo": "10A",
        "post": "12345",
        "city": "Berlin",
        "role": "USER"
    }
}
```


### **Target**:  me 

`POST https://localhost:9090/api/user/auth/me `

**Request**:
```java
curl -k -v https://192.168.1.111:9090/api/user/me \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -b cookies.txt
```
the cookie can be send automatically or Manually (If You Know Its Name) 
```java
curl -k -v https://192.168.1.111:9090/api/user/me \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Cookie: refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```
Result: 
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb25ueUB0ZXN0LmNvbSIsInJvbGUiOiJVU0VSIiwiaWF0IjoxNzcyNTgxMDg2LCJleHAiOjE3NzI1ODE2ODZ9.jLpv0N-9JvLnhL6fDBnBxLaslm2GXrdHAgdZfbPbLH4",
    "user": {
        "id": 4,
        "username": "John Doe",
        "email": "jonny@test.com",
        "address": "Street 1",
        "houseNo": "10A",
        "post": "12345",
        "city": "Berlin",
        "role": "USER"
    }
}
```


### **Target**:  refresh 

`POST https://localhost:9090/api/user/auth/refresh `

**Request**:
```java
curl -k -v -X POST https://192.168.1.111:9090/api/user/auth/refresh \
  -b cookies.txt \
  -c cookies.txt
```

Result: 

```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb25ueUB0ZXN0LmNvbSIsInJvbGUiOiJVU0VSIiwiaWF0IjoxNzcyNTgxMDg2LCJleHAiOjE3NzI1ODE2ODZ9.jLpv0N-9JvLnhL6fDBnBxLaslm2GXrdHAgdZfbPbLH4",
    "user": {
        "id": 4,
        "username": "John Doe",
        "email": "jonny@test.com",
        "address": "Street 1",
        "houseNo": "10A",
        "post": "12345",
        "city": "Berlin",
        "role": "USER"
    }
}
```




