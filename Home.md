# Cookies

HTTP cookies are small blocks of data created by a web server while a user is browsing a website and placed on the user's computer or other device by the user's web browser. Cookies are placed on the device used to access a website, and more than one cookie may be placed on a user's device during a session.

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

![image](https://user-images.githubusercontent.com/69865283/219844139-ca03cb59-62e9-4bfd-9a50-661b878edce3.png)

![image](https://user-images.githubusercontent.com/69865283/219844585-6579f18a-c4c6-4821-8593-b5f2bb499362.png)


# Token

## Token based authentication

OAuth is the perfect example.

![image](https://user-images.githubusercontent.com/69865283/218624846-513a6483-3941-41a1-89b7-fe134977151d.png)

![image](https://user-images.githubusercontent.com/69865283/218625513-74d20672-9592-47fb-84e6-a121e65445ba.png)

![image](https://user-images.githubusercontent.com/69865283/219844613-beb1e8ca-334e-4db5-bc41-ee65d554a9da.png)


![image](https://user-images.githubusercontent.com/69865283/219844624-6daf9ef4-0ae6-40ff-9c67-34fcd82acd7b.png)

![image](https://user-images.githubusercontent.com/69865283/219844630-a5fa6da1-7e4a-47fa-9fdb-4dc99b5bc859.png)

![image](https://user-images.githubusercontent.com/69865283/219844644-27e5441a-02f9-4333-a6c1-1ae6a1490398.png)

**Main drawback is that those who have the token can do whatever it intends to do**


# JWT Token

Is for authorization. Once the user is authenticated the server will send the JWT token back to the client to be used in the subsequent requests.

