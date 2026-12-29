# Lab: User role can be modified in user profile

**Category:** Access Control — Privilege Escalation

**Difficulty:** Apprentice

**Platform:** PortSwigger Web Security Academy

**Lab Link:** https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile

**Tools used:** Burp Suite

## The Mystery: Can we modify our role to access admin panel ?

The lab description said that the admin panel at `/admin` was only accessible to logged-in users with a `roleid` of `2`.

Firstly, I logged in with the provided credentials, `wiener:peter`,

and tried to access `/admin`. 

As Expected, the request returned `401 Unauthorized`

It means normal user account did not have permission to access the admin panel.

## The Idea

The lab title was **User role can be modified in user profile**. that’s a clue

My idea was to firstly inspect profile functionality and see whether the application allowed me to modify something related to my role.

I opened **My account** and found only an email-update form. I decided to inspect the request after changing my email.
![alt text](image-2.png)

## The Experiment

I changed my email and inspected the `POST /my-account/change-email` request in Burp Suite.

The response was `302 Found` and contained JSON data about my account:

- `username`
- `email`
- `apikey`
- `roleid`

yes I found `roleid` but it was `1`. 

Now the interesting question here is how can I modify the `roleid` → `2` in order to access the admin panel that required `roleid` 2.

but I have no Idea how can I modify the role id so, after searching and trying for a while.

I wondered what if I add the `roleid` parameter to the JSON request body.

## The Failure

So I added role id under `email`

```python
{
"email": "wiener@normal-user.net"
"roleid": 2
}
```

My first attempt returned `500 Internal Server Error`. (trying more attempts but same error)

After 5 min, When I checked the request body (with a microscope) jk.

I notice that I had forgotten a comma (**`,`**) after the email value.

The JSON was malformed, so I corrected the syntax before trying again.

## The Discovery

I added the comma and included `"roleid": 2` in the request body:

```json
{
  "email": "wiener@normal-user.net"**,**
  "roleid": 2
}
```

This time, the response showed that my account's role ID had changed to `2`.

After getting the `roleid` of 2.

I refreshed the application and opened `/admin` again. The admin panel was now accessible and showed the user `carlos` with a Delete option.

I clicked Delete, and the application displayed **“User deleted successfully!”** The lab was solved.

Once again sorry Carlos…

## The Explanation

The interesting part was the email-update endpoint accepted an extra `roleid` property from the client and applied it to my account. This help me get the privilege to access the admin panel to delete Carlos’s account.

This is an example of **mass assignment**. It happens when an application binds client-supplied fields to internal object properties without properly controlling which fields the user is allowed to change.

The endpoint should have allowed users to update only permitted fields, such as their email address. It should not have trusted a role value supplied by the client. Authorization-sensitive fields must be controlled on the server.

## The Lesson

- When a request returns an error, inspect the request syntax before assuming the application rejected the idea itself.
- Inspect the full request and response.
- Check whether profile-update endpoints accept unexpected properties.
- A server should explicitly allow only fields that the current user is authorized to change.

**Key takeaway:** A normal profile-update feature can become a privilege-escalation vulnerability when the server accepts unauthorized fields such as `roleid`.

[def]: image-1.png