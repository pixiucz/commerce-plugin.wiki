# **Category**

## **/category**
  Returns json data about a categories.

* **URL**

  /category

* **Method:**

  `GET`
  
*  **URL Params**

   None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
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
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Categories doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/category",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/category/{id}**
  Returns json data about a category.

* **URL**

  /category/{id}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json

{
    "category": {
        "id": 4,
        "name": "Tablety",
        "slug": "tablety"
    }
}

```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Category doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/category/4",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/category/{id}/{product-variant}**
  Returns json data about a product in category.

* **URL**

  /category/{id}/{product-variant}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`
   `product-variant=[string]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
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
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Product in category doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/category/12/apple-ipad-2017-6-red-128gb",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

# **Product**

## **/product-variant/{id}**
  Returns json data about a product.

* **URL**

  /product-variant/{id}

* **Method:**

  `GET`
  
*  **URL Params**

    `id=[integer]`

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json
{
    "id": 6,
    "slug": "apple-ipad-2017-gold-32-gb",
    "ean": "0",
    "product_id": 6,
    "in_stock": 0,
    "price": 1099900,
    "specifications": [
        {
            "name": "Test",
            "value": "na variante"
        }
    ],
    "created_at": "2017-08-17 10:30:09",
    "attributes": [
        {
            "value": "Gold",
            "attribute_group_id": 1,
            "name": "Barva"
        },
        {
            "value": "32 GB",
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
            "disk_name": "599c07c085f91284592656.jpeg",
            "path": "http://znamky.dev/storage/app/uploads/public/599/c07/c08/599c07c085f91284592656.jpeg",
            "extension": "",
            "pivot": {
                "variant_id": 6,
                "system_file_id": 6
            }
        },
        {
            "disk_name": "599c08ce42ed8905940795.jpg",
            "path": "http://znamky.dev/storage/app/uploads/public/599/c08/ce4/599c08ce42ed8905940795.jpg",
            "extension": "",
            "pivot": {
                "variant_id": 6,
                "system_file_id": 7
            }
        }
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Product doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/product-variant/6",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/product-variant**
  Returns json data about a product.

* **URL**

  /product-variant

* **Method:**

  `GET`
  
*  **URL Params**

    None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json
{
        "id": 22,
        "slug": "apple-iphone-8-11-modra-256-gb",
        "ean": "0",
        "product_id": 11,
        "in_stock": 1,
        "price": 3199900,
        "specifications": null,
        "created_at": "2017-08-30 09:48:13",
        "attributes": [
            {
                "value": "Modra",
                "attribute_group_id": 1,
                "name": "Barva"
            },
            {
                "value": "256 GB",
                "attribute_group_id": 2,
                "name": "Pamet"
            }
        ],
        "primary_picture": {
            "id": 10,
            "disk_name": "59a68a2499ad5236419031.jpg",
            "path": "http://znamky.dev/storage/app/uploads/public/59a/68a/249/59a68a2499ad5236419031.jpg",
            "extension": ""
        },
        "images": [
            {
                "disk_name": "59a68a2437b7f313553020.jpg",
                "path": "http://znamky.dev/storage/app/uploads/public/59a/68a/243/59a68a2437b7f313553020.jpg",
                "extension": "",
                "pivot": {
                    "variant_id": 22,
                    "system_file_id": 8
                }
            },
            {
                "disk_name": "59a68a2437b75156965391.jpg",
                "path": "http://znamky.dev/storage/app/uploads/public/59a/68a/243/59a68a2437b75156965391.jpg",
                "extension": "",
                "pivot": {
                    "variant_id": 22,
                    "system_file_id": 9
                }
            },
            {
                "disk_name": "59a68a2499ad5236419031.jpg",
                "path": "http://znamky.dev/storage/app/uploads/public/59a/68a/249/59a68a2499ad5236419031.jpg",
                "extension": "",
                "pivot": {
                    "variant_id": 22,
                    "system_file_id": 10
                }
            },
            {
                "disk_name": "59a68a249f7ee413484757.jpg",
                "path": "http://znamky.dev/storage/app/uploads/public/59a/68a/249/59a68a249f7ee413484757.jpg",
                "extension": "",
                "pivot": {
                    "variant_id": 22,
                    "system_file_id": 11
                }
            }
        ],
        "brand_name": "Apple",
        "product_name": "iPhone 8",
        "tax_rate": 21,
        "tax_name": "Zakladni sazba",
        "decomposite_on": [
            {
                "attribute_group_id": 1,
                "pivot": {
                    "product_id": 11,
                    "attribute_group_id": 1
                }
            },
            {
                "attribute_group_id": 2,
                "pivot": {
                    "product_id": 11,
                    "attribute_group_id": 2
                }
            }
        ]
    }
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Product variant doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/product-variant",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```


**User**
## **/user/{id}**
  Returns json data about a single user.

* **URL**

  /users/{id}

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{
    "msg": "Uživatel kuba@jurcik.cz.",
    "user": {
        "id": 1,
        "username": "kuba@jurcik.cz",
        "email": "kuba@jurcik.cz"
    },
    "addresses": [
        {
            "created_at": "2017-08-28 12:23:36",
            "updated_at": "2017-08-28 16:47:56",
            "id": 2,
            "first_name": "Josef",
            "last_name": "Vrana",
            "address": "Nam. prace 123",
            "city": "Brno",
            "zip": "620 00",
            "country": "Czech republic",
            "ic": null,
            "dic": null,
            "user_id": 1
        },...
    ]
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/user/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/user/login**
  Returns json data about a single user.

* **URL**

  /users/login

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{
    "msg": "Uživatel kuba@jurcik.cz přihlášen."
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/user/login",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/user/login**
  Returns json data about a single user.

* **URL**

  /users/register

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{
    "msg": "Success"
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/user/register",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

# **Address**

## **/address/{id}**
  Returns json data about a address.

* **URL**

  /address/{id}

* **Method:**

  `PUT`
  
*  **URL Params**

   `id=[integer]`

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json
{
    "msg": "Address changed"
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Address doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/address/{id}",
      dataType: "json",
      type : "PUT",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/address**
  Returns json data about a address.

* **URL**

  /address

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json
{
    "msg": "Address inserted"
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Address doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/address",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

## **/address{id}**
  Delete json data about a address.

* **URL**

  /address{id}

* **Method:**

  `DELETE`
  
*  **URL Params**

   `id=[integer]`

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
```json
{
    "msg": "Address deleted"
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Address doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/address",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```