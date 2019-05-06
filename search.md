# Search

Api cung cấp công cụ tìm kiếm, liệt kê danh sách các kênh, video 

#### HTTP Request

```bash
GET http://{API-SERVER}/v1/{video|live}/search
```

#### Query Parameters

| Parameter | Default | Description                                                  |
| :-------- | :------ | :----------------------------------------------------------- |
| q         | -       | query string tên của luồng trực tiếp hoặc luồng đã hết       |
| from      | -       | *from* is a time string in ISO 8601 date time format. Để sử dụng thời gian hiện tại có thể dùng keyword `now`. |
| to        | -       | *to* is a time string in ISO 8601 date time format. Để sử dụng thời gian hiện tại có thể dùng keyword `now`. |
| page      | 0       | Tên trang. **min**: 0                                        |
| length    | 20      | Độ dài luồng trực tiếp trả về trên một trang, **min**: 1, **max**: 100 |
| tags      | -       | The comma separated event tag strings.                       |



#### Response 



```json
{
  "data": [
    {
      "id": 5201198,
      "thumbnailUrl": "https://cdn.example.com/livestream/poster-default.jpeg",
  		"livestreamUrl": "https://cdn.example.com/livestream/list.m3u8",
      "description": null,
      "fullName": "Captian's Interview",
      "shortName": null,
      "ownerAccountId": 18855759,
      "viewerCount": 0,
      "createdAt": "2019-04-15T06:59:09.711Z",
      "startTime": "2019-04-18T10:00:00.011Z",
      "tags": [],
      "catchup": true,
      "mode": "low-latency"
      "status": "init|live|ended"
    }
  ],
  "total": 1,
  "page": 1
}
```

