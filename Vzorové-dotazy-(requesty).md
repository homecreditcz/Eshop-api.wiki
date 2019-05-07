# Vzorové dotazy (requesty)

Následuje příklad provolání endpointu pro získání *access tokenu*, díky kterému pak lze provést následné provolání enpointu pro vytvoření žádosti o financování nákupu.

## Authentication

### Request POST 

https://apicz-test.homecredit.net/verdun-train/authentication/v1/partner (SK: https://apisk-test.homecredit.net/verdun-train/authentication/v1/partner)

```http
Headers: Content-Type: application/json a Charset: utf-8

```

```javascript
Body: { "username": "testovaciusername",  "password": "test" }
```

*použijte přihlašovací údaje k testovacímu prostředí, které jste získali po registraci*

### Response POST

```javascript
{
  "expiresIn": 7200,
  "accessToken": "25167daf5c0d489f8b50ab685004ad5f", //použije se pro authorizaci v dalším request
	"tokenType": "bearer"
}
```

## Applications

https://apicz-test.homecredit.net/verdun-train/financing/v1/applications (SK: https://apisk-test.homecredit.net/verdun-train/financing/v1/applications)

### Request POST

```http
Headers: Content-Type: application/json,  Charset: utf-8 a Authorization: bearer 25167daf5c0d489f8b50ab685004ad5f 
```

```javascript
Body: {
  "customer": {
		"firstName": "Honza",
		"lastName": "Šetřivý",
    "email": "jan.setrivy@homecredit.cz",
    "phone": "+420795587720",
    "addresses": [
    	{
     		"country": "CZ",
				"city": "Brno",
				"streetAddress": "Holandská",
				"streetNumber": "10",
				"zip": "60500",
				"addressType": "PERMANENT"
			}
		],
		"tin": "12333321",
		"vatin": "CZ8402154456",
		"extraData": {
			"transactionsNumber": 10,
			"cashlessTransactionsNumber": 5,
			"transactionsSum": {
				"amount": 2400000,
				"currency": "CZK"
			},
			"cashlessTransactionsSum": {
				"amount": 2400000,
				"currency": "CZK"
			},
			"latestTransactionDate": "2017-05-22",
			"earliestTransactionDate": "2017-05-10",
			"pageTotalTime": 250,
			"pageReviewsTime": 100,
			"cartItemsRemoved": 2,
			"itemsViewed": 10
		},
		"ipAddress": "212.15.122.6",
		"userAgent": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:51.0) Gecko/20100101 Firefox/51.0",
		"cookie": "_ga=GA1.2.1487328853; __zlcmid=fdgjkhn0SQiqdo",
		"fingerprintComponents": [
			{"key": "screen_width", "value": 320},
			{"key": "screen_height", "value": 240},
			{"key": "locale", "value": "cs"},
			{"key": "screen_color_depth", "value": "33"},
			{"key": "window_width", "value": "240"},
			{"key": "window_height", "value": "120"},
			{"key": "count_errors", "value": "0"},
			{"key": "timezone", "value": "1"},
			{"key": "timestamp", "value": "2017-01-01 12:12:12"}
		]
  },
  "order": {
		"number": "9786661967",
    "variableSymbols": [
			"989495949"
		],
		"totalPrice": {
			"amount": 2400000,
      "currency": "CZK"
     },
     "totalVat": [
       {
         "amount": 360000,
         "currency": "CZK",
         "vatRate": 15
       }
     ],
     "addresses": [
       {
         "country": "CZ",
         "city": "Brno",
         "streetAddress": "Holandská",
         "streetNumber": "22",
         "zip": "60500",
         "addressType": "BILLING"
       }
     ],
     "items": [
       {
         "code": "97878",
         "ean": "9999545",
         "name": "iPhone 6s 32GB SpaceGray",
         "quantity": 2,
         "unitPrice": {
           "amount": 1200000,
           "currency": "CZK"
         },
         "unitVat": {
           "amount": 180000,
           "currency": "CZK",
           "vatRate": 15
         },
         "totalPrice": {
           "amount": 2400000,
           "currency": "CZK"
         },
         "totalVat": {
           "amount": 360000,
           "currency": "CZK",
           "vatRate": 15
         },
         "productUrl": "https://www.example.com?itemId=10"
       }
     ]
  },
  "type": "INSTALLMENT",
  "settingsInstallment": {
    "preferredMonths": 24,
    "preferredDownPayment": {
      "amount": 500000,
      "currency": "CZK"
    },
    "productCode": "COCONL24",
    "productSetCode": "COCHCONL"
  },
  "sentDate": "2017-01-10",
  "merchantUrls": {
    "approvedRedirect": "http://localhost9",
    "rejectedRedirect": "http://localhost",
    "notificationEndpoint": "http://tadynotifikovat.cz"
  }
}
```

#### SK varianta dotazu

```http
Headers: Content-Type: application/json,  Charset: utf-8 a Authorization: bearer 25167daf5c0d489f8b50ab685004ad5f 
```

```javascript
Body: { 
  "customer": {    
    "firstName": "Honza",    
    "lastName": "Bohaty",    
    "email": "jan.bohaty@homecredit.sk",    
    "phone": "+421795587720",    
    "addresses": [                      
      {                        
        "country": "SK",                        
        "city": "Piešťany",                        
        "streetAddress": "Teplická",                        
        "streetNumber": "147",                        
        "zip": "92122",                        
        "addressType": "PERMANENT"                      
      }                   
    ],                    
    "tin": "12333321",        
    "vatin": "SK8402154456",        
    "extraData": {                
      "transactionsNumber": 10,            
      "cashlessTransactionsNumber": 5,            
      "transactionsSum": {                
        "amount": 240000,                
        "currency": "EUR"              
      },            
      "cashlessTransactionsSum": {                
        "amount": 240000,                
        "currency": "EUR"              
      },            
      "latestTransactionDate": "2017-05-22",            
      "earliestTransactionDate": "2017-05-10",            
      "pageTotalTime": 250,            
      "pageReviewsTime": 100,            
      "cartItemsRemoved": 2,            
      "itemsViewed": 10            
    },            
    "ipAddress": "212.15.122.6",            
    "userAgent": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:51.0) Gecko/20100101 Firefox/51.0",            
    "cookie": "_ga=GA1.2.1487328853; __zlcmid=fdgjkhn0SQiqdo",            "fingerprintComponents": [              
      {"key": "screen_width", "value": 320},              
      {"key": "screen_height", "value": 240},              
      {"key": "locale", "value": "cs"},              
      {"key": "screen_color_depth", "value": "33"},              
      {"key": "window_width", "value": "240"},              
      {"key": "window_height", "value": "120"},              
      {"key": "count_errors", "value": "0"},              
      {"key": "timezone", "value": "1"},              
      {"key": "timestamp", "value": "2017-01-01 12:12:12"}            
    ]  
  },  
	"order": {    
    "number": "9786661967",  
    "variableSymbols": [                
      "989495949"            
    ],      
  	"totalPrice": {      
      "amount": 240000,      
      "currency": "EUR"    
    },    
    "totalVat": [      
      {        
        "amount": 36000,        
        "currency": "EUR",        
        "vatRate": 15      
      }    
    ],    
  	"addresses": [      
      {        
        "country": "SK",        
        "city": "Piešťany",        
        "streetAddress": "Teplická",        
        "streetNumber": "147",        
        "zip": "92122",        
        "addressType": "BILLING"      
      }    
    ],       
    "items": [      
      {        
        "code": "97878",        
        "ean": "9999545",        
        "name": "iPhone 6s 32GB SpaceGray",        
        "quantity": 2,        
        "unitPrice": {          
          "amount": 120000,          
          "currency": "EUR"        
        },        
        "unitVat": {          
          "amount": 18000,          
          "currency": "EUR",          
          "vatRate": 15        
        },        
        "totalPrice": {          
          "amount": 240000,          
          "currency": "EUR"        
        },        
        "totalVat": {          
          "amount": 36000,          
          "currency": "EUR",          
          "vatRate": 15        
        },        
        "productUrl": "https://www.example.com?itemId=10"      
      }    
    ]  
  },  
  "type": "INSTALLMENT",  
  "settingsInstallment": {    
    "preferredMonths": 24,    
    "preferredDownPayment": {      
      "amount": 50000,      
      "currency": "CZK"    
    },    
    "productCode": "COCONL24",    
    "productSetCode": "COCHCONL"      
  },  
  "sentDate": "2017-01-10",  
  "merchantUrls": {    
  "approvedRedirect": "http://localhost9",    
  "rejectedRedirect": "http://localhost",    
  "notificationEndpoint": "http://tunotifikovat.sk"  }
}
```



Na konci Response se nachází atribut s údajem o bráně, na kterou je potřeba klienta obratem přesměrovat, ta může vypadat:

```javascript
{ 
…
"gatewayRedirectUrl": https://myloan.cz40a1.hciapp.net/entry;uuid=d3eddf91-08f9-43cd-a1ae-3222005ec43b 
…
}
```

Po přesměrování se klient dostane na první okno naší aplikace, ve které dokončí kroky nezbytné pro schválení nákupu/ úvěru.