# Backend Routes
## Endpoints Requiring Authentication
All endpoints involving creating, updating, or deleting require authentication.
**Error Response:**
-	**Status Code:** 401
-	
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Authentication required" }
  ```
## Endpoints Requiring Proper Authorization
Endpoints where a logged-in user does not have permission to modify or view another user’s portfolio.
**Error Response:**
- **Status Code:** 403
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Forbidden" }
  ```
## User Posts

