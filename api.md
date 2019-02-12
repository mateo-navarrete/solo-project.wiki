## API Endpoints

### SESSION:
 ``` 
GET /api/session
=> login  

DELETE /api/session
=> logout
```  

### USERS:
```
POST /api/users
=> add new user 

GET /api/users/:id
=> get user 
 
PATCH /api/users/:id
=> update user  

DELETE /api/users/:id
=> delete user 
```  

### UNITS:
```
GET /api/units
=> get all units

GET /api/users/:id/units
=> get all usersunits

GET /api/users/:id/units/:id
=> get specific usersunits

PATCH /api/users/:id/units/:id
=> update specific usersunits
```  

### SKILLS:
```
GET /api/units/:id/skills
=> get all skills of specific unit

GET /api/users/:id/units/:id/skills
=> get all usersskills of specific unit

GET /api/users/:id/units/:id/skills/:id
=> get specific usersskills of specific unit

PATCH /api/users/:id/units/:id/skills/:id
=> update specific usersskills of specific unit
```  

### QUESTS:
```
GET /api/units/:id/skills/quests
=> get all usersquests of specific skill of specific unit

GET /api/users/:id/units/:id/skills/quests
=> get all usersquests of specific skill of specific unit

GET /api/users/:id/units/:id/skills/quests/:id
=> get specific usersquest of specific skill of specific unit

PATCH /api/users/:id/units/:id/skills/quests/:id
=> update specific usersquest of specific skill of specific unit
```  

## Routes

```
/        => landing
/new     => form
/login   => form
/logout  => form
```
```
/units
=> profile & unit tech tree
```
```
/:unit_name/skills
=> skill tree 
```
```
/:unit_name/:skill_name/quests
=> quests 
```
```
/:unit_name/:skill_name/:quest_name/:chapter_name
=> quest chapter 
```
```
/:unit_name/:skill_name/:quest_name/:chapter_name/lesson
=> quest chapter lesson 
```