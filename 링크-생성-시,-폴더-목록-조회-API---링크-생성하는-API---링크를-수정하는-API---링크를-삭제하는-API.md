## 링크 생성 시, 폴더 목록 조회 API (getFoldersAll)

- **End point:Get /api/v1/folders/all**

- Request header 

  |    key     |      value      |
  | :--------: | :-------------: |
  | phone_uuid | askdnfoas39203e |

- Request body
  - 없음

- Http status code: 200

- Response body

  ```json
  {
      "code": 200,
      "msg": "링크 경로를 위한 모든 폴더 조회 성공",
      "data": {
        	"folders":[
              {
                "id": 1,
                "name": "헤어스타일",
                "parent_id": null 
              },
              {
                "id": 2,
                "name": "뷰티상식", 
                "parent_id": 1
              },
              {
                "id": 3,
                "name": "헤어스타일",
                "parent_id": 1
              }
       	 ]
     
      }
  }
  ```

  

  

## 링크 생성하는 API (createLinks)

- **End point: Post /api/v1/links**

- Request header 

  - |    key     |      value      |
    | :--------: | :-------------: |
    | phone_uuid | askdnfoas39203e |

- Request body

  ```json
  {
    "url": "www.naver.com",
    "name": "네이버",
    "parent_id": 1
  }
  ```

  ## 

- Http status code: 201
- Response body

```json
{
    "code": 201,
    "msg": "링크 생성 성공",
    "data": {
      "id": 1,
      "url": "www.naver.com",
      "name": "네이버"
    }
}
```

## 링크를 수정하는 API (updateLinks)

- **End point: PUT /api/v1/links/{id}**

- Request header 

  |    key     |      value      |
  | :--------: | :-------------: |
  | phone_uuid | askdnfoas39203e |

- Request body

  ```json
  {
    "name": "네이버",
    "parent_id": 2
  }
  ```

  ## 

- Http status code: 201
- Response body

```json
{
    "code": 201,
    "msg": "링크 수정 성공",
    "data": {
      "name": "네이버",
      "parent_id": 2
    }
}
```



## 링크를 삭제하는 API (deleteLinks)

- **End point: DELETE /api/v1/links/{id}**

- Request header 

  |    key     |      value      |
  | :--------: | :-------------: |
  | phone_uuid | askdnfoas39203e |

- Request body
  - 없음

- Http status code: 204
- Response body

```json
{
    "code": 204,
    "msg": "링크 삭제 성공",
    "data": {}
}
```

## 