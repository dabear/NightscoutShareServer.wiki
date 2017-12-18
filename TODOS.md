
1. *  Change endpoint from /pebble to /api/v1/entries.json
https://github.com/dabear/NightscoutShareServer/blob/master/NightscoutShareServer/Controllers/GlucoseController.cs#L49

1. * As a consequence, change from ?maxCount=x to ?count=x
2. Filter out negative entries
```
https://example.com/api/v1/entries.json?count=100&find[sgv][$lt]=0
```

```
https://example.com/api/v1/entries.json?count=100&find[sgv][$gt]=0
```
3. Enable detailed logging
4. Enable /viewlogs endpoint with password protection