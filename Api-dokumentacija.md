# Krajnje tacke API-ja

## Rad sa korisnicima

1. ### Kreiraj korisnika (POST):
* primjer: "https://localhost:8080/api/user"
2. ### Dohvati sve korisnike (GET):
* "/api/user"
3. ### Dohvati određenog korisnika (GET):
* "/api/user/{userId}
* primjer: "https://localhost:8080/api/user/1" 
4. ### Apdejtuj određenog korisnika (PUT)
* "/api/user/{userId}"
* primjer: "https://localhost:8080/api/user/1"
5. ### Izbrisi odredjenog korisnika (DELETE) 
* "/api/user/{userId}"
* primjer: "https://localhost:8080/api/message/1"

Rad sa porukama u trenutnoj fazi je moguc sa i bez "usera"

## Rad sa porukama bez upotrebe korisnika (usera):

1. ### Kreiraj poruku (POST):
* primjer: "https://localhost:8080/api/message"
2. ### Dohvati sve poruke (GET):
* "/api/message"
3. ### Dohvati određenu poruku (GET):
* "/api/message/{id}
* primjer: "https://localhost:8080/api/message/1" 
4. ### Apdejtuj određenu poruku (PUT)
* "/api/message/{id}"
* primjer: "https://localhost:8080/api/message/1"
5. ### Izbrisi odredjenu poruku (DELETE) 
* "/api/message/{id}"
* primjer: "https://localhost:8080/api/message/1"

## Rad sa porukama sa upotrebom korisnika (usera): 
JOŠ NIJE U POTPUNOSTI IMPLEMENTIRANO, PREDLAZE SE KORISTENJE NACINA IZNAD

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


