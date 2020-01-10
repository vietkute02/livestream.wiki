# Live Channel

Api cung cấp công cụ hỗ trợ App Server quản lý luồng live stream 
Để sử dụng luồng đẩy lên từ ứng dụng từ bên thứ 3 như OBS hoặc SDK live stream, yêu cầu trả về cho người phát 2 thông số như sau: 

* **streamUrl**: đường dẫn đến server rtmp lắng nghe
* **streamId**: định danh của luồng trực tiếp

Với mỗi một luồng trực tiếp được khởi tạo sẽ có tương ứng 1 **stream_id** duy nhất. Một số lưu ý như sau

* Trạng thái của kênh:
  * **coming**: Sự kiện sắp diễn ra
  * **init**: khởi tạo luồng, chưa nhận hoặc đang xử lý được sự kiện từ thiết bị quay phát đẩy lên
  * **live**: kênh đang trực tuyến
  * **end**: kênh đã kết thúc
* Tags: 
  * Hệ thống tags giúp phân category dễ dàng hơn

## Tạo mới luồng trực tiếp

Tạo luồng trực tiếp. Với luồng phát trực tiếp, hệ thống hỗ trợ 3 phương thức truyền tải như sau:

* **normal**: Livestream dạng hls bình thường có độ trễ từ 20-30s
* **low-latency**: Livestream với độ trễ thấp có độ trễ từ 7-8s
* **ultra-low-latency**: Livestream với độ trễ tối đa có độ trễ từ 3-4s

##### HTTP Request

```
POST http://{API-SERVER}/v1/livestreams/{accountId}/live
```

##### URL Parameters

| Parameter | Description              |
| :-------- | :----------------------- |
| accountId | Định danh của người phát |

##### Post Parameters

| Parameter        | Default   | Description                                                  |
| :--------------- | :-------- | :----------------------------------------------------------- |
| **fullName**     |           | Tên đầy đủ của kênh                                          |
| shortName        |           | Tên rút gọn của kênh                                         |
| description      |           | Mô tả của kênh                                               |
| tags             | ""        | Tags given for the event in a comma separated string. example: "bong-da,du-lich" |
| mode             | normal    | Chế độ xem trực tiếp với 3 giá trị **normal**, **low-latency**, **ultra-low-latency** |
| catchup          | true      | nếu set false, server sẽ không lưu lại luồng xem khi sự kiện kết thúc |
| record           | false     | Bật tắt tính năng lưu lại file mp4 từ nguồn phát khi sự kiện kết thúc, |
| dvr              | false     | Bật tắt tính năng xem lại trên luồng trực tiếp. Thời gian xem lại tối đa là 2h |
| thumbnail        | true      | bật tắt hỗ trợ tạo ảnh thumbnail từ luồng trực tiếp          |
| thumbWidth       | 400       | chiều rộng của thumbnail cần tạo, **min**: 50, **max**: 1920 |
| thumbHeight      | 400       | chiều cao của thumbnail cần tạo, **min**: 50, **max**: 1080  |
| thumbInterval    | 10        | Thời gian tạo thumb tính theo giây, **min**: 5, **max**: 100 |
| publishTimeout   | 300       | Thời gian timeout của luồng khi không có dữ liệu media truyền lên tính theo giây , **min**: 5, **max**: 30 * 60 (30 phút) |
| expire           | 86400     | Thời gian hết hạn nhận tín hiệu truyền lên của kênh tính theo giây, **min**: 60, **max**: 7 * 24 * 60 * 60 (7 ngày) |
| transcode        | true      | Có bật chế độ transcode hay không?                           |
| transcodeProfile | "720,480" | Số lượng profile muốn transcode, Máy chủ hiện tại hỗ trợ 4 profile bao gồm: **1080**, **720**, **480**, **360** |
| stopTimeout      | 0         | Thời gian timeout khi luồng chủ động ngắt  tải lên tính theo giây , **min**: 0, **max**: 30 * 60 (30 phút) |

##### Response

```json
{
  "id": "{your-live-stream-id}",
  "streamUrl": "rtmp://rtmp-api.example.com ... ",
  "streamId":"VcYEMgRCO-110b7ed21b"
}
```

## Lập lịch luồng trực tiếp sắp diễn ra

Tạo một luồng trực tiếp chuẩn bị bắt đầu

* Available: **coming in production**



## Lấy thông tin các luồng trực tiếp

Lấy thông tin của các luồng trực tiếp người dùng đang phát

##### HTTP Request

```
GET http://{API-SERVER}/v1/livestreams/{accountId}/live
```
##### URL Parameters

| Parameter | Description              |
| :-------- | :----------------------- |
| accountId | Định danh của người phát |

##### Query Parameters

| Parameter | Default | Description                                                  |
| :-------- | :------ | :----------------------------------------------------------- |
| page      | 1       | tên trang. **min**: 0                                        |
| length    | 10      | số lượng livestream trả về trong 1 page, **min** 1, **max** 100 |
| order     | desc    | Sắp xếp dựa trên thời gian bắt đầu của luồng trực tiếp.  các giá trị chấp nhận : **asc**, **desc**. |
| status    |         | Trạng thái của kênh muốn liệt kê. Nếu không gửi lên, hệ thống sẽ order theo trạng thái của sự kiến coming -> live -> end và thời gian update sự kiện lần cuối |
| guest     | false   | Sự kiện trả về theo góc nhìn của khách, ẩn 1 số thuộc tính cá nhân hoá |

##### Response

```json
{
  "data": [
    {
      "id": "5201198",
      "thumbnailUrl": "https://cdn.example.com/livestream/poster-default.jpeg",
      "livestreamUrl": "https://cdn.example.com/livestream/list.m3u8",
      "videoUrl": "https://cdn.example.com/livestream/list.m3u8", // status: end
      "recordUrl": "https://cdn.example.com/livestream/record.mp4" // link record stream từ nguồn định dạng mp4
      "streamDuration": 6.035, // Thời gian của stream này
      "description": null,
      "fullName": "Captian's Interview",
      "shortName": null,
      "ownerAccountId": "18855759",
      "viewerCount": 0,
      "createdAt": "2019-04-15T06:59:09.711Z",
      "startTime": "2019-04-18T10:00:00.011Z",
      "tags": [],
      "catchup": true,						// guest = true
      "streamUrl": "",						// guest = true
      "streamId": "",							// guest = true
      "mode": "low-latency",
      "status": "init|live|ended"
    }
  ],
  "total": 1, // số lượng toàn bộ kết quả
  "length": 1, // Độ dài mảng trả về
  "page": 0
}
```


## Lấy thông tin một luồng trực tiếp với livestreamId

Lấy thông tin của 1 luồng trực tiếp

##### HTTP Request

```
GET http://{API-SERVER}/v1/livestreams/{accountId}/live/{livestreamId}
```

##### URL Parameters

| Parameter    | Description                 |
| :----------- | :-------------------------- |
| accountId    | Định danh của người phát    |
| livestreamId | Định danh của kênh cần dừng |

##### Query Parameters

| Parameter | Default | Description                                                  |
| :-------- | :------ | :----------------------------------------------------------- |
| guest     | false   | Sự kiện trả về theo góc nhìn của khách, ẩn 1 số thuộc tính cá nhân hoá |

##### Response

```json
{
      "id": 5201198,
      "thumbnailUrl": "https://cdn.example.com/livestream/poster-default.jpeg",
      "livestreamUrl": "https://cdn.example.com/livestream/list.m3u8",
      "videoUrl": "https://cdn.example.com/livestream/list.m3u8",  // status: end
      "recordUrl": "https://cdn.example.com/livestream/record.mp4" // link record stream từ nguồn định dạng mp4
      "streamDuration": 6.035, // Thời gian của stream này
      "description": null,
      "fullName": "Captian's Interview",
      "shortName": null,
      "ownerAccountId": "18855759",
      "viewerCount": 0,
      "createdAt": "2019-04-15T06:59:09.711Z",
      "startTime": "2019-04-18T10:00:00.011Z",
      "tags": [],
      "catchup": true,						// guest = true
      "streamUrl": "",						// guest = true
      "streamId": "",							// guest = true
      "mode": "low-latency",
      "status": "init|live|ended"
    }
```


## Cập nhật luồng trực tiếp

Cập nhật thông tin của luồng trực tiếp 

##### HTTP Request

```
PUT http://{API-SERVER}/v1/livestreams/{accountId}/live/{livestreamId}
```

##### URL Parameters

| Parameter    | Description                 |
| :----------- | :-------------------------- |
| accountId    | Định danh của người phát    |
| livestreamId | Định danh của kênh cần dừng |

##### Form Parameters

| Parameter   | Description                                                |
| :---------- | :--------------------------------------------------------- |
| fullName    | Tên đầy đủ của luồng trực tiếp                             |
| shortName   | Tên ngắn gọn của luồng trực tiếp                           |
| catchup     | bật tắt chế độ lưu trữ                                     |
| description | Mô tả luồng trực tiếp                                      |
| tags        | Tags given for the livestream in a comma separated string. |




## Dừng, Xoá luồng trực tiếp

Api cung cấp khả năng chặn luồng trực tiếp nếu đang live hoặc xoá luồng cũ nếu đã kết thúc

* Lưu ý: 
  * Với query **delete** được đặt bằng **true**. Hệ thống sẽ xoá sự kiện này, kể cả các dữ liệu đã được lưu lại
  * Với sự kiện đang diễn ra sẽ được dừng ngay lập tức

##### HTTP Request

```
DELETE http://{API-SERVER}/v1/livestreams/{accountId}/{livestreamId}
```

##### Query Parameters

| Parameter | Default | Description                  |
| :-------- | :------ | :--------------------------- |
| delete    | false   | Có xoá sự kiện này hay không |

##### URL Parameters

| Parameter    | Description                 |
| :----------- | :-------------------------- |
| accountId    | Định danh của người dùng    |
| livestreamId | Định danh của kênh cần dừng |