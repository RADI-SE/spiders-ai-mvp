# API Design

## Authentication

### Login

POST /api/auth/login

Req

```json
{
  "email": "user@example.com",
  "password": "******"
}
```

Res

```json
{
  "token": "JWT_TOKEN",
  "user": {
    "id": 1,
    "name": "User"
  }
}
```