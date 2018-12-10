## Alarm API

#### 1. 알람 키워드 등록 API
#### Post - BASEURL/api/v1/alarm/keyword

* Content-Type : application/json

#### Request
```json
{
	"keyword" : "TestKeyword",
	"hostIp" : "111.222.333.444"
}
```

#### Response (Status 201)
```json
```

#### Response (Status 409)
```json
{
    "message": "Already Exist"
}
```

<br>
<br>
<br>
<br>


#### 2. 알람 키워드 삭제 API
#### Delete - BASEURL/api/v1/alarm/keyword

- Content-Type : application/json

#### Request
```json
{
	"keyword" : "TestKeyword",
	"hostIp" : "111.222.333.444"
}
```

#### Response (Status 200)

```
```

<br>
<br>
<br>
<br>



#### 3. 알람 키워드 리스트 조회 API
#### Get - BASEURL/api/v1/alarm/keyword/list

- Content-Type : application/json

#### Request

```json
```

#### Response (Status 200)
```
[

    {

        "hostIp" : "123.123.123.123",

        "keywords" : [

            "Test", "Sample"

        ]

    },
    ...
]
```