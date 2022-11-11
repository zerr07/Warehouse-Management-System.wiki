## Location types

| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | No |
| PUT | No |
| DELETE | No |

#### **GET** - Outputs a list of location types and their ids.

Path: {Your_Domain}/api/locations

## Product locations

| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | Yes |
| DELETE | Yes |

#### **GET** - Outputs a list of location for a product.

Path: {Your_Domain}/api/product/locations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | Integer | A product id. | Yes* |
| tag | String | A product tag. | Yes* |
| SKU | String | A product supplier SKU. | Yes* |

`* - one of these parameters should be passed`

**Errors**

| Code | Message |
| :---: | :---- | 
| 2700 | No product identifier set. |

#### **POST** - Insert a location for a product.

Path: {Your_Domain}/api/product/locations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id_product | Integer | A product id. | Yes |
| type | Integer | A location type. | Yes |
| name | String | A location name. | Yes |
| quantity | Integer | A location quantity. | Yes |

<pre>
{
    "id_product ": 12312,
    "type ": 2,
    "name ": "SomeLocationName",
    "quantity ": 222
}
</pre>

#### **Errors**

| Code | Message |
| :---: | :---- | 
| 2800 | No product identifier set. |
| 2801 | No location type set. |
| 2802 | No location name set. |
| 2803 | No location quantity set. |
| 2804 | No product found. |
| 2805 | Product not found using id: `some-id`. |

#### **PUT** - Edit location.

Path: {Your_Domain}/api/product/locations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id_location | Integer | A location id. | Yes |
| quantity | Integer | A location quantity. | Yes |

<pre>
{
    "id_location": 2131,
    "quantity ": 3123
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 2900 | No location identifier set. |
| 2901 | No location quantity set. |
| 2902 | No location found. |

#### **DELETE** - Delete location

Path: {Your_Domain}/api/product/locations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id_location | Integer | A location id. | Yes |

**Errors**

| Code | Message |
| :---: | :---- | 
| 3000 | No location identifier set. |
| 3001 | No location found. |