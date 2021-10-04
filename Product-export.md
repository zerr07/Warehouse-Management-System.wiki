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
	"id": "5841",
"id": "5841",
"id": "5841",
"id": "5841",
"id": "5841",
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 800 | Reservation id not supplied. |
| 801 | Reservation id not found. |