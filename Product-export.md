| Method | Allowed |
| :----: | :-----: | 
| GET | No |
| POST | Yes |
| PUT | No |
| DELETE | No |


#### **POST** - Creates product platform data

Path: {Your_Domain}/api/product/export

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id_product | Integer | Product id | Yes |
| id_platform | Integer | Platform id | Yes |
| url | String | Platform url | Yes |
| price | Float/Double with 2 decimal places | Platform price | Yes |
| custom | Integer | Enable custom price | Yes |
| export | Integer | Enable export | Yes |


Example request body:
<pre>
{
	"id_product": "5841",
        "id_platform": "2",
        "url": "http://randomplatform.blablabla/product",
        "price": 55.32,
        "custom": 0,
        "export": 1,
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 3500 | No product id supplied. |
| 3501 | No platform id supplied. |
| 3502 | No url supplied. |
| 3503 | No price supplied. |
| 3504 | No custom toggle supplied. |
| 3505 | No export toggle supplied. |