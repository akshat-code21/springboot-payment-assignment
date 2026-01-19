# E-Commerce Backend API - Spring Boot Assignment

This is a complete e-commerce backend API built with Spring Boot, MongoDB, and Razorpay integration.

## Features

- ✅ Product Management (Create, List)
- ✅ Shopping Cart (Add items, View cart, Clear cart)
- ✅ Order Management (Create from cart, View orders)
- ✅ Payment Integration with Razorpay
- ✅ Webhook handling for payment callbacks

## Tech Stack

- **Backend**: Spring Boot 4.0.1
- **Database**: MongoDB
- **Payment Gateway**: Razorpay
- **Language**: Java 17

## Prerequisites

- Java 17 or higher
- MongoDB running on localhost:27017
- Maven

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd assignment
   ```

2. **Install dependencies**
   ```bash
   ./mvnw clean install
   ```

3. **Start MongoDB**
   ```bash
   brew services start mongodb-community
   # or
   mongod --dbpath /path/to/your/db
   ```

4. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Product APIs

#### Create Product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "description": "Gaming Laptop",
    "price": 50000.0,
    "stock": 10
  }'
```

#### Get All Products
```bash
curl -X GET http://localhost:8080/api/products
```

### 2. Cart APIs

#### Add Item to Cart
```bash
curl -X POST http://localhost:8080/api/cart/add \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123",
    "productId": "prod123",
    "quantity": 2
  }'
```

#### Get User's Cart
```bash
curl -X GET "http://localhost:8080/api/cart/user123"
```

#### Clear User's Cart
```bash
curl -X DELETE "http://localhost:8080/api/cart/user123/clear"
```

### 3. Order APIs

#### Create Order from Cart
```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123"
  }'
```

#### Get Order Details
```bash
curl -X GET "http://localhost:8080/api/orders/order123"
```

### 4. Payment APIs

#### Get Razorpay Key
```bash
curl -X GET "http://localhost:8080/api/payments/key"
```

#### Create Payment
```bash
curl -X POST http://localhost:8080/api/payments/create \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "order123",
    "amount": 100000.0
  }'
```

#### Payment Webhook (for testing)
**Important:** Replace `YOUR_RAZORPAY_ORDER_ID` with the actual `razorpayOrderId` returned from payment creation.

```bash
curl -X POST http://localhost:8080/api/webhooks/payment \
  -H "Content-Type: application/json" \
  -d '{
    "event": "payment.captured",
    "payload": {
      "payment": {
        "id": "pay_test123",
        "order_id": "YOUR_RAZORPAY_ORDER_ID",
        "status": "captured"
      }
    }
  }'
```

## Complete Testing Flow

Here's a complete end-to-end testing scenario:

### Step 1: Create Sample Products
```bash
# Create Laptop
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop",
    "description": "High-performance gaming laptop",
    "price": 75000.0,
    "stock": 5
  }'

# Create Mouse
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Mouse",
    "description": "Ergonomic wireless mouse",
    "price": 2500.0,
    "stock": 20
  }'

# Create Keyboard
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mechanical Keyboard",
    "description": "RGB mechanical keyboard",
    "price": 8000.0,
    "stock": 15
  }'
```

### Step 2: View All Products
```bash
curl -X GET http://localhost:8080/api/products
```

### Step 3: Add Items to Cart
```bash
# Note: Replace productId with actual IDs from the product creation response
curl -X POST http://localhost:8080/api/cart/add \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123",
    "productId": "YOUR_PRODUCT_ID_1",
    "quantity": 1
  }'

curl -X POST http://localhost:8080/api/cart/add \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123",
    "productId": "YOUR_PRODUCT_ID_2",
    "quantity": 2
  }'
```

### Step 4: View Cart
```bash
curl -X GET "http://localhost:8080/api/cart/user123"
```

### Step 5: Create Order
```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user123"
  }'
```

### Step 6: Create Payment
```bash
# Replace orderId with actual order ID from step 5
curl -X POST http://localhost:8080/api/payments/create \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "YOUR_ORDER_ID",
    "amount": 100000.0
  }'
```

### Step 7: Simulate Payment Success (Webhook)
```bash
# Use the razorpayOrderId from the payment creation response above
curl -X POST http://localhost:8080/api/webhooks/payment \
  -H "Content-Type: application/json" \
  -d '{
    "event": "payment.captured",
    "payload": {
      "payment": {
        "id": "pay_test123",
        "order_id": "YOUR_RAZORPAY_ORDER_ID",
        "status": "captured"
      }
    }
  }'
```

### Step 8: Check Order Status
```bash
# Replace with your order ID
curl -X GET "http://localhost:8080/api/orders/YOUR_ORDER_ID"
```

## Database Schema

The application uses MongoDB with the following collections:
- `users` - User information
- `products` - Product catalog
- `cart_items` - Shopping cart items
- `orders` - Order information
- `order_items` - Individual order items
- `payments` - Payment records

## Error Handling

The API returns appropriate HTTP status codes:
- `200` - Success
- `400` - Bad Request (validation errors)
- `404` - Not Found
- `500` - Internal Server Error

## Razorpay Integration

The application integrates with Razorpay for payment processing:
- Uses test credentials (configured in `application.yaml`)
- Creates orders via Razorpay API
- Handles payment webhooks for status updates
- Supports both successful and failed payment scenarios

## Testing with Postman

You can import these curl commands into Postman for easier testing:

1. Create a new collection in Postman
2. Import each curl command as a separate request
3. Set up environment variables for dynamic IDs (userId, productId, orderId, etc.)
4. Run the requests in sequence following the testing flow above

## Notes

- This is a demo application using Razorpay test credentials
- All monetary values are in paisa (multiply rupees by 100)
- Webhook endpoint accepts payment status updates
- Cart is automatically cleared after successful order creation
- Stock levels are updated when orders are placed

## Troubleshooting

1. **MongoDB Connection Issues**: Ensure MongoDB is running on localhost:27017
2. **Port Conflicts**: Change the port in `application.yaml` if 8080 is occupied
3. **Razorpay Errors**: Check that the API keys in `application.yaml` are correct
4. **Webhook Not Working**: Ensure you're using the correct `razorpayOrderId` from the payment creation response, not the internal order ID
5. **Webhook Testing**: Use tools like ngrok to expose local webhook endpoint for testing with real Razorpay
