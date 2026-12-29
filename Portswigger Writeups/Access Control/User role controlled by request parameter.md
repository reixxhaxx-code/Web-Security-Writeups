# **User Role Controlled by Request Parameter**

**Category:** Access Control — Privilege Escalation

**Difficulty:** Apprentice

**Platform:** PortSwigger Web Security Academy

**Lab Link:** https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter

**Tools used:** Burp Suite

## **1. The Mystery — What are we trying to discover?**

**Lab description:** 

This lab has an admin panel at /admin, which identifies administrators using a forgeable cookie.

Solve the lab by accessing the admin panel and using it to delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

Okay, so I have to delete Carlos’s account through the admin panel at /admin.

## **2. The Idea**

I know that the application uses a cookie to identify administrators.

Maybe the cookie contains something useful.

Can I, as a normal user, modify that cookie?

Let’s try... 

## **3. The Experiment — What did we try?**

First, I logged in using `wiener:peter`.

Then I visited the /admin page, and the application returned:

`401 Unauthorized`

**“Admin interface only available if logged in as an administrator”**

So I opened Burp Suite → Proxy → HTTP history.

I inspected the HTTP request and found a cookie: **Admin=false**

```python
GET /admin HTTP/2
Host: [].web-security-academy.net
Cookie: **Admin=false**; session=[Redacted]
```

Then I had an idea of what to try next.

I turned on Intercept and tried to access the page again.

This time, I changed the **`Admin=false` to `Admin=true`**

After forwarding the request, I got access to the admin panel.

![alt text](image.png)

 Technical details:

- Request method: GET
- Request path: /admin
- Cookie name: Admin
- Original cookie value: false
- Modified cookie value: true
- Server response: 200 OK

## **4. The Failure — What didn't work?**

My first request to /admin failed because I was logged in as a normal user. The server returned `401 Unauthorized` and did not allow me to open the admin panel. 

**“Admin interface only available if logged in as an administrator”**

## **5. The Discovery — What finally worked?**

After changing `Admin=false` to `Admin=true` in the /admin request,

I could open the admin panel.

As soon as I saw the delete option next to Carlos, I clicked it.

The delete request was also sent with the `Admin=false` cookie, so I changed it to `Admin=true` again in Burp before forwarding that request. 

The application then deleted Carlos’s account, 

and the lab was solved.

Sorry, Carlos...

## **6. The Explanation — Why did it work?**

- A **cookie** is a small piece of data stored by the browser and sent to the server with matching requests. Websites can use cookies to maintain sessions or store other information.
- The application uses the cookie `Admin` to decide whether a user was an administrator.
- The application trusted a cookie value that the user could change. Because of this, a normal user could gain access to the admin panel and perform actions they were not allowed to perform.
- This is called **privilege escalation:** a user gains permissions or privileges higher than they are supposed to have.
- The application should verify the user's role on the server instead of trusting a cookie that the user can modify.

## **7. The Lesson**

- The interesting thing I discovered was that the cookie value that gave a user access to the /admin page could be controlled by the user.
- The main security weakness was that the application decided whether a user was an administrator based on a user-controlled cookie value.
- In a real application, I would test whether a normal user can modify request parameters or cookies to gain unauthorized admin access.
- The biggest lesson for me is to understand how an application identifies whether a user is an administrator, and then test that process for weaknesses.