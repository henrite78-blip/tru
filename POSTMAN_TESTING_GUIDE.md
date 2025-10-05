# Postman Testing Guide for ServeSoft Backend

## Prerequisites

1. **Start your local server** (XAMPP/WAMP/MAMP)
   - Ensure Apache and MySQL are running
   - Verify your database `SERVESOFT` exists

2. **Base URL**: `http://localhost/github%20REpo/servesoft`

## Postman Setup

### Step 1: Configure Postman for Session Management

1. Open Postman
2. Go to Settings (⚙️ icon) → General
3. Enable "Interceptor" or use Postman Desktop Agent for cookie/session handling
4. Create a new Collection called "ServeSoft API Tests"

---

## Authentication Endpoints

### 1. Check if Admin Exists

**Endpoint**: `GET /api_auth.php?action=checkAdmin`

```
GET http://localhost/github%20REpo/servesoft/api_auth.php?action=checkAdmin
```

**Headers**:
```
Content-Type: application/json
```

**Expected Response**:
```json
{
  "adminExists": false
}
```

---

### 2. Register New User (Customer)

**Endpoint**: `POST /api_auth.php?action=register`

```
POST http://localhost/github%20REpo/servesoft/api_auth.php?action=register
```

**Headers**:
```
Content-Type: application/json
```

**Body** (raw JSON):
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+237 680 123 456",
  "password": "Test123!",
  "confirm": "Test123!",
  "role": "customer",
  "town": "Douala"
}
```

**Expected Response**:
```json
{
  "success": true,
  "message": "Account created successfully",
  "userId": 1
}
```

---

### 3. Register New User (Admin)

**Endpoint**: `POST /api_auth.php?action=register`

**Body** (raw JSON):
```json
{
  "name": "Admin User",
  "email": "admin@smartbite.cm",
  "phone": "+237 680 938 302",
  "password": "Admin123!",
  "confirm": "Admin123!",
  "role": "admin",
  "town": "Yaoundé"
}
```

**Note**: Only one admin can be created. Subsequent attempts will fail.

---

### 4. Register New User (Restaurant Owner)

**Endpoint**: `POST /api_auth.php?action=register`

**Body** (raw JSON):
```json
{
  "name": "Restaurant Owner",
  "email": "owner@restaurant.cm",
  "phone": "+237 680 111 222",
  "password": "Owner123!",
  "confirm": "Owner123!",
  "role": "owner",
  "town": "Douala"
}
```

---

### 5. Register New User (Delivery Agent)

**Endpoint**: `POST /api_auth.php?action=register`

**Body** (raw JSON):
```json
{
  "name": "Delivery Agent",
  "email": "agent@smartbite.cm",
  "phone": "+237 680 333 444",
  "password": "Agent123!",
  "confirm": "Agent123!",
  "role": "agent",
  "town": "Douala"
}
```

---

### 6. Login

**Endpoint**: `POST /api_auth.php?action=login`

```
POST http://localhost/github%20REpo/servesoft/api_auth.php?action=login
```

**Headers**:
```
Content-Type: application/json
```

**Body** (raw JSON):
```json
{
  "email": "john.doe@example.com",
  "password": "Test123!"
}
```

**Expected Response**:
```json
{
  "success": true,
  "user": {
    "id": "u1",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "phone": "+237 680 123 456",
    "role": "customer",
    "roleData": {
      "type": "customer",
      "id": 1
    },
    "allRoles": [
      {
        "type": "customer",
        "id": 1
      }
    ]
  }
}
```

**Important**: After login, Postman will store the session cookie automatically. All subsequent requests will use this session.

---

### 7. Check Authentication Status

**Endpoint**: `GET /api_auth.php?action=check`

```
GET http://localhost/github%20REpo/servesoft/api_auth.php?action=check
```

**Headers**:
```
Content-Type: application/json
```

**Expected Response** (if logged in):
```json
{
  "authenticated": true,
  "user": {
    "id": "u1",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "phone": "+237 680 123 456",
    "role": "customer",
    "roleData": {
      "type": "customer",
      "id": 1
    }
  }
}
```

**Expected Response** (if not logged in):
```json
{
  "authenticated": false
}
```

---

### 8. Logout

**Endpoint**: `GET /api_auth.php?action=logout`

```
GET http://localhost/github%20REpo/servesoft/api_auth.php?action=logout
```

**Expected Response**:
```json
{
  "success": true
}
```

---

## Admin Endpoints

**Note**: Must be logged in as admin to access these endpoints.

### 9. Get All Users

**Endpoint**: `GET /api_admin.php?action=get_users&role=ALL`

```
GET http://localhost/github%20REpo/servesoft/api_admin.php?action=get_users&role=ALL
```

**Query Parameters**:
- `role`: `ALL`, `CUSTOMER`, `ADMIN`, `MANAGER`, `DRIVER`

---

### 10. Create Restaurant

**Endpoint**: `POST /api_admin.php?action=create_restaurant`

**Body** (raw JSON):
```json
{
  "name": "Chez Marie",
  "address": "Bonamoussadi, Douala",
  "phone": "+237 680 555 666",
  "location": "Douala",
  "status": "ACTIVE"
}
```

---

### 11. Update Restaurant

**Endpoint**: `POST /api_admin.php?action=update_restaurant`

**Body** (raw JSON):
```json
{
  "restaurant_id": 1,
  "name": "Chez Marie Updated",
  "address": "Bonamoussadi, Douala",
  "phone": "+237 680 555 666",
  "location": "Douala",
  "status": "ACTIVE"
}
```

---

## Manager/Owner Endpoints

**Note**: Must be logged in as a restaurant owner/manager.

### 12. Get Restaurant Info

**Endpoint**: `GET /api_manager.php?action=get_restaurant_info`

```
GET http://localhost/github%20REpo/servesoft/api_manager.php?action=get_restaurant_info
```

---

### 13. Add Menu Item

**Endpoint**: `POST /api_manager.php?action=add_menu_item`

**Body** (raw JSON):
```json
{
  "name": "Ndolé",
  "description": "Traditional Cameroonian dish with bitter leaves",
  "category": "Main Course",
  "price": 2500,
  "available": true
}
```

---

### 14. Update Menu Item

**Endpoint**: `POST /api_manager.php?action=update_menu_item`

**Body** (raw JSON):
```json
{
  "menu_id": 1,
  "name": "Ndolé Special",
  "description": "Traditional Cameroonian dish with bitter leaves and fish",
  "category": "Main Course",
  "price": 3000,
  "available": true
}
```

---

### 15. Delete Menu Item

**Endpoint**: `POST /api_manager.php?action=delete_menu_item`

**Body** (raw JSON):
```json
{
  "menu_id": 1
}
```

---

### 16. Get Orders

**Endpoint**: `GET /api_manager.php?action=get_orders&status=ALL&type=ALL`

```
GET http://localhost/github%20REpo/servesoft/api_manager.php?action=get_orders&status=ALL&type=ALL
```

**Query Parameters**:
- `status`: `ALL`, `PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `COMPLETED`, `CANCELLED`
- `type`: `ALL`, `DELIVERY`, `DINE_IN`, `PICKUP`

---

### 17. Update Order Status

**Endpoint**: `POST /api_manager.php?action=update_order_status`

**Body** (raw JSON):
```json
{
  "order_id": 1,
  "status": "CONFIRMED"
}
```

**Status Options**: `PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `COMPLETED`, `CANCELLED`

---

## Customer Endpoints

**Note**: Must be logged in as a customer.

### 18. Get Menu

**Endpoint**: `GET /api_customer.php?action=get_menu&restaurant_id=1`

```
GET http://localhost/github%20REpo/servesoft/api_customer.php?action=get_menu&restaurant_id=1
```

---

### 19. Place Order

**Endpoint**: `POST /api_customer.php?action=place_order`

**Body** (raw JSON):
```json
{
  "restaurant_id": 1,
  "order_type": "DELIVERY",
  "delivery_address": "Akwa, Douala"
}
```

**Order Types**: `DELIVERY`, `DINE_IN`, `PICKUP`

---

### 20. Get My Orders

**Endpoint**: `GET /api_customer.php?action=get_orders`

```
GET http://localhost/github%20REpo/servesoft/api_customer.php?action=get_orders
```

---

## Delivery Agent Endpoints

**Note**: Must be logged in as a delivery agent.

### 21. Get Available Deliveries

**Endpoint**: `GET /api_driver.php?action=get_deliveries&status=ALL`

```
GET http://localhost/github%20REpo/servesoft/api_driver.php?action=get_deliveries&status=ALL
```

**Query Parameters**:
- `status`: `ALL`, `PENDING`, `ASSIGNED`, `IN_TRANSIT`, `DELIVERED`

---

### 22. Accept Delivery

**Endpoint**: `POST /api_driver.php?action=accept_delivery`

**Body** (raw JSON):
```json
{
  "delivery_id": 1
}
```

---

## Testing Tips

### 1. Create a Test Sequence

In Postman, create a Collection with this order:

1. **Check Admin** → Check if admin exists
2. **Register Admin** → Create admin account
3. **Login Admin** → Get admin session
4. **Create Restaurant** → Create test restaurant
5. **Logout**
6. **Register Owner** → Create restaurant owner
7. **Login Owner** → Get owner session
8. **Add Menu Items** → Add several menu items
9. **Logout**
10. **Register Customer** → Create customer account
11. **Login Customer** → Get customer session
12. **Get Menu** → View restaurant menu
13. **Place Order** → Create order

### 2. Environment Variables

Create a Postman Environment with these variables:

```
base_url: http://localhost/github%20REpo/servesoft
user_email: john.doe@example.com
user_password: Test123!
restaurant_id: 1
```

Then use `{{base_url}}` in your requests:
```
{{base_url}}/api_auth.php?action=login
```

### 3. Test Scripts

Add to the "Tests" tab of login request:

```javascript
// Save user info for later use
if (pm.response.code === 200) {
    const jsonData = pm.response.json();
    if (jsonData.success) {
        pm.environment.set("user_id", jsonData.user.id);
        pm.environment.set("user_role", jsonData.user.role);
    }
}
```

### 4. Common Error Responses

**401 Unauthorized**:
```json
{
  "error": "Authentication required"
}
```
→ You need to login first

**403 Forbidden**:
```json
{
  "error": "Insufficient permissions"
}
```
→ You don't have the required role

**409 Conflict**:
```json
{
  "error": "Email already exists"
}
```
→ User already registered

**400 Bad Request**:
```json
{
  "error": "All required fields must be completed"
}
```
→ Missing required fields

---

## Quick Start Testing Workflow

### Complete Test Flow (Copy to Postman)

1. **Check if admin exists**
   ```
   GET http://localhost/github%20REpo/servesoft/api_auth.php?action=checkAdmin
   ```

2. **Register as admin** (if no admin exists)
   ```
   POST http://localhost/github%20REpo/servesoft/api_auth.php?action=register

   {
     "name": "System Admin",
     "email": "admin@smartbite.cm",
     "phone": "+237 680 938 302",
     "password": "Admin123!",
     "confirm": "Admin123!",
     "role": "admin",
     "town": "Yaoundé"
   }
   ```

3. **Login as admin**
   ```
   POST http://localhost/github%20REpo/servesoft/api_auth.php?action=login

   {
     "email": "admin@smartbite.cm",
     "password": "Admin123!"
   }
   ```

4. **Create restaurant**
   ```
   POST http://localhost/github%20REpo/servesoft/api_admin.php?action=create_restaurant

   {
     "name": "Chez Marie",
     "address": "Bonamoussadi, Douala",
     "phone": "+237 680 555 666",
     "location": "Douala",
     "status": "ACTIVE"
   }
   ```

5. **Logout**
   ```
   GET http://localhost/github%20REpo/servesoft/api_auth.php?action=logout
   ```

6. **Register as customer**
   ```
   POST http://localhost/github%20REpo/servesoft/api_auth.php?action=register

   {
     "name": "John Doe",
     "email": "john@example.com",
     "phone": "+237 680 123 456",
     "password": "Test123!",
     "confirm": "Test123!",
     "role": "customer",
     "town": "Douala"
   }
   ```

7. **Get menu**
   ```
   GET http://localhost/github%20REpo/servesoft/api_customer.php?action=get_menu&restaurant_id=1
   ```

---

## Troubleshooting

### Session Issues
- Make sure cookies are enabled in Postman
- Use the same Postman tab for the entire test flow
- Check "Send cookies" in request settings

### CORS Issues
- The backend already has CORS headers configured
- Make sure you're using the correct origin

### Database Connection Issues
- Verify MySQL is running
- Check database name is `SERVESOFT`
- Verify credentials in `config.php`

---

## Notes

- All POST requests require `Content-Type: application/json` header
- Session cookies are automatically managed by Postman
- Test in order: Register → Login → Test specific role endpoints
- Always logout between role changes for testing
