| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | Yes |
| DELETE | Yes |

#### **GET** - Get list of suppliers

Path: {Your_Domain}/api/product/suppliers

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes* |
| tag | String | A product tag | Yes* |

`* - one of these parameters should be passed`

| Code | Message |
| :---: | :---- | 
| 3700 | Product not found using tag: `some-tag`. |
| 3701 | Product not found using id: `some-id`. |
| 3702 | Product identifier not set |

#### **POST** - Add supplier to product
Path: {Your_Domain}/api/product/suppliers

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | int | Product id. | Yes* |
| tag | String | Product tag. | Yes* |
| url | String | A suppliers url. | Yes |
| price | float | A suppliers price. | Yes |
| supplierName | String | A suppliers name. | Yes |
| SKU | String | A suppliers sku. | Yes |

`* - one of these parameters should be passed`

Example request body:
<pre>
{
    "tag": "LT22",
    "supplierName": "somepartnername",
    "url": "http://.....",
    "SKU": "D-312",
    "price": 11.22
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3800 | Product not found using tag: `some-tag`. |
| 3801 | Product not found using id: `some-id`. |
| 3802 | Product identifier not set |
| 3803 | No `some-entity` set |

#### **PUT** - Update supplier
Path: {Your_Domain}/api/product/suppliers

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | int | Product id. | Yes* |
| tag | String | Product tag. | Yes* |
| url | String | A suppliers url. | No |
| price | float | A suppliers price. | No |
| supplierName | String | A suppliers name. | Yes |

`* - one of these parameters should be passed`

Example request body:
<pre>
{
    "tag": "LT22",
    "supplierName": "somepartnername",
    "price": 11.22
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3900 | Product not found using tag: `some-tag`. |
| 3901 | Product not found using id: `some-id`. |
| 3902 | Product identifier not set |
| 3903 | Either multiple suppliers found or none |

#### **DELETE** - Deletes a supplier.

Path: {Your_Domain}/api/product/suppliers

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | integer | Supplier id. | Yes |

Example request body:
<pre>
{
  id: 1111
}
</pre>

| Code | Message |
| :---: | :---- | 
| 4000 | Supplier id not set. |
| 4001 | Supplier entity not found using id: `some-id`. |