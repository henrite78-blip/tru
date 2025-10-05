# Quick Start: Postman Testing for ServeSoft

## Step 1: Import Collection & Environment

### Import the Collection
1. Open Postman
2. Click **Import** button (top left)
3. Select `ServeSoft_API_Collection.postman_collection.json`
4. Click **Import**

### Import the Environment
1. Click **Import** again
2. Select `ServeSoft_Environment.postman_environment.json`
3. Click **Import**
4. Select **"ServeSoft Local"** from the environment dropdown (top right)

## Step 2: Configure Postman for Sessions

### Enable Cookie Management
1. Go to **Settings** (⚙️ icon, top right)
2. Navigate to **General** tab
3. Ensure these are enabled:
   - ✅ **Automatically follow redirects**
   - ✅ **Send cookies**
   - ✅ **Send anonymous usage data to Postman**

### Important: Keep Same Tab
- Do NOT open requests in new tabs
- Use the same Postman window for the entire test session
- This ensures session cookies persist across requests

## Step 3: Verify Your Setup

### Check Your XAMPP/WAMP/MAMP
```bash
✅ Apache is running
✅ MySQL is running
✅ Database "SERVESOFT" exists
```

### Test Base URL
Open in browser: `http://localhost/github%20REpo/servesoft/`

You should see your ServeSoft directory.

## Step 4: Run Your First Test

### Test 1: Check Admin Status
1. In Postman, expand **Authentication** folder
2. Click **"Check Admin Exists"**
3. Click **Send**
4. You should see:
   ```json
   {
     "adminExists": false
   }
   ```

### Test 2: Register Admin User
1. Click **"Register - Admin"**
2. Review the request body (already filled)
3. Click **Send**
4. You should see:
   ```json
   {
     "success": true,
     "message": "Account created successfully",
     "userId": 1
   }
   ```

### Test 3: Login as Admin
1. Click **"Login"**
2. **IMPORTANT**: Change the email/password in the body to match admin credentials:
   ```json
   {
     "email": "admin@smartbite.cm",
     "password": "Admin123!"
   }
   ```
3. Click **Send**
4. You should see user data with `"role": "admin"`
5. **Session is now active!** 🎉

### Test 4: Create a Restaurant (Requires Admin Login)
1. Click **Admin** folder → **"Create Restaurant"**
2. Click **Send**
3. You should see success response with restaurant ID

## Step 5: Complete Test Flow

Run these in order:

1. ✅ **Check Admin Exists**
2. ✅ **Register - Admin**
3. ✅ **Login** (with admin credentials)
4. ✅ **Create Restaurant**
5. ✅ **Get All Users**
6. ✅ **Logout**
7. ✅ **Register - Customer**
8. ✅ **Login** (with customer credentials)
9. ✅ **Get Menu**
10. ✅ **Logout**

## Common Issues & Solutions

### ❌ "Authentication required" error
**Solution**: You need to login first. Run the **Login** request.

### ❌ "Insufficient permissions" error
**Solution**: You're logged in as the wrong role. Logout and login with correct user.

### ❌ Session not persisting
**Solution**:
- Make sure cookies are enabled in Postman settings
- Don't open requests in new tabs
- Use Postman Desktop app (not web version)

### ❌ "Email already exists"
**Solution**: Change the email in the request body to something unique.

### ❌ Cannot connect to localhost
**Solution**:
- Verify XAMPP/WAMP is running
- Check the base_url in environment matches your setup
- Try: `http://localhost/github%20REpo/servesoft`

## Testing Different User Roles

### Testing as Customer
1. **Logout** (if logged in)
2. **Register - Customer** or **Login** with customer credentials
3. Test customer endpoints:
   - Get Menu
   - Place Order
   - Get My Orders

### Testing as Restaurant Owner
1. **Logout**
2. **Register - Restaurant Owner** or **Login** with owner credentials
3. Test manager endpoints:
   - Get Restaurant Info
   - Add Menu Item
   - Get Orders
   - Update Order Status

### Testing as Delivery Agent
1. **Logout**
2. **Register - Delivery Agent** or **Login** with agent credentials
3. Test driver endpoints:
   - Get Available Deliveries
   - Accept Delivery

## Quick Reference: Test Accounts

After running the collection, you'll have these test accounts:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@smartbite.cm | Admin123! |
| Customer | john.doe@example.com | Test123! |
| Owner | owner@restaurant.cm | Owner123! |
| Agent | agent@smartbite.cm | Agent123! |

## Pro Tips

### 1. Use Environment Variables
Instead of hardcoding values, use:
- `{{base_url}}` for the API URL
- `{{restaurant_id}}` for restaurant ID
- `{{user_email}}` for login email

### 2. Check Response Status
- **200 OK**: Success
- **400 Bad Request**: Missing or invalid data
- **401 Unauthorized**: Not logged in
- **403 Forbidden**: Wrong role/permissions
- **409 Conflict**: Duplicate entry (e.g., email exists)

### 3. View Cookies
1. Click **Cookies** link (below Send button)
2. You should see `PHPSESSID` cookie after login
3. If no cookie, sessions won't work

### 4. Enable Request History
- Postman saves all requests in **History** (left sidebar)
- You can revisit and resend any previous request

## Next Steps

1. ✅ Test all authentication endpoints
2. ✅ Test admin endpoints (create/update restaurants)
3. ✅ Test manager endpoints (menu management)
4. ✅ Test customer endpoints (ordering)
5. ✅ Test delivery endpoints (accept deliveries)

## Need Help?

Common debugging commands:

### Check PHP Error Log
Look in XAMPP/WAMP error logs:
- XAMPP: `xampp/apache/logs/error.log`
- WAMP: `wamp/logs/apache_error.log`

### Check Database
```sql
USE SERVESOFT;

-- See all users
SELECT * FROM User;

-- See all roles
SELECT * FROM Customer;
SELECT * FROM Admin;
SELECT * FROM RestaurantStaff;

-- See restaurants
SELECT * FROM Restaurant;

-- See menu items
SELECT * FROM MenuItem;
```

### Enable PHP Error Display
In `config.php`, add:
```php
error_reporting(E_ALL);
ini_set('display_errors', 1);
```

---

Happy Testing! 🚀
