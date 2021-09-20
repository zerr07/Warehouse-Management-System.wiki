It is recommended that you keep track of what response code you receive. A successful request always returns
with an HTTP code 200.

API can respond with an error even though it returned an HTTP code 200. In that case you should search for an
"error" key in the response.

Example response:
<pre>
{
    "error": "Unknown error",
    "code": "100"
}

This error means that an error is not recognised by the server. If you happen to receive this error contact the
developer so that this error could be handled in future. 
</pre>
| Key | Value type | Comment |
| :--- | :--- | :--- |
| error | String | Error message |
| code | Integer | Code of an error |

Every other type of errors will be described in the corresponding section below.
