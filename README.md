# Authentication Service
Service for provide authentication and user management.

## Functional Requirement
1. **User Management**
Basic function for user management in database.
- Registration: User can register using email and password
- Password Hashing: System implement hashing to password before it save into database.
- Profile management: Update user name, foto, profil, dll.

2. **Authentication**
- Login: Validating credentials using JWT.
- Logout: Remove or blacklisting token JWT.

3. **Token Lifecycle**
- Token issuance: Create JKT with fill claims (UserID, Role, Permission).
- Token Refreshing: Provide endpoint to exchange Refresh Token into new access token without re-login.
- TOken Revocation: Cancel access for user.

4. **Authorization**
- Role-Based Access Control: Administrator, Basic , etc
- Permission Mapping: Fill in information role into payload JWT.

5. *Account Recovery* (Coming soon)
- Reset Password: Send Unique Link to email for change password
- Account Locking: lock account temporaly if happen trial to login (brute force).


5. *Account Recovery* (Coming soon)
- Reset Password: Send Unique Link to email for change password
- Account Locking: lock account temporaly if happen trial to login (brute force).

## Database Scheme
```sql
-- Aktifkan ekstensi UUID
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. Tabel Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT, 
    full_name VARCHAR(100),
    provider VARCHAR(20) DEFAULT 'local',
    provider_id VARCHAR(255) UNIQUE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 2. Tabel Roles
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

-- 3. Tabel Penghubung User_Roles (Many-to-Many)
CREATE TABLE user_roles (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    role_id INTEGER REFERENCES roles(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE refresh_tokens (
    id SERIAL PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    token TEXT UNIQUE NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    is_revoked BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

INSERT INTO roles (name) VALUES ('ADMIN'), ('USER');
```
1. Table `users` is for save basic prOfile data and credential. 
2. Table `roles` contains roles list in the system.
3. Table `user_roles` is connecting `users` and `roles`.
4. Table `refresh_tokens` is using for session management.

## List API
1. **User Management & Registration**
- **Post** `/auth/register`
    - Input (Body):
    ```json
    {
        "email": "user@example.com",
        "password": "SecretPassword123",
        "full_name": "Budi Setiawan"
    }
    ```
    - Expected output:
    ```json
    {
        "message": "User registered successfully",
        "user_id": "550e8400-e29b-41d4-a716-446655440000"
    }
    ```

- **PUT** `/auth/profile`
    - Input (Header): `Authorization: Bearer <access_token>`
    - Input (Body):
    ```json
    {
    "full_name": "Budi Santoso Update",
    "metadata": {
        "bio": "Software Engineer",
        "avatar_url": "https://image.com/budi.jpg"
        }
    }
    ```
    - Expected output:
    ```json
    {"message": "Profile updated"}
    ```

2. **Authentication & Token Lifecycles**
- **POST** `/auth/login`
    - Input (Body):
    ```json
    {
        "email": "user@example.com",
        "password": "SecretPassword123"
    }
    ```
    - Expected Output:
    ```json
    {
        "access_token": "eyJhbG...", 
        "refresh_token": "def456...",
        "expires_in": 900,
        "roles": ["USER"]
    }
    ```
- **POST** `/auth/refresh`
    - Input (Body):
    ```json
    {
        "refresh_token": "def456..."
    }
    ```
    - Expected Output:
    ```json
    {
        "access_token": "eyJnew_access_token...",
        "expires_in": 900
    }

3. **Authorization (Admin Only)**
- **POST** `auth/roles/assign`
    - Input (Body):
    ```json
    {
        "user_id": "550e8400-e29b-41d4-a716-446655440000",
        "role_name": "ADMIN"
    }
    ```
    - Expected Output:
    ```json
    {"message": "Role assigned successfully"}
    ```

4. **Token Revocation & Security**
- **POST** `/auth/revoke-all`
    - Input (Header): `Authorization: Bearer <access_token>`
    - Expected Output: `{"message": "All sessions revoked"}`
