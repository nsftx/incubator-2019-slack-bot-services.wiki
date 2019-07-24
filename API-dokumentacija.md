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
* "/api/message/{id}
* primjer: "https://localhost:8080/api/message/1" 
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
* "/api/message/{id}"
* primjer:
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
* "/api/message/{id}"
* primjer: "https://localhost:8080/api/message/1"

## Rad sa porukama sa upotrebom korisnika (usera) NEMOJ KORISTIT, NEMA GA: 
NEMOJ JOS KORISTIT

1. ### Korisnik kreira poruku (POST):
* primjer: "api/{userId}/message"

2. ### Dohvati sve poruke određenog korisnika (GET):
* "/api/{userId}/message"
* primjer: ""https://localhost:8080/api/1/message

3. ### Dohvati određenu poruku određenog korisnika (GET):
* "/api/{userId}/message/{messageId}"
* primjer: ""https://localhost:8080/api/1/message/1"

4. ### Apdejtuj određenu poruku određenog usera(PUT)
* "/api/{userId}/message/{messageId}"
* primjer: ""https://localhost:8080/api/1/message/1"

5. ### Izbrisi odredjenu poruku određenog korisnika(DELETE) 
* "/api/{userId}/message/{messageId}"
* primjer: ""https://localhost:8080/api/1/message/1"


