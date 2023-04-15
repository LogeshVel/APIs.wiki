# Cookies

[Cookies notes](https://www.cookieyes.com/blog/session-cookies/)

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


![image](https://user-images.githubusercontent.com/69865283/219845401-bdd9bde9-129d-4ac0-ab1f-7daa8ce2b247.png)

**Drawback of the session based auth is that if we have multiple servers of the same app but the differnt server serves the different services we need to establish the session on each server in the same app. Since the session is stored on the same server to which we authenticate. we can also make all the servers to store and look into the same db to share the session.**

![image](https://user-images.githubusercontent.com/69865283/219846982-eb0dab0e-751d-4f66-9f21-a6ff837c6365.png)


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

**Server doesn't stores anything, it just verifies the token. The Session based auth the server stores the users info in the memory but in the token based the user information is stored in the JWT token itself.**

![image](https://user-images.githubusercontent.com/69865283/219845478-9973c3f2-05df-46d9-835d-c1fef36990ea.png)

JWT Token has 3 sections

- Header

- Payload

- Signature (Hash)


The Header has some info about the verification part


The Payload has the actual information of the user and the token expiration or issued timestamp

The Verification part is actually the main part where the above two parts + server secret is hashed and sent it to the client.


![image](https://user-images.githubusercontent.com/69865283/219848028-c7e7c8a2-3bc3-4cc9-b56e-82cd75dde171.png)

![image](https://user-images.githubusercontent.com/69865283/219848053-ee3593ea-1e85-46e3-9720-f2a6d540cae6.png)

![image](https://user-images.githubusercontent.com/69865283/219848069-cec1eec9-123a-4b88-b0e3-c6e6a228f3cc.png)

![image](https://user-images.githubusercontent.com/69865283/219848163-eb831b52-b43c-4c04-972a-7d510e536dfd.png)

![image](https://user-images.githubusercontent.com/69865283/219848205-d9386b6f-d3f1-4342-92f0-e40847c2d49b.png)

![image](https://user-images.githubusercontent.com/69865283/219848802-f3c5c68f-c2a6-4a6f-ac3c-00fee5dec4d5.png)

![image](https://user-images.githubusercontent.com/69865283/219848820-c0e60717-2567-449f-a167-96c025a45e2a.png)

![image](https://user-images.githubusercontent.com/69865283/219848826-89391481-32c1-4571-89d2-2668c9ea095b.png)





So when ever the token header or payload is tampered the hash wont match and even if the attacker tries to match the hash (verification section) they need to know the secret to match tampered data with hash.

So basically the server gets the token and tries to calculate the hash of (header + payload + secret) and then validates the calculated hash with the client provided hash.

![image](https://user-images.githubusercontent.com/69865283/219847757-2f37a20d-815f-4cbd-865c-e2e49ba5fab7.png)


# Client side storage

![image](https://user-images.githubusercontent.com/69865283/219854742-66c36425-5e53-440b-a2cb-af59567a2e97.png)

















