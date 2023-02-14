Welcome to the APIs wiki!

# Cookies

![image](https://user-images.githubusercontent.com/69865283/218623494-90a61ae0-af50-42a7-937a-621dbc29d807.png)

Once the server verifies our credentials it will also create an entry in the db with our login event and give you a session id in the form of cookie (which will be stored in the client browser)

![image](https://user-images.githubusercontent.com/69865283/218623832-3d82310a-8ca3-4eb4-9001-1bc00bb69dc7.png)

If we navigate to the second page then we dont need to enter the credentials in order to authenticate, simply our browser will send the session id that is stored in the local browser and the server validate the session id.

![image](https://user-images.githubusercontent.com/69865283/218624146-9e24f2e2-fdca-49ab-a563-e5b905172cb3.png)

Once we logout then the entry in the database will be removed and the server asks the browser to delete the cookie.

![image](https://user-images.githubusercontent.com/69865283/218624296-961c94a9-c55c-467a-9181-738549bf13f5.png)

Also, sometimes the cookie might get expire and the cookie stored in it will be worthless.

Based on the requirement the session timeout will happen.

![image](https://user-images.githubusercontent.com/69865283/218624514-8c62fe3e-9d3d-4b75-912b-f7576e2ed7e8.png)

![image](https://user-images.githubusercontent.com/69865283/218624578-eb31e2c2-3763-412e-9daa-6d06913528c6.png)


## Cookie based authentication

![image](https://user-images.githubusercontent.com/69865283/218623368-f7b38bd1-8719-4d50-836d-1a529aefda0e.png)

# Token

## Token based authentication

OAuth is the perfect example.

![image](https://user-images.githubusercontent.com/69865283/218624846-513a6483-3941-41a1-89b7-fe134977151d.png)

![image](https://user-images.githubusercontent.com/69865283/218625513-74d20672-9592-47fb-84e6-a121e65445ba.png)

# JWT Token



