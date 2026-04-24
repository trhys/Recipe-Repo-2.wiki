# Create a user

Endpoint : ***POST /api/users***

Takes headers: NONE

Request shape : 

```
{"email": xxx, "password": xxx, "name": xxx}
```
OK Response : 204, no body 

BAD Response : 

- 500: bad request body couldn't be decoded
- 500: server authentication steps failed when hashing the password
- 500: database query failed on CreateUser()

---

# User Login

Endpoint : ***POST /api/sessions***

Takes headers: NONE

Request shape : 

```
{"email": xxx, "password": xxx}
```
OK Response : 201, sends session view model - 
```
{
        ID      uuid.UUID  `json:"id"`
        Name    string     `json:"name"`
        Email   string     `json:"email"`
        JWT     string     `json:"token"`
        RT      string     `json:"refresh_token"`
}
```

BAD Response : 

- 500: bad request body couldn't be decoded
- 404: couldn't find user from email
- 500: server auth failed when checking the password hash
- 500: auth failed to write JWT
- 500: auth failed to serve refresh token
- 401: invalid username or password

---

# Get User

Endpoint : ***GET /users/{user_id}***

Takes headers: Authorization: Bearer $token

Request shape : NONE

OK Response : 200, returns public/private depending on whether the viewer is the user - 
```
Private{
        ID              uuid.UUID       `json:"id"`
        Name            string          `json:"name"`
        Email           string          `json:"email"`
        CreatedAt       time.Time       `json:"created_at"`
        Recipes         []Recipe        `json:"recipes"`
}

Public{
        ID              uuid.UUID       `json:"id"`
        Name            string          `json:"name"`
        Recipes         []Recipe        `json:"recipes"`
}
```

BAD Response : 

- 404: invalid uuid in url
- 404: user doesn't exist or couldn't be found
- 401: bad auth from user token
- 404: failed to fetch recipes for user _// NOTE: can probably handle this error more gracefully, but for now will respond with failure_
- 500: failed to parse HTML template

---