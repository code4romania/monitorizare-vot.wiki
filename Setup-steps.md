# Election Setup Steps :rocket:

## Setup Backend

### Deploy backend app & init DB

- steps in project readme https://github.com/code4romania/monitorizare-vot

### Edit appsettings.json

**DB credentials**
```
"ConnectionStrings": {
     "DefaultConnection": "ADD_DB_CONNECTION_STRING_HERE"
  },
```
**Hashing for passwords**
```
"HashOptions": {
  "Salt": "ADD_SALT",
  "ServiceType": ADD "Hash" or "ClearText"
},
```
**Mobile security**
- add string for incorrect login error displayed on mobile devices
- set `LockDevice` = should users only be allowed to login from a single device?
```
  "MobileSecurityOptions": {
    "InvalidCredentialsErrorMessage": "{ \"error\": \"ADD_ERROR_TEXT_HERE\" }",
    "LockDevice": ADD true/false
  },
```
**Setup for push notifications**
```
  "FirebaseServiceOptions": {
    "ServerKey": "ADD_URL_TO_FIREBASE_CONFIG_JSON"
  },
```
**Setup for file storage (needed for loading pictures and video to notes)**
```
"FileServiceOptions": {
    "Type": "BlobService"
},
"BlobStorageOptions": {
    "AccountName": "ADD_HERE",
    "AccountKey": "ADD_HERE",
    "Container": "ADD_CONTAINER_NAME",
    "UseHttps": true
}
```
**Set Application Cache**
```
"ApplicationCacheOptions": {
	"Implementation": "{`NoCache`, `MemoryDistributedCache` or `RedisCache`}",
	"Hours": 0,
	"Minutes": 30,
	"Seconds": 0
}
```
_For RedisCache `RedisCacheOptions` should be present and properly configured_
**Set Redis Cache**
```
  "RedisCacheOptions": {
    "Configuration": "",
    "InstanceName": ""
  },
```

### Load DB data
- add master admin ngo - with the organiser flag set to true -> see info here for generating passwords https://github.com/code4romania/monitorizare-vot/blob/develop/docs/GettingStarted.md
- add regular ngo accounts
- import observers - use the `POST /api/v1/observer/import` endpoint to import a tab delimited file with the list of observers with the folowwing columns: phone number, password, name
- add counties list
- update counties list to set number of polling stations per county from official sources: https://www.roaep.ro/management-electoral/geografie-electorala/registrul-sectiilor-de-votare/
- import polling station from official sources: https://www.roaep.ro/management-electoral/geografie-electorala/registrul-sectiilor-de-votare/
- add forms using the web app

## Setup Web App


## Setup mobile apps

- check & update remote config values on Firebase
- see google play deploy steps https://github.com/code4romania/mon-vot-android-kotlin/wiki/Google-Play-Deploy-Steps
- see apple store deploy steps https://github.com/code4romania/monitorizare-vot-ios



