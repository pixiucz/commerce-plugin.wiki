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

## **/product-variant [array variant]**

* **Method:**
  `GET`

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

## **/product-variant/{id}**

* **Method:**
  `GET`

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
    ],
    "categories": [
        [
            {
                "id": 4,
                "name": "Tablety",
                "slug": "tablety"
            },
            {
                "id": 6,
                "name": "Prenosne",
                "slug": "prenosne"
            },
            {
                "id": 5,
                "name": "Pocitace",
                "slug": "pocitace"
            }
        ]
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
    ],
    "otherVariants": [
        {
            "id": 6,
            "created_at": "2017-08-17 10:30:09",
            "updated_at": "2017-09-05 13:10:41",
            "product_id": "6",
            "in_stock": 0,
            "reserved_stock": 0,
            "ean": "0",
            "price": 1099900,
            "specifications": [
                {
                    "name": "Test",
                    "value": "na variante"
                }
            ],
            "slug": "apple-ipad-2017-gold-32-gb",
            "brand_name": "Apple",
            "product_name": "iPad 2017",
            "tax_rate": "21",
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
            ],
            "attributes": [
                {
                    "id": 1,
                    "value": "Gold",
                    "attribute_group_id": 1,
                    "pivot": {
                        "variant_id": 6,
                        "attribute_id": 1,
                        "group_id": 1
                    },
                    "attributegroup": {
                        "name": "Barva",
                        "id": 1
                    }
                },
                {
                    "id": 2,
                    "value": "32 GB",
                    "attribute_group_id": 2,
                    "pivot": {
                        "variant_id": 6,
                        "attribute_id": 2,
                        "group_id": 2
                    },
                    "attributegroup": {
                        "name": "Pamet",
                        "id": 2
                    }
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
            ]
        }       
    ]
}
```

# **Show User**
Returns json data about a single user.

## **/user/login**

* **Method:**
  `POST`

```json
{
    "msg": "Success"
}
```

## **/user/register**

* **Method:**
  `POST`

```json
{
    "msg": "Success"
}
```

## **/user**

* **Method:**
  `GET`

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

# **Address**

## **/address/{id}**

* **Method:**
  `PUT` 

```json
{
    "msg": "Success"
}
```

## **/address**

* **Method:**
  `POST` 

```json
{
    "msg": "Success"
}
```

## **/address/{id}**

* **Method:**
  `DELETE` 

```json
{
    "msg": "Success"
}
```

# **Cart**

## **/cart**

* **Method:**
  `POST` 