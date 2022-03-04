| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | No |
| DELETE | Yes |

#### **GET** - Returns a list of codes.

Path: {Your_Domain}/api/product/codes

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes* |
| tag | String | A product tag | Yes* |

`* - one of these parameters should be passed`


| Code | Message |
| :---: | :---- | 
| 2400 | Product identifier not set. |
| 2401 | Product not found using tag: `some-tag`. |
| 2402 | Product not found using id: `some-id`. |


#### **POST** - Add codes to a product.

Path: {Your_Domain}/api/product/codes

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | int | Product id. | Yes* |
| tag | String | Product tag. | Yes* |
| codes | Array | A list of product codes. | No |

`* - one of these parameters should be passed`

Example request body:
<pre>
{
  "id":23,
  "codes":["4719855241358"]
}
</pre>

| Code | Message |
| :---: | :---- | 
| 2500 | Product identifier not set. |
| 2501 | Product not found using tag: `some-tag`. |
| 2502 | Product not found using id: `some-id`. |

#### **DELETE** - Deletes a code.

Path: {Your_Domain}/api/product/codes

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | integer | Code id. | Yes |

Example request body:
<pre>
{
  id: 1111
}
</pre>

| Code | Message |
| :---: | :---- | 
| 2600 | Code identifier not set. |
| 2601 | Code not found using id: `some-id`. |