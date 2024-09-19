## User Endpoints

### 1. Registers a new user.  
POST `/api/auth/register`    
Request body: { "name": "string", "email": "string", "password": "string" }  
### 2. Login  
POST `/api/auth/login`  
Authenticates a user and returns a JWT token.  
Request body: { "email": "string", "password": "string" }  
### 3. Updates user profile details.  
PUT `/api/user/profile`  
Request body: { "name": "string", "email": "string", "password": "string" }  
### 4. Password Reset  
POST `/api/auth/password-reset`  
Sends an email to reset the user's password.  
Request body: { "email": "string" }  
