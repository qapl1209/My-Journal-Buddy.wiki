# Objects JSON Definitions
## User
Field | Type 
--- | --- 
id | int
username | str
password | str
email | str
## Entry
Field | Type 
--- | --- 
id | int
owner_id | int
favorited | bool
title | str
body | str
datetime | DateTime
mood | int
lock | bool

# Authentication
## Register 
```POST``` ```/api/auth/register/``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Body | username | str | yes
Body | password | str  | yes
Body | email | str  | yes

**Example JSON Body:**
```
{
    "username" : "user",
    "password" : "changeme",
    "email" : "user@example.com"
}
```
\
**Example Success Response**
```
{
    "msg": "You have successfully registered"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | --- 
400 | Bad Request | Account or email already exists!
400 | Bad Request | Invalid email address!
400 | Bad Request | Username must contain only characters and numbers!
400 | Bad Request | Please fill out the form!


## Login
```POST``` ```/api/auth/login/```

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Body | username | str | yes
Body | password | str  | yes

**Example JSON Body:**
```
{
    "username" : "user",
    "password" : "changeme"
}
```
\
**Success Response**
```
{
    "access_token": "ACCESS_TOKEN_HERE",
    "refresh_token": "REFRESH_TOKEN_HERE"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Incorrect username/password

## Logout 
```DELETE``` ```/api/auth/logout``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Access or Refresh Token | str | yes

**Example Header:**
```
{
    "Authorization" : "Bearer <ACCESS_TOKEN | REFRESH_TOKEN>"
}
```
\
**Success Response**
```
{
    "msg": "(Access | Refresh) Token successfully revoked"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired

## Refresh 
```POST``` ```/api/auth/refresh``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Refresh Token | str | yes

**Example Header:**
```
{
    "Authorization" : "Bearer <REFRESH_TOKEN>"
}
```
\
**Success Response**
```
{
    "access_token": "ACCESS_TOKEN_HERE",
    "refresh_token": "REFRESH_TOKEN_HERE"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired

***

# Entries
## Create Entry 
```POST``` ```/api/entries/``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Fresh Access Token | str | yes
Body | title | str | yes
Body | body | str | yes
Body | favorite | bool | no

**Example JSON Body:**
```
{
    "title" : "My First Entry",
    "body" : "I'm Happy",
    "favorite" : true
}
```
\
**Success Response**
```
{
    "msg": "Entry creation successful"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired
400 | Bad Request | Entry for today already exists

## Edit Entry 
```PUT``` ```/api/entries/``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Fresh Access Token | str | yes
Body | title | str | yes
Body | body | str | yes
Body | favorite | bool | no
Body | lock | bool | no

**Example JSON Body:**
```
{
    "title" : "My Updated First Entry",
    "body" : "I'm Sad",
    "favorite" : false,
    "lock" : true
}
```
\
**Success Response**
\
Here, -10 indicates that the entry was not locked. Otherwise, the mood prediction is returned.
```
{
    "msg": "Entry successfully edited",
    "mood": -10
}
```
```
{
    "msg": "Entry successfully edited",
    "mood": 1
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired
403 | Forbidden | You have already locked this entry
401 | Unauthorized | Unauthorized access!
404 | Not Found | Entry does not exist!

## Get Entries 
```GET``` ```/api/entries/``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Access Token | str | yes

**Example Header:**
```
{
    "Authorization" : "Bearer <ACCESS_TOKEN>"
}
```
\
**Success Response**
```
[
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test1", "body": "hello", "datetime": "2024-01-01 00:00:00", "mood": -1, "lock": false},
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test2", "body": "hello", "datetime": "2024-01-02 00:00:00", "mood": -1, "lock": false},
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test3", "body": "hello", "datetime": "2024-01-03 00:00:00", "mood": -1, "lock": false}
]
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired

## Delete Entry 
```DELETE``` ```/api/entries/<id>``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Fresh Access Token | str | yes
Query | Entry ID | int | yes

**Example Header:**
```
{
    "Authorization" : "Bearer <ACCESS_TOKEN>"
}
```
\
**Success Response**
```
{
    "msg": "Entry successfully deleted"
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired
401 | Unauthorized | Unauthorized access!
404 | Not Found | Entry does not exist!

## Get Entry by Date 
```GET``` ```/api/entries/<date>``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Access Token | str | yes
Query | Date in format YYYY-MM-DD | str | yes

**Example Header:**
```
{
    "Authorization" : "Bearer <ACCESS_TOKEN>"
}
```
\
**Success Response**
```
{
    "id": 1, 
    "owner_id": 1, 
    "favorite": true, 
    "title": "test", 
    "body": "hello", 
    "datetime": "2024-01-01 00:00:00", 
    "mood": -1, 
    "lock": false
}
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired
404 | Not Found | Entry does not exist!

***

# Search
## Get Entry by Date Range
```GET``` ```/api/search/``` 

**Parameters**
Location | Key or Description | Type | Required
--- | --- | --- | ---
Header | Authorization - Access Token | str | yes
Body | start_date in YYYY-MM-DD | str | yes
Body | end_date in YYYY-MM-DD | str | yes

**Example JSON Body:**
```
{
    "start_date" : "2024-01-01",
    "end_date" : "2024-01-04"
}
```
\
**Success Response**
```
[
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test1", "body": "hello", "datetime": "2024-01-01 00:00:00", "mood": -1, "lock": false},
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test2", "body": "hello", "datetime": "2024-01-02 00:00:00", "mood": -1, "lock": false},
    {"id": 1, "owner_id": 1, "favorite": true, "title": "test3", "body": "hello", "datetime": "2024-01-03 00:00:00", "mood": -1, "lock": false}
]
```
\
**Error Responses**
HTTP Code | Verbose Code | Description
--- | --- | ---
401 | Unauthorized | Token has expired
