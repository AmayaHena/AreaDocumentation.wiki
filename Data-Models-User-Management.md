# Data Models User Management

Data models is a page to explain the format of data received on/by the server.

On this page you can find data models of the following models:
- [Login Response](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Data-Models-User-Management#login-response)
- [Register Response](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Data-Models-User-Management#register-response)

# Login Response

Description:
Information about a successful login.

Format:
```json
{
  "login": "$RVlogin",
  "username": "$RVusername",
  "token": "$RVtoken",
  "Area": "$RVarea"
}
```

Description of right values:
```
RVlogin:
Definition: tells if the login is successful
Value: true OR false

RVusername:
Definition: username of the user tried to login
Value: string

RVtoken:
Definition: Given value by the server used to identify the account on requests
Value: JWT

RVarea:
Definition: Data Model wich contains all the information about the user
Value: UserInfo Data Model
```

[Definition of UserInfo](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Data-Models-User-Info#userinfo)

# Register Response

Description:
Information about successful registration.

Format:
```json
{
  "created": "$RVcreated",
  "username": "$RVusername",
  "token": "$RVtoken",
  "Area": "$RVarea"
}
```

Description of right values:
```
RVcreated:
Definition: tells if the user as been created in the database
Value: true OR false

RVusername:
Definition: username of the user tried to login
Value: string

RVtoken:
Definition: Given value by the server used to identify the account on requests
Value: JWT

RVarea:
Definition: Data Model wich contains all the information about the user
Value: UserInfo Data Model
```

[Definition of UserInfo](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Data-Models-User-Info#userinfo)