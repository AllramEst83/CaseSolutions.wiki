When the solution is started for the first time a default user is generated with all the roles that exist. (currently 3 roles exist)

* admin_access
* edit_user_access
* common_user_access

All these roles originate from the class library `CaseSolutionsTokenValidationParameters`. It is in this library you shuld add or remove roles.