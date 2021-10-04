| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | No |
| PUT | No |
| DELETE | No |

#### **GET** - Returns a product id and tag.

Path: {Your_Domain}/api/product

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| code | String | A product code | Yes |

Example: {Your_Domain}/api/product?code=07431216555

**Errors**

| Code | Message |
| :---: | :---- | 
| 3700 | No products found. |
| 3701 | No value to search from. |

#### **GET** - Returns products

Path: {Your_Domain}/api/products

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| qty | boolean | `true` for only positive quantities | No |
| platform | Integer | Platform id to filter out products which are exported to that platform  | No |

Example: {Your_Domain}/api/products?qty=true&platform=5

**Errors**

| Code | Message |
| :---: | :---- | 
| 3800 | No products found. |