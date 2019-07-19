# Krajnje tacke API-ja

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
* primjer: "/api/message/1"
5. ### Izbrisi odredjenu poruku (DELETE) 
* "/api/message/{id}"
* primjer: "/api/message/1"

## Rad sa porukama sa upotrebom korisnika (usera): 
//JOS NIJE U POTPUNOSTI IMPLEMENTIRANO, PREDLAZE SE KORISTENJE NACINA IZNAD

1. ### Kreiraj poruku (POST):
* primjer: "api/{userId}/message"
2. ### Dohvati sve poruke (GET):
* "/api/message"
3. ### Dohvati određenu poruku (GET):
* "/api/message/{id}
* primjer: "/api/message/1" 
4. ### Apdejtuj određenu poruku (PUT)
* "/api/message/{id}"
* primjer: "/api/message/1"
5. ### Izbrisi odredjenu poruku (DELETE) 
* "/api/message/{id}"
* primjer: "/api/message/1"


