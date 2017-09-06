# **Category**

## **/category**

* **Method:**
  `GET` 

```json
{
    "categories": [
        {
            "id": 1,
            "name": "Známky",
            "slug": "znamky"
        },
        {
            "id": 2,
            "name": "Výročné známky",
            "slug": "vyrocne-znamky"
        },
        {
            "id": 3,
            "name": "Zrušené známky",
            "slug": "zrusene-znamky"
        },
        {
            "id": 5,
            "name": "Pocitace",
            "slug": "pocitace"
        },
        {
            "id": 6,
            "name": "Prenosne",
            "slug": "prenosne"
        },
        {
            "id": 4,
            "name": "Tablety",
            "slug": "tablety"
        },
        {
            "id": 7,
            "name": "Mobilni telefony",
            "slug": "mobilni-telefony"
        }
    ]
}
```

## **/category/{id}**

* **Method:**
  `GET` 

```json

{
    "category": {
        "id": 4,
        "name": "Tablety",
        "slug": "tablety"
    }
}

```

## **/category/{id}/product-variant** [array variant]

* **Method:**
  `GET` 

```json
{
        "id": 12,
        "slug": "apple-ipad-2017-6-red-128gb",
        "ean": "10",
        "product_id": 6,
        "in_stock": 10,
        "price": 1499900,
        "specifications": null,
        "created_at": "2017-08-24 16:20:49",
        "attributes": [
            {
                "value": "RED",
                "attribute_group_id": 1,
                "name": "Barva"
            },
            {
                "value": "128GB",
                "attribute_group_id": 2,
                "name": "Pamet"
            }
        ],
        "primary_picture": {
            "id": 7,
            "disk_name": "599c08ce42ed8905940795.jpg",
            "path": "http://znamky.dev/storage/app/uploads/public/599/c08/ce4/599c08ce42ed8905940795.jpg",
            "extension": ""
        },
        "images": [
            {
                "disk_name": "599c08ce42ed8905940795.jpg",
                "path": "http://znamky.dev/storage/app/uploads/public/599/c08/ce4/599c08ce42ed8905940795.jpg",
                "extension": "",
                "pivot": {
                    "variant_id": 12,
                    "system_file_id": 7
                }
            }
        ],
        "brand_name": "Apple",
        "product_name": "iPad 2017",
        "tax_rate": 21,
        "tax_name": "Zakladni sazba",
        "decomposite_on": [
            {
                "attribute_group_id": 1,
                "pivot": {
                    "product_id": 6,
                    "attribute_group_id": 1
                }
            },
            {
                "attribute_group_id": 2,
                "pivot": {
                    "product_id": 6,
                    "attribute_group_id": 2
                }
            }
        ]
    }
```

# **Product**

## **/product-variant**

* **Method:**
  `GET`

## **/product-variant/{id}**

* **Method:**
  `GET`

# **Show User**
Returns json data about a single user.

* **URL**

  /users/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

# **Cart**

## **/cart**

* **Method:**
  `POST` 