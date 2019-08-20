# Welcome-bot API

## Message operations:

1. ### Creating message (POST):
* example: "https://localhost:8080/api/messages"
***
* request body:
```
{  
	"text": "asdasd",  
	"title": "12312312"  
} 
```
***
* response body:
```
{
    "title": "12312312",
    "text": "asdasd",
    "id": 6,
    "created_at": "2019-07-24T09:59:22.206+0000"
}
```
* response header: 
***
2. ### Dohvati sve poruke (GET):
* "/api/messages"
* primjer: "https://localhost:8080/api/messages"
* response body: 
```
{
    "content": [
        {
            "title": "asd",
            "text": "1111",
            "id": 1,
            "created_at": "2019-07-24T06:57:54.000+0000"
        },
        {
            "title": "1231231231",
            "text": "123123",
            "id": 2,
            "created_at": "2019-07-24T06:57:59.000+0000"
        }
    ],
    "pageable": {
        "sort": {
            "unsorted": true,
            "sorted": false,
            "empty": true
        },
        "offset": 0,
        "pageSize": 20,
        "pageNumber": 0,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 1,
    "totalElements": 6,
    "last": true,
    "number": 0,
    "sort": {
        "unsorted": true,
        "sorted": false,
        "empty": true
    },
    "size": 20,
    "first": true,
    "numberOfElements": 6,
    "empty": false
}
```
3. ### Dohvati određenu poruku (GET):
* "/api/messages/{id}
* primjer: "https://localhost:8080/api/messages/1" 
* response body: 
```
{
    "title": "asd",
    "text": "1111",
    "id": 1,
    "created_at": "2019-07-24T06:57:54.000+0000"
}
```
4. ### Apdejtuj određenu poruku (PUT)
* "/api/messages/{id}"
* primjer: "https://localhost:8080/api/messages/1"
* request body:
```
{
	"text": "izmjenjen tekst",
	"title": "title poruke"
}
``` 
* response body:
```
{
    "title": "title poruke",
    "text": "izmjenjen tekst",
    "id": 1,
    "created_at": "2019-07-24T06:57:54.000+0000"
}
```

5. ### Izbrisi odredjenu poruku (DELETE) 
* "/api/messages/{id}"
* primjer: "https://localhost:8080/api/messages/1"
* response: prazan response body i 204 status code
* brise sve triggere i scheduale koji su vezani za poruku


## Rad sa triggerima:

1. ### Kreiraj triger (POST):
* primjer: "https://localhost:8080/api/triggers"
* request body:
```
{
	"channel": "channel one",
	"triggerType": "on chanel join",
	"active": "true",
	"messageId": "5"
}
```
* response body:
```
{
    "triggerId": 36,
    "channel": "channel one",
    "triggerType": "on chanel join",
    "active": true,
    "message": {
        "title": "12312312",
        "text": "asdasd",
        "id": 5,
        "created_at": "2019-07-24T07:52:12.000+0000"
    }
}
```

2. ### Dohvati sve triggere (GET):
* "/api/triggers"
* primjer: "https://localhost:8080/api/triggers"
* response body: 
```
{
    "content": [
        {
            "triggerId": 36,
            "channel": "channel one",
            "triggerType": "on chanel join",
            "active": true,
            "message": {
                "title": "12312312",
                "text": "asdasd",
                "id": 5,
                "created_at": "2019-07-24T07:52:12.000+0000"
            }
        }
    ],
    "pageable": {
        "sort": {
            "sorted": false,
            "unsorted": true,
            "empty": true
        },
        "offset": 0,
        "pageSize": 20,
        "pageNumber": 0,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 1,
    "totalElements": 7,
    "last": true,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "size": 20,
    "first": true,
    "numberOfElements": 7,
    "empty": false
}
```
3. ### Dohvati određeni trigger (GET):
* "/api/triggers/{id}
* primjer: "https://localhost:8080/api/triggers/1" 
* response body: 
```
{
    "triggerId": 36,
    "channel": "channel one",
    "triggerType": "on chanel join",
    "active": true,
    "message": {
        "title": "12312312",
        "text": "asdasd",
        "id": 5,
        "created_at": "2019-07-24T07:52:12.000+0000"
    }
}
```
4. ### Izmjeni određeni trigger (PUT)
* "/api/triggers/{id}"
* primjer: "https://localhost:8080/api/triggers/1"
* request body:
```
{
	"channel": "izmjenjen channel",
	"triggerType": "on chanel join",
	"active": "true",
	"messageId": "1"
}
``` 
* response body:
```
{
    "triggerId": 1,
    "channel": "izmjenjen channel",
    "triggerType": "on chanel join",
    "active": true,
    "message": {
        "title": "12312312",
        "text": "asdasd",
        "id": 1,
        "created_at": "2019-07-24T11:22:27.000+0000"
    }
}
```

5. ### Izbrisi odredjeni trigger (DELETE) 
* "/api/triggers/{id}"
* primjer: "https://localhost:8080/api/triggers/1"
* response: prazan response body i 204 status code


## Rad sa schedualima:

1. ### Kreiraj schedules (POST):
* primjer: "https://localhost:8080/api/schedules"
* datum je u ovom slucaju proslijeđen kao: `new Date().toISOString()`
* request body: 
```
{
	"active": true,
	"repeat": true,
	"messageId": "1",
	"runAt": "2019-07-25T11:03:40.356Z"
}
```
* response body:
```
{
    "id": 1,
    "active": true,
    "repeat": true,
    "runAt": "2019-07-25T11:03:40.356+0000",
    "message": {
        "id": 1,
        "title": "123123123",
        "text": "123123123123123",
        "created_at": "2019-07-25T13:22:40.000+0000"
    }
}
```

2. ### Dohvati sve schedules (GET):
* "/api/schedules"
* primjer: "https://localhost:8080/api/schedules"
* response body: 
```
{
    "content": [
        {
            "id": 1,
            "active": true,
            "repeat": true,
            "runAt": "2019-07-25T11:03:40.000+0000",
            "message": {
                "id": 1,
                "title": "123123123",
                "text": "123123123123123",
                "created_at": "2019-07-25T13:22:40.000+0000"
            }
        }
    ],
    "pageable": {
        "sort": {
            "unsorted": true,
            "sorted": false,
            "empty": true
        },
        "offset": 0,
        "pageNumber": 0,
        "pageSize": 20,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 1,
    "totalElements": 1,
    "last": true,
    "number": 0,
    "sort": {
        "unsorted": true,
        "sorted": false,
        "empty": true
    },
    "size": 20,
    "first": true,
    "numberOfElements": 1,
    "empty": false
}
```
3. ### Dohvati određeni schedules (GET):
* "/api/schedules/{id}
* primjer: "https://localhost:8080/api/schedules/1" 
* response body: 
```
{
    "id": 1,
    "active": true,
    "repeat": true,
    "runAt": "2019-07-25T11:03:40.000+0000",
    "message": {
        "id": 1,
        "title": "123123123",
        "text": "123123123123123",
        "created_at": "2019-07-25T13:22:40.000+0000"
    }
}
```
4. ### Izmjeni određeni trigger (PUT)
* "/api/schedules/{id}"
* primjer: "https://localhost:8080/api/schedules/1"
* request body:
```
{
	"active": true,
	"repeat": false,
	"messageId": "1",
	"runAt": "2020-07-25T11:03:40.356Z"
}
``` 
* response body:
```
{
    "id": 1,
    "active": true,
    "repeat": false,
    "runAt": "2020-07-25T11:03:40.356+0000",
    "message": {
        "id": 1,
        "title": "123123123",
        "text": "123123123123123",
        "created_at": "2019-07-25T13:22:40.000+0000"
    }
}
```

5. ### Izbrisi odredjeni schedules (DELETE) 
* "/api/schedules/{id}"
* primjer: "https://localhost:8080/api/schedules/1"
* response: prazan response body i 204 status code


