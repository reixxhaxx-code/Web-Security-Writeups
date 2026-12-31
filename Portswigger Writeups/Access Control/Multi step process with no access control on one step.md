# Lab: **Multi-step process with no access control on one step**

**Category:** Access Control — Privilege Escalation

**Difficulty:** Practitioner

**Platform:** PortSwigger Web Security Academy

**Lab Link:** https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step

**Tools used:** Burp Suite

## The Mystery:

Can I promote my own account without administrator privileges?

This lab has an admin panel with a flawed multi-step process for changing a user's role.

and provide admin credentials to get familiarize with the admin panel.

The objective is to log in to my own account and, within my own account, exploit the flawed access control to promote my account to become an admin and get admin access.

## The Idea

The lab name and description gave a clue: Maybe the final confirmation request doesn't check authorization.

So, my idea was to understand how the administrator changed a user's role.

I wanted to capture both requests and see whether the application checked administrator permissions on both steps.

## The Experiment

So, I started with logged in as `administrator` to explored how the application changes user roles.

In the admin panel, I found this:

1st step:

![alt text](image-3.png)

and then I promote Carlos to an admin by clicking on “Upgrade user”

2nd step:

![alt text](image-5.png)

Then I opened Burp suite to inspect these two requests 

I discovered:

| Step | Request | Purpose |
| --- | --- | --- |
| 1 | `POST /admin-roles` | Select the user and request an upgrade |
| 2 | `POST /admin-roles` | Confirm the upgrade |

The second request contains:

```python
action=upgrade&confirmed=true&username=carlos
```

I wondered: 

What will happen if I modify the username value to my username `wiener`?

I wanted to test whether I could use the second request to promote my own account.

## The Failure

At First, I changed the username in the second request from `carlos` to `wiener` and then sent the request.

I received:

```
HTTP/2 302 Found
Location: /admin
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

I thought it might work after checking my account, I noticed

I got the admin panel but the lab wasn’t solved.

My first attempt failed.

## The Discovery

After searching some minutes, I noticed the lab’s objective was to:

**Log in as a normal user (**`wiener`**) and promote your own account to administrator without having administrator privileges.**

I then thought about the session cookie. I was still using the administrator's session.

I replaced it with my own session cookie from my `wiener` account and sent the request again.

This time, the request worked!

My final request looked like this:

```
POST /admin-roles HTTP/2

Cookie: session=<wiener-session>

action=upgrade&confirmed=true&username=wiener
```

The application accepted the request and promoted my own account to admin.

I had successfully completed the lab without using administrator privileges.

## The Explanation

The problem was that the application did not properly check administrator permissions on the final confirmation request.

The application assume that a user could only reach the confirmation step after completing the first step through the admin panel.

But I could send the second request directly using my own session.

The application failed to check whether `wiener` was authorized to perform an admin-only action on the second (final) step .

This allowed me to escalate my privileges from a normal user to an administrator.

## The Lesson

- I learned that completing a multi-step process through the normal interface does not mean the server is enforcing access control correctly in every steps.
- Every sensitive request must independently check whether the user has permission to perform that action.

I also learned two important things:

- **Session mismatch:** Always understand which user's session is being used when testing a request. A different session can change the result of your experiment.
- **Referer header:** Don't rely on the `Referer` header for authorization. It can be modified by the client and should not be trusted as proof of permission.

The main lesson is that authorization must be checked on the server for every sensitive action, regardless of the previous step, session context or Referer header.
