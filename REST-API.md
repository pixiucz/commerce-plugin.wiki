**Category**
----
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

**Show User**
----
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
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```