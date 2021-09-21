#### **PUT** - Synchronizes product with prestashop

Path: {Your_Domain}/api/product/sync

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | String | A product id | Yes |

Example request body:
<pre>
{
    "id": "1232"
}
</pre>

| Code | Message |
| :---: | :---- | 
| 1800 | No product id supplied. |