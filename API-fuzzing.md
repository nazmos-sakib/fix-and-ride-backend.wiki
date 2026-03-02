```
curl -k -v -X POST https://192.168.1.143:9090/api/user/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"cena@fix.com","password":"password123"}'
```