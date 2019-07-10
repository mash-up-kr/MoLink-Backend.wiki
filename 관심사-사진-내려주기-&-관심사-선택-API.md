## 관심사의 사진을 랜덤으로 내려주는 API (getCategories)

- **End point: Get /api/v1/categories**
- Request header 
  - 없음
- Request body
  - 없음
- Http status code: 200
- Response body

```json
{
    "code": 200,
    "msg": "관심사 카테고리 리스트 성공",
    "data": [
      {
      "id": 1,
      "name": "디자인",
      "img_url": "https://www.scalevp.com/sites/default/files/designbig.jpg",
    	}, 
      {
      "id": 2,
      "name": "스포츠",
      "img_url": "https://www.scalevp.com/sites/default/files/designbig.jpg",
   	 	}, 
      {
      "id": 3,
      "name": "코스메틱",
      "img_url": "https://www.scalevp.com/sites/default/files/designbig.jpg",
    	}
    ]
}
```

![image](https://user-images.githubusercontent.com/32324250/60965127-0221ee00-a350-11e9-8516-15eb5eb1a43d.png)

## 사용자가 선택한 관심사에따라 폴더를 생성해주는 API (postCategoriesFolders)

- **End point: Post /api/v1/categories/folders**

- Request header

  |    key     |      value      |
  | :--------: | :-------------: |
  | phone_uuid | askdnfoas39203e |

- Request body

```json
{
  "category_name": ["디자인", "스포츠"]
}
```

##  

- Http status code: 201
- Response body

```json
{
    "code": 201,
    "msg": "폴더 생성 성공",
    "data": [
    {
      "id": 1,
      "name": "디자인",
      "color": "#000000",
    },
    {
      "id": 2,
      "name": "스포츠",
      "color": "#000020",
    }
   ]
}
```

* 폴더의 color값은 백엔드에서 겹치지않게 랜덤으로 줍니다.
* 요청시, 휴대폰 고유번호(phone_uuid)를 Header에 넣어주세요! -> 서버에서 일단 회원가입 해놓겠습니다.
##  