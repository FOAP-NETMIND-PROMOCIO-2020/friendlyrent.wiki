## Introducción
La siguiente prueba solo es posible realizarla en entornos UNIX desde la terminal porque necesitan manejar el comando **curl**  
Es una API compleja de consumir.  

### Paso 1
Lo primero que hay que hacer es obtener las credenciales de la API de idealista.  
Las credenciales vienen en el siguiente formato:   
* Apikey: 123  
* Secret: 748

### Paso 2
Hay que ordenar las credenciales de la siguiente manera
Apikey:Secret sería `123:748`  
Estas credenciales hay que codificarlas a formato base64 code   
[Aquí](https://www.base64encode.org) hay una página que puede ayudarte con esta labor 

### Paso 3
Estas credenciales hay que pasarlas mediante el comando CURL por la terminal, de la siguiente manera:  

`curl -X POST -H "Authorization: Basic `**credenciales en formato base64**`" -H "Content-Type: application/x-www-form-urlencoded" -d 'grant_type=client_credentials&scope=read' "https://api.idealista.com/oauth/token" -k`  

Esto te devolverá un json con este formato  

`{
"access_token": "your_token",
"token_type": "bearer",
"expires_in": 43199,
"scope": "read"
}`

> _**"your_token"**_ es una cadena de texto larga

### Paso 4

A partir de aquí ya puedes hacer una petición a la api con el siguiente formato

`sudo curl -X POST -H "Authorization: Bearer `**Aquí va el valor del access_token**`" -F "propertyType=homes" -F "center=41.655851,-0.91080369"  -F "distance=2000" -F "operation=rent" -F "maxItems=50" "https://api.idealista.com/3.5/es/search">ide.json`  

Lo que hacemos con este comando es hacer una consulta a la api de idealista y le decimos que guarde la consulta con el comando `>` y que lo guarde con el nombre de **ide.json**  

### Resultado

El archivo json un formato parecido a este

`{   
"elementList":[],  
"total":8263,  
"totalPages":166,  
"actualPage":1,  
"itemsPerPage":50,  
"numPaginations":0,  
"hiddenResults":false,  
"summary":[],  
"paginable":true,  
"upperRangePosition":50,  
"lowerRangePosition":0  
}`