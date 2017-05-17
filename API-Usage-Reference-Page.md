The API has multiple references regarding main features and Entity-specific features.

# Common features
## Accessing the API
API Access is obtained through HTTP Requests, main Methods are GET and POST.

To access API features, simply send a request to `{{yourserver.online}}/{{entity}}/{{feature}}`.

Each entity and feature can (obviously) change.

## Register and Login
Registration and Login of an Entity is obtained by sending a request to

`{{yourlogicalserver.online}}/{{entity}}/register` or `{{yourlogicalserver.online}}/{{entity}}/auth`

for reference check out Models package in the source.

### Example of request

URL : `{{yoursite.online}}/developer/register` or `{{yoursite.online}}/developer/auth`
```
Email : custom@email.org
Password  : secret_password
```
### Example of response:
```
SessionToken : SHA512 Session Token connected to the session
```
If some error occurred an ErrorMessage response is sent.

NOTE: Register and login take exactly same params in this implementation.

# Developer features
## Adding and Removing API Tokens
API Tokens allow a developer to register an APP in the network to use API
A token generator has been included in a separate repository and a default master generator added to the DB dump.

To Generate a token send a request to
`{{yourserver.online}}/dev/api_token/add`

Required params:
```
  DeveloperID int
  SessionToken String
```

To remove a token send a request to
`{{yourserver.online}}/dev/api_token/drop`

Required params:
```
  DeveloperID int
  SessionToken String
```

To get a list of tokens for a developer:
`{{yourserver.online}}/dev/api_token/drop`

Required params:
```
  DeveloperID int
  SessionToken String
```

# Game Owner features
You can obtain a list of games uploaded by an owner by sending a request to
`{{yourserver.online}}/owner/game/list`

Required params:
```
  OwnerID int
  SessionToken String
```

You can add a game by sending a request to
`{{yourserver.online}}/owner/game/add`

Required params:
```
  OwnerID int

  Name String
  Description String
  MaxPlayers int

  SessionToken String
```

You can remove a game uploaded by an owner by sending a request to
`{{yourserver.online}}/owner/game/remove`

Required params:
```
  OwnerID int
  GameID int
  SessionToken String
```

# User features
You can obtain a list of games by sending a request to
`{{yourserver.online}}/user/game/list/all`

Required params:
```
  UserID int
  SessionToken String
```
You can obtain a list of enabled games by sending a request to
`{{yourserver.online}}/user/game/list/enabled`

Required params:
```
  UserID int
  SessionToken String
```

You can enable or disable games by sending a request to
`{{yourserver.online}}/game/action`

Required params:
```
  UserID int
  SessionToken String
  Enabled boolean
```