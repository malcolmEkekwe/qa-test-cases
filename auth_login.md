# Test Cases for Auth Login

| Test Case ID | Description | Steps | Expected Result | Priority |
| --- | --- | --- | --- | --- |
| TC_LOGIN_001 | Verify successful login with valid credentials | 1. Navigate to login page
2. Enter valid username
3. Enter valid password
4. Click Login | User is redirected to dashboard | High |
| TC_LOGIN_002 | Verify login fails with invalid password | 1. Navigate to login page
2. Enter valid username
3. Enter invalid password
4. Click Login | Error message displayed: Invalid credentials | Medium |