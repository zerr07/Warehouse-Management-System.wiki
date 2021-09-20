In order to send any request to the API you need firstly obtain access token. To generate access token you need
to login into your WMS site and click on the "Generate new access token" button which is located in a sidebar.

Once you got access token you need to supply it to every request to the API. There are two ways the system can
read the token: 
<ul>
    <li>You can set a header variable with key "Token" and the token itself as a value
<pre>
Example JS Fetch:
var myHeaders = new Headers();
myHeaders.append("Token", "add_your_token_here");
var requestOptions = {
  method: 'GET',
  headers: myHeaders
};
fetch("http://dev.azdev.eu/api/reservations", requestOptions);
    </pre>
    </li>
    <li>You can supply it as query parameter in the URL
<pre>
Example JS Fetch:
fetch("http://dev.azdev.eu/api/reservations?token=add_your_token_here");
</pre>
    </li>
</ul>

**Errors**

| Code | Message |
| :---: | :---- | 
| 101 | Access token not supplied. |
| 102 | Either no user or multiple users with supplied access token. |
| 103 | SQL error, please contact administrator or check your request parameters. |
| 104 | You should use HTTPS in your requests. |

These errors can occur on every request since server check token on each request.