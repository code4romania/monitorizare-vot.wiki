Some insight on the custom settings present in the `appsettings.json` file.

## Application Cache
```json
"ApplicationCacheOptions": {
		"Implementation": "NoCache",
		"Hours": 0,
		"Minutes": 30,
		"Seconds": 0
}
```
**ApplicationCacheOptions.Implementation** can be `NoCache`, `MemoryDistributedCache` or `RedisCache`

For `RedisCache` [RedisCacheOptions](#redis-cache) should be present and properly configured

## Redis Cache
```json
"RedisCacheOptions": {
		"Configuration": "TBR",
		"InstanceName": "TBR"
}
```
