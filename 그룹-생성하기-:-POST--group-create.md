Method | URL
--|--
POST | `/api/group/create`


## Request.Body

**썸네일이 있을 경우**
```json
{
    "groupName":"seojinnnn",
    "groupThumbnail":"https://static.wikia.nocookie.net/pokemon/images/3/39/007Squirtle.png/revision/latest?cb=20200620223922"
}
```

**썸네일이 없을 경우**
```json
{
    "groupName":"seojinnnn"
}
```

## Response

```json
{
   "code": "NjUxOTA1"
}
```