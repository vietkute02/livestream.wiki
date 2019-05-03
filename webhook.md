# Webhook

Webhook cho phép App Server nhận thông báo từ Api Server theo các sự kiện sau: 

* Khi có 1 sự kiến trực tiếp bắt đầu được phát sóng hoặc kết thúc
* Khi có VOD của luồng trực tiếp đã sẵn sàng khi luồng live kết thúc

### Tạo Webhook

Api cung cấp phương thức tạo webhook

### Lấy danh sách webhook
Api cung cấp phương thức lấy danh sách webhook đã thêm vào

### Xoá Webhook
api cung cấp phương thức xoá webhook đã được tạo



| Field              | Type   | Description                                                  |
| :----------------- | :----- | :----------------------------------------------------------- |
| type               | String | Loại của webhook.                                            |
| broadcastStartTime | Int32  | Timestamp in epoch milliseconds, thời gian broadcast được bắt đầu phát chỉ gửi khi loại là `event_live`. |
| broadcastEndTime   | Int32  | Timestamp in epoch milliseconds thời gian của broadcast kết thúc, chỉ gửi khi loại là `event_ended`. |
| livestreamId       | String | Định danh của luồng livestream.                              |
| accountId          | String | Định danh của người phát                                     |
| videoId            | String | Định danh của video khi đã phát xong                         |




`Sample Payload`: 

```json
{
    "type": "event_live",
    "broadcastStartTime": 1476697473034,
    "livestreamId": '',
    "accountId": ''
}

{
    "type": "event_ended",
    "broadcastEndTime": 1478086913410,
    "livestreamId": '',
    "accountId": ''
}

{
    "type": "vod_downloads_ready",
    "accountId": '',
    "livestreamId": '',
    "videoId": ''
}
```

