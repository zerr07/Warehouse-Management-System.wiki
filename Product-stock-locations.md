| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | No |
| PUT | No |
| DELETE | No |


#### **GET** - Returns locations and quantity of items in it for a product.

Path: {Your_Domain}/api/product/locations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes* |
| reference | String | A product reference | Yes* |

`* - one of these parameters should be passed`

| Code | Message |
| :---: | :---- | 
| 1500 | No product id or reference supplied. |
| 1501 | Query error. |
| 1502 | No results retrieved. |