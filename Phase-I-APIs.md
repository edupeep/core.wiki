**1. Login (Name "/signin") POST**

Input  
* UserId/UserName
* Password

Output  
* UserId (auto-generated)
* UserName (unique)
* Password
* Role
* IsTempPassword
* LastLogin
* Status

**2. Forgot password (Name "/forgot") POST**

Input  
* UserId/UserName
* Password

Output  
* IsValidUser

**3. Forgot password (Name "/resetpw") POST**

Input  
* UserId/UserName
* Password

Output  
* success