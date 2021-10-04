| Method | Allowed |
| :----: | :-----: | 
| GET | No |
| POST | Yes |
| PUT | No |
| DELETE | No |


#### **POST** - Creates

Path: {Your_Domain}/api/product/export

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | Integer | A reservation id | Yes |
| id | Integer | A reservation id | Yes |
| id | Integer | A reservation id | Yes |
| id | Integer | A reservation id | Yes |
| id | Integer | A reservation id | Yes |


Example request body:
<pre>
{
	"id": "5841"
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 800 | Reservation id not supplied. |
| 801 | Reservation id not found. |