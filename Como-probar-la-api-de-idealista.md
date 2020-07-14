## Introducción
La siguiente prueba solo es posible realizarla en entornos UNIX desde la terminal porque necesitan manejar el comando **curl**  
Es una API compleja de consumir.  

### Paso 1
Lo primero que hay que hacer es obtener las credenciales de la API de idealista.  
Las credenciales vienen en el siguiente formato:   
* Apikey: 123  
* Secret: 748

### Paso 2
Estas credenciales hay que codificarlas a base 64. 
Apikey:Secret sería 123:748 


### Paso 3
Estas credenciales hay que pasarlas mediante el comando CURL por la terminal, de la siguiente manera:  

curl -X POST -H "Authorization: Basic dmdmNmNqNXJpbnFzcHNpNXZmbXlsbm5qMnc2dHkxMno6OTVUUUM4ckRVWm9p" -H "Content-Type: application/x-www-form-urlencoded" -d 'grant_type=client_credentials&scope=read' "https://api.idealista.com/oauth/token" -k