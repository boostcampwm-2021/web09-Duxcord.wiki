Method | URI
--|--
GET | `/channel/:textChannelId?page=1`


## Request.Body

## Response

```json
{
     "texts": [
        {
            "id": 3,
            "createdAt": "2021-11-03T11:15:21.000Z",
            "updatedAt": "2021-11-03T11:15:21.000Z",
            "content": "가나다라마바사",
            "user": {
                "id": 2,
                "username": "shinhyogeun",
                "thumbnail": null,
            }
        },
        {
            "id": 2,
            "createdAt": "2021-11-03T11:14:48.684Z",
            "updatedAt": "2021-11-03T11:14:48.684Z",
            "content": "아야어여오요우유으이",
            "user": {
                "id": 2,
                "username": "shinhyogeun",
                "thumbnail": null,
            }
        },
        {
            "id": 1,
            "createdAt": "2021-11-03T11:14:40.475Z",
            "updatedAt": "2021-11-03T11:14:40.475Z",
            "content": "예예",
            "user": {
                "id": 2,
                "username": "shinhyogeun",
                "thumbnail": null,
            }
        }
    ]
}
```