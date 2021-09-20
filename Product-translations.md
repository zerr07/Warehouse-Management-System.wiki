| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | No |
| PUT | Yes |
| DELETE | No |


**GET** - Returns product translations for all available languages.

Path: {Your_Domain}/api/product/translations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| tag | String | A product tag | Yes* |
| ean | String | A product ean code | Yes* |

`* - one of these parameters should be passed`

| Code | Message |
| :---: | :---- | 
| 1600 | No product identifier. |
| 1601 | No product found. |