| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | No |
| DELETE | Yes |

#### **GET** - Returns a list of images.

Path: {Your_Domain}/api/product/images

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes* |
| tag | String | A product tag | Yes* |

`* - one of these parameters should be passed`


| Code | Message |
| :---: | :---- | 
| 2100 | Product identifier not set. |
| 2101 | Product not found using tag: `some-tag`. |
| 2102 | Product not found using id: `some-id`. |


#### **POST** - Adds images to a product.

Path: {Your_Domain}/api/product/images

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes* |
| tag | String | A product tag | Yes* |
| images | Array | A list of product images. Each image list should contain string "new" as first element and base64 code as second. Base64 should be without MIME Content-type. | No |

`* - one of these parameters should be passed`

Example request body:
<pre>
{
  "tag":"AZ001",
  "id":1,
  "images":[
    ["new","base64 image"],["new","base64 image"]
  ]
}
</pre>

| Code | Message |
| :---: | :---- | 
| 2200 | Product identifier not set. |
| 2201 | Product not found using tag: `some-tag`. |
| 2202 | Product not found using id: `some-id`. |

#### **DELETE** - Deletes an images.

Path: {Your_Domain}/api/product/images

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | integer | Image id. | Yes |

Example request body:
<pre>
{
  id: 1111
}
</pre>

| Code | Message |
| :---: | :---- | 
| 2300 | Image identifier not set. |
| 2301 | Image not found using id:  `some-id`. |