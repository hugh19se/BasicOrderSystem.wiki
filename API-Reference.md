# API Reference for BasicOrderSystem.WebAPI

## Orders controller

#### Get all customers
```
  GET /api/Orders/GetCustomers
```
This request has no parameters.

#### Get all orders
```
  GET /api/Orders/GetOrders
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `fromDate` | `string` | Date range start |
| `toDate` | `string` | Date range end |
| `status` | `int` | Order Status |

#### Get Order Info
```
  GET /api/Orders/GetOrderInfo
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `orderID` | `int` | The OrderID you want to get info on |

#### Update Order Info
```
  POST /api/Orders/UpdateOrderInfo
```
```
{
  "order_id": int,
  "status": int,
  "order_delivered": string
}
```

#### Create Order
```
  PUT /api/Orders/CreateOrder
```
```
{
  "total": number,
  "customer_id": int
}
```

#### Delete Order
```
  DELETE /api/Orders/DeleteOrder
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `orderID` | `int` | The OrderID you want to delete |