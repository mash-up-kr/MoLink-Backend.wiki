## 폴더를 생성하는 API (createFolders)

- **End point: Post /api/v1/folders**
- Request header 

|       key       |           value            |
| :-------------: | :------------------------: |
| phone_uuid | askdnfoas39203e |

- Request body

  ```json
  {
    "name": "네이버",
    "color": "#FF007F",
    "parent_id": 1
  }
  ```

  ## 

- Http status code: 201
- Response body

```json
{
    "code": 201,
    "msg": "폴더 생성 성공",
    "data": {
      "id": 1,
      "name": "네이버",
      "color": "#FF007F",
    }
}
```

## 폴더를 수정하는 API (updateFolders)

- **End point: PUT /api/v1/folders/{id}**
- Request header 

|       key       |           value            |
| :-------------: | :------------------------: |
| phone_uuid | askdnfoas39203e |

- Request body

  ```json
  {
    "id": 1,
    "name": "다음",
    "color": "#000000"
  }
  ```

  ## 

- Http status code: 201
- Response body

```json
{
    "code": 201,
    "msg": "폴더 수정 성공",
    "data": {}
}
```

## 폴더를 삭제하는 API (deleteFolders)

- **End point: DELETE /api/v1/folders/{id}**
- Request header 

|       key       |           value            |
| :-------------: | :------------------------: |
| phone_uuid | askdnfoas39203e |


- Request body
  - 없음

- Http status code: 204
- Response body

```json
{
    "code": 204,
    "msg": "폴더 삭제 성공",
    "data": {}
}
```

## 

## 폴더를 보여주는 API (getFolders)

- **End point: Get /api/v1/folders/{id}**
- Request header 

|       key       |           value            |
| :-------------: | :------------------------: |
| phone_uuid | askdnfoas39203e |

- Request body

- Http status code: 200
- Response body

```json
{
    "code": 200,
    "msg": "폴더 조회 성공",
    "data": {
      	"siblings_folders":[
            {
              "id": 2,
              "name": "헤어스타일",
              "color": "#3F0099"
            },
            {
              "id": 3,
              "name": "뷰티상식", 
              "color": "#1DDB16"
            }
     	 ], 
      	"childern_folders":[
            {
              "id": 4,
              "name": "립취향",
              "color": "#FF5E00"
            },
            {
              "id": 5,
              "name": "친구추천",
              "color": "#FFE400"
            }
      	], 
     	"links" : [
            {
              "id": 1,
              "name": "2019 MLBB",
              "url": "www.naver.com"
            },
            {
               "id": 2,
               "name": "민감성 피부추천 폼클렌징",
               "url": "www.daum.net"
            }
      	]     
    }
}
```

## 