### Step 1: Identify what kind of permissions access you would want implemented on your route

The first key thing to consider is understanding exactly what kind of protections you want on your routers.

On main, there are 4 primary different kinds of routers that you can join your router onto.

- Public Router

- Private Router

- Mod Router

- Various PermProtectedRouters

The way to identify which kind of router you need is to ask the following question: "Who should be given access to this route?"

Case 1. If anybody should be allowed access, regardless of if they are logged in or not, your router should be joined onto public router, which is wrapped in a normal API Router.

<img width="746" height="396" alt="image" src="https://github.com/user-attachments/assets/057bcd7b-383d-4915-bda2-c183ecfb8ec6" />

Case 2. If only users that are logged in should be able to access the route, your router should be joined onto private router, which is wrapped in an AuthProtectedRouter

<img width="735" height="266" alt="image" src="https://github.com/user-attachments/assets/266213b1-9d73-46ec-b149-2c8d42a67535" />

Case 3. If only users that are logged in and have AT LEAST ONE permission role should be able to access the route, e.g., everyone who has access to the AdminDashboard, your router should be joined onto mod router, which is wrapped in ModProtectedRouter

<img width="947" height="348" alt="image" src="https://github.com/user-attachments/assets/6bf000ce-b1ec-4580-be9a-da3122d6ea31" />

Case 4. If only users that are logged in, AND have at least one permission role, AND are required to have particular permission types, you should create a specific PermProtectedRouter or join onto an existing one.

<img width="1508" height="359" alt="image" src="https://github.com/user-attachments/assets/420d4c30-49c3-4b10-b385-d4e681b4cb73" />

For now, for step 1, just identify the kind of route you need.

### Step 2: Identify cleanly in your router file which endpoints belong to which protection

It may be the case that if you have, say, "user routes" that you may need to create multiple routers based on their level of protections required.

I have some routes in user routes that I have identified need to go on the PrivateRouter, and others I have identified need to go on the ModRouter.

The first thing I do, is to create both routers in my router file:

<img width="699" height="73" alt="image" src="https://github.com/user-attachments/assets/f6537187-164d-4740-bb2e-e4a5232ccfde" />


Notice that I just create a standard API Router, I do not manage the "protections" at all in this file, we will only do that in main later, but pay attention to the names.

Next, I identify which endpoints need which protection and I assign them to the appropriate designation

<img width="519" height="131" alt="image" src="https://github.com/user-attachments/assets/fcda43ea-b906-44fc-b4e3-b27658ab3f15" />


<img width="867" height="138" alt="image" src="https://github.com/user-attachments/assets/7867734c-e9f3-4d91-afa4-77ba794946a1" />

Here are some examples. Next, we need to import these into main.

### Step 3. Including your routers on main.py

We discussed this earlier, but just as a reminder, all you need to do is

1. Import your routers

2. Attach them to the proper router

<img width="732" height="270" alt="image" src="https://github.com/user-attachments/assets/486b5421-14cc-4319-8101-489862d9fdc7" />

<img width="1012" height="338" alt="image" src="https://github.com/user-attachments/assets/438f2942-44a8-4e0b-b80f-394043381f34" />

3. IF you created a new PermProtectedRouter, ensure they are all included in the app

<img width="699" height="206" alt="image" src="https://github.com/user-attachments/assets/9ccfa9ca-f5b0-474e-8650-a804d552114a" />

### Step 4 Using the Request State Variables

In general, we should never be taking "user id" as a parameter. It, alongside other things are acquired for you in the special protection wrappers. to access them, simply add a "request" as a parameter in your route function.

<img width="922" height="161" alt="image" src="https://github.com/user-attachments/assets/21b01727-6a28-46d1-9db1-0ad6371a4e68" />

If you are on a protected router, you have access to various state variables which you can access via

x = request.state.var_name

Across Private, Mod, and Perm protected router you will have access to

- uid: Gives you access to uid as a string of the requester
- user: Gives you access to the mongo user of the requester

For Mod protected and Perm protected ONLY (Meaning private router doesn't have access to this) you will have access to

- roles: A direct list of role ids that the user has
- perms: A dictionary item with all of their inferred permissions given to them by their roles. E.g. {'event_editing':True...}

### Step 4.5 Check the docs to make sure your routes are available

This is optional, but as a reminder during dev you can go to localhost:8000/docs to view the routes available to the app and what kind of request you must make at any given time.

### Step 5A - Web (READ THIS IF YOU ARE ON MOBILE.)

Making the API call. It's highly recommended to make your API calls in a Helper file rather than directly in your code.

It is, however, required that you use the "api" client we have created to send your API requests.

<img width="769" height="291" alt="image" src="https://github.com/user-attachments/assets/314e4d57-82ae-4b9a-9109-f852c50907f2" />

Here is an example in YoutubeHelper.tsx, notice that we wrap in try-catch, and we import the "api" that Gabriel made to actually send the request. You can use api.get, api.post, api.put, etc. It is important that you use this api client because baked into it is stuff like ensuring you properly are sending your auth token, and that you have everything set up.

<img width="729" height="424" alt="image" src="https://github.com/user-attachments/assets/0588b8ce-0346-4053-8bf2-4c0ee3cdb45e" />

If you need to include a payload, you can very simply pass it as the second argument.

You need to begin your call with "/v1" in your route, you do not need the "/api" bit, that is done for you.

### Step 5B - Mobile

This is extremely similar to web, so take the advice for it for the most part.

<img width="850" height="408" alt="image" src="https://github.com/user-attachments/assets/98d0b8ec-f6a7-4c1c-8a4d-1df9fad800bf" />

In this YoutubeHelper flutter example, we have a very very similar setup, with the api client that takes args the same way, however keep in mind I have also added a "pretty logger" for you to import and use, and the API and logger are both located in the "helper" folder.


