# Database
## Table: SYS_USERS
### Insert/Update triggers for encrypting and storing a new unencrypted password
## Function:AUTHENTICATE_SYS_USER_FUNC(sys_user_name VARCHAR(64), unencrypted_user_password VARCHAR(64))
## Extension: create extension pgcrypto;