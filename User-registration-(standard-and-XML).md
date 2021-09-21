## Standard

| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | No |
| DELETE | Yes |

#### **GET** - Returns a list of users and their ids.

Path: {Your_Domain}/api/user

#### **POST** - Creates a user.

Path: {Your_Domain}/api/user

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| username | String | Username for the account. | Yes |
| password | String | Password for the account. | Yes |

Example request body:
<pre>
{
  "username": "imauser",
  "password": "imtotallynotapassword"
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3100 | No username supplied. |
| 3101 | No password supplied. |

#### **DELETE** - Deletes a user.

Path: {Your_Domain}/api/user

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | integer | User id. | Yes |

Example request body:
<pre>
{
  id: 3
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3200 | No user id supplied. |
| 3201 | No user with id:  `some-id`. |


## XML user

| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | No |
| DELETE | Yes |

#### **GET** - Returns a list of xml users and their ids.

Path: {Your_Domain}/api/user/xml

#### **POST** - Creates a xml user.

Path: {Your_Domain}/api/user/xml

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| username | String | Username for the account. | Yes |
| password | String | Password for the account. | Yes |

Example request body:
<pre>
{
  "username": "imauser",
  "password": "imtotallynotapassword"
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3300 | No username supplied. |
| 3301 | No password supplied. |

#### **DELETE** - Deletes a xml user.

Path: {Your_Domain}/api/user/xml

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | integer | User id. | Yes |

Example request body:
<pre>
{
  id: 3
}
</pre>

| Code | Message |
| :---: | :---- | 
| 3400 | No user id supplied. |
| 3401 | No user with id:  `some-id`. |