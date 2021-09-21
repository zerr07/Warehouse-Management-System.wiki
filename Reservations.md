| Method | Allowed |
| :----: | :-----: | 
| GET | Yes |
| POST | Yes |
| PUT | Yes |
| DELETE | Yes |

#### <b>GET</b> - Returns a list of reservations and its comments
Path : {Your_Domain}/api/reservations

Returns:

<pre>
{
"5837": {
        "comment": "Example reservation 3"
    },
    "5836": {
        "comment": "Example reservation 2"
    },
    "5835": {
        "comment": "Example reservation 1"
    },
    ...
}
</pre>
If you want to add shipments to the list you need to supply a key "display" with value "both" into your query.
Example:
<pre>
Path: {Your_Domain}/api/reservations?display=both

{
    "5836": {
        "comment": "Example reservation 2",
        "id_type": "1"
    },
    "5835": {
        "comment": "Example reservation 1",
        "id_type": "1"
    },
    "5834": {
        "comment": "Example shipment 1",
        "id_type": "2"
    },
    ...
}
</pre>

You can also supply "id" which value represents reservation ID. The request will return reservation data.

Example response: 
<pre>
{
    "id": "5844",
    "comment": "Example reservation",
    "date": "2021-01-12 12:42:58",
    "id_type": "1",
    "type_name": "Reservation",
    "products": [
        {
            "id": "7736",
            "id_reserved": "5844",
            "id_product": "50",
            "quantity": "2",
            "price": "5.98",
            "basePrice": "2.99",
            "id_location": "0",
            "tag": "AZ020",
            "name": {
                "et": "Example et product name",
                "ru": "Example ru product name"
            },
            "location": 0
        }
    ]
}
</pre>

#### **POST** - Creates a reservation

Path: {Your_Domain}/api/reservations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| comment | String | A reservation comment, value can be left empty | Yes |
| products | Array | An array of products where each key represents a product tag | Yes |
| quantity | Integer | Product quantity | Yes |
| price | Float/Double with 2 decimal places | Overall product price (price per piece*quantity) | No |
| basePrice | Float/Double with 2 decimal places | Price per piece | No |
<p>
  If price is not supplied it will be either calculated from supplied basePrice or from first platfrom sell price.<br>
  If basePrice is not supplied it will be either calculated from supplied price or retrieve from DB (first platfrom sell price)
</p>

Example request body:
<pre>
{
  "note": "Example reservation",
  "products":{
    "AZ020": {
      "quantity": 2,
      "price": 5.98,
      "basePrice": 2.99
    },
    "AZ041": {
      "quantity": 1,
      "price": 5.98
    }
  }
}
</pre>

#### **PUT** - Edit reservation

Path: {Your_Domain}/api/reservations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | Integer | A reservation id | Yes |
| comment | String | A reservation comment | No |
| products* | Array | An array of products where each element represents product. Key may be the Id of product instance from reservation (Not product id itself) or product tag | No |
| quantity | Integer | Product quantity | Yes |
| price | Float/Double with 2 decimal places | Overall product price (price per piece*quantity) | No |
| basePrice | Float/Double with 2 decimal places | Price per piece | No |

\* - If you use "tag" as a key then you will be able to add and update product in 
reservation, if you use "id" then you will only be able to update.

Quantity key is mandatory if products key is specified.

Example request body:
<pre>
{
    "id": 5828,
    "comment": "Updated comment",
    "products": {
        "AZ041": {"quantity": 12},
        "AZ020": {"quantity": 1},
        "7711": {"quantity": 3, "basePrice": 1}
    } 
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 200 | No quantity field supplied. |
| 201 | Price or Base price is not number. |
| 202 | Unable to change comment, SQL error. |
| 203 | No products found in the array. |

#### **DELETE** - Cancels reservation

Path: {Your_Domain}/api/reservations

| Key | Value type | Comment | Mandatory |
| :--- | :--- | :--- | :--- |
| id | Integer | A reservation id | Yes |
| products | Array | An array of products where each key represents a product tag or its id from reservation (Not product id itself) | No |

Example request body:
<pre>
This will cancel reservation with id 5844.
{
    "id": "5844"
}

This will cancel only product with its reservation id of 7711 from reservation with id 5828. The reservation itself
will not be deleted unless the product deleted was not the last one in it.
{
    "id": "5828",
    "products": ["7711"]
}

This will cancel only product with tag AZ041 from reservation with id 5828. The reservation itself
will not be deleted unless the product deleted was not the last one in it.
{
    "id": "5828",
    "products": ["AZ041"]
}
</pre>

**Errors**

| Code | Message |
| :---: | :---- | 
| 300 | No reservation id supplied. |
| 301 | Could not get product in reservation by its tag for `$value`. |
| 302 | There is on or multiple products with this tag for `$value`. Please contact administrator. |