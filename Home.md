The API currently has 2 endpoints: createWallet and getWalletBalance. The API will always respond in JSON.

### **Create wallet**

| Path                   | Method        | Description  |
| -------------          |:-------------:| :-----:|
| `/api/createWallet`    | `POST`        | Create a new wallet in TRON network and store it address and privateKey in DB|

**Example response**
```javascript
{ 
  "success": true, 
  "message": "Wallet successful created!"
  "data": {
        "privateKey": "289c5267429c454c54884e2ae5f2b4b1dfe7fc603af0a00075afc26be3c8806b",
        "address": "THgpFrXNi6vXYcR1yYMWLTazmYabd432zt",
        "hexAddress": "4154a75d48e2ff3a1daef030cf7b5971b827052992"
   }
}
```


### **Check wallet balance**

| Path                   | Method        | Description  | Required |
| -------------          |:-------------:| :-----:| :-----:|
| `/getWalletBalance/{address}`    | `GET`        |Get account by it address, check it balance and return it in SUN| address|

**Example response**
```javascript
{ 
    "success": true,
    "message": "Retrieving wallet balance successfully!",
    "balance": 0
}
```