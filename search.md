# Search

Api cung cấp công cụ tìm kiếm, liệt kê danh sách các kênh, video. **Api chỉ show với những kênh đang trực tiếp hoặc những kênh đã kết thúc có lưu lại chương trình**

#### HTTP Request

```bash
GET http://{API-SERVER}/v1/livestreams/search
```

#### Query Parameters

| Parameter | Default | Description                                                  |
| :-------- | :------ | :----------------------------------------------------------- |
| q         | -       | query string tên của luồng trực tiếp hoặc luồng đã hết hạn. Không gửi lên hoặc gửi bằng '' để tìm tất cả |
| from      | -       | *from* is a time string in ISO 8601 date time format. Để sử dụng thời gian hiện tại có thể dùng keyword `now`. |
| to        | -       | *to* is a time string in ISO 8601 date time format. Để sử dụng thời gian hiện tại có thể dùng keyword `now`. |
| page      | 0       | Tên trang. **min**: 0                                        |
| length    | 20      | Độ dài luồng trực tiếp trả về trên một trang, **min**: 1, **max**: 100 |
| tags      | -       | The comma separated event tag strings.                       |
| status    |         | Trạng thái của các luồng muốn tìm                            |

* Note: 
  * Với trường hợp không gửi **status**: Server sẽ trả về tất cả các luồng với mọi trạng thái theo thứ tự như sau:
    * Các sự kiến sắp diễn ra
    * Các Sự kiện đang trực tiếp 
    * Các Sự kiện đã kết thúc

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
      "status": "init|live|ended|coming"
    }
  ],
  "total": 1,
  "page": 1
}
```


