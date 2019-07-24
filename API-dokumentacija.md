# Krajnje tacke API-ja

## Rad sa porukama:

1. ### Kreiraj poruku (POST):
* primjer: "https://localhost:8080/api/messages"
* request body:
```
{  
	"text": "asdasd",  
	"title": "12312312"  
} 
```
* response body:
```
{
    "title": "12312312",
    "text": "asdasd",
    "id": 6,
    "created_at": "2019-07-24T09:59:22.206+0000"
}
```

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

* primjer: "https://localhost:8080/api/message/1"
5. ### Izbrisi odredjenu poruku (DELETE) 
* "/api/messages/{id}"
* primjer: "https://localhost:8080/api/messages/1"
* response: prazan response body i 204 status code

