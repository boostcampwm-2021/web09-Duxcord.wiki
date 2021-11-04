Method | URI
--|--
POST | `/api/group/:groupId/channel/create`


## Request.Body

```json
{
    "channelType": "meeting",
    "channelName": "회의실"
}
```

## Response

```json
{
    "name": "회의실22",
    "group": {
        "id": 1,
        "createdAt": "2021-11-04T02:52:53.590Z",
        "updatedAt": "2021-11-04T02:52:53.590Z",
        "name": "hello",
        "code": "MzczNTg3",
        "thumbnail": null
    },
    "id": 4,
    "createdAt": "2021-11-04T04:10:06.033Z",
    "updatedAt": "2021-11-04T04:10:06.033Z"
}
```