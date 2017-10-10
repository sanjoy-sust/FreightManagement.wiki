### Add Place API Doc:
HttpMethod : **POST**
URL        : [localhost:8080/place](localhost:8080/place)
` {`  
  `"name":"Comilla",` //Mandatory/String  
  `"code":"CML",`  //Mandatory/Double  
  `"latitude":23.46232,` //Mandatory/Double  
  `"longitude":91.188435` //Mandatory/Double 

 `}`  


### Add Path API Doc:
HttpMethod : **POST**
URL        : [localhost:8080/path](localhost:8080/path)
` {`  
    `"from":"Comilla",`  //Mandatory/String  
    `"to":"Mohakhali",`  //Mandatory/String  
    `"cost":65,`  //Mandatory/Number  
    `"containerSize":40,`  //Mandatory/Number    
    `"routeType":"Road",` //Mandatory/String   
    `"duration":1`  //Mandatory/Number  
 `}`  

###  Find All Path API Doc:

**Request**
HttpMethod : POST
URL : [localhost:8080/path/find-all-path](localhost:8080/path/find-all-path)

_**Param Name        |Type        |Codition**_  
-----------------------------------------
source            |String      |Mandatory  

destination       |String      |Mandatory

modeOfTransports  |StringArray |Mandatory

containerSize     |Number      |Mandatory

durationFrom      |Number      |Optional

durationTo        |NUmber      |Optional

costFrom          |NUmber      |Optional

costTo            |Number      |Optional

Request Sample : 

`{`  
`"source": "Stockholm",`  
`"destination": "Orlando",`  
`"modeOfTransports": ["Ocean", "Road"],`  
`"containerSize": 20,`  
`"durationFrom": 20,`  
`"durationTo": 25,`  
`"costFrom": 2500,`  
`"costTo": 4000`  
`}`  

Response will be like this: 


`{`  
    `"results": [`  
        `{`  
            `"route": [`  
                `{`  
                    `"from": "Stockholm",`  
                    `"to": "Gothenburg",`  
                    `"transportType": "Road",`  
                    `"cost": 420,`  
                    `"duration": 1`  
                `},`  
                `{`  
                    `"from": "Gothenburg",`  
                    `"to": "Savannah",`  
                    `"transportType": "Ocean",`  
                    `"cost": 1765,`  
                    `"duration": 23`  
                `},`  
                `{`  
                    `"from": "Savannah",`  
                    `"to": "Orlando",`  
                    `"transportType": "Road",`  
                    `"cost": 600,`  
                    `"duration": 1`  
                `}`  
            `],`  
            `"totalCost": 2785,`  
            `"totalDuration": 25`  
        `},`  
        `{`  
            `"route": [`  
                `{`  
                    `"from": "Stockholm",`   
                    `"to": "Gothenburg",`  
                    `"transportType": "Road",`  
                    `"cost": 420,`  
                    `"duration": 1`  
                `},`  
                `{`  
                    `"from": "Gothenburg",`  
                    `"to": "Ft. Lauderdale",`  
                    `"transportType": "Ocean",`  
                    `"cost": 1623,`  
                    `"duration": 22`  
                `},`  
                `{`  
                    `"from": "Ft. Lauderdale",`  
                    `"to": "Orlando",`  
                    `"transportType": "Road",`  
                    `"cost": 600,`  
                    `"duration": 1`  
                `}`   
            `],`    
            `"totalCost": 2643,`  
            `"totalDuration": 24`  
        `},`  
        `{`  
            `"route": [` 
                `{`  
                    `"from": "Stockholm",`  
                    `"to": "Rotterdam",`  
                    `"transportType": "Road",`  
                    `"cost": 1430,`  
                    `"duration": 3`  
                `},`  
                `{`  
                    `"from": "Rotterdam",`  
                    `"to": "Ft. Lauderdale",`  
                    `"transportType": "Ocean",`  
                    `"cost": 1623,`  
                    `"duration": 18`  
                `},`  
                `{`  
                    `"from": "Ft. Lauderdale",`  
                    `"to": "Orlando",`  
                    `"transportType": "Road",`  
                    `"cost": 600,`  
                    `"duration": 1`  
                `}`  
            `],`  
            `"totalCost": 3653,`  
            `"totalDuration": 22`  
        `}`  
    `]` 
`}`  

