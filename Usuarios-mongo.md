> use admin
> db.auth("admin", "password")
> db.addUser({ user:"boss", pwd:"password", roles:["userAdminAnyDatabase"] })