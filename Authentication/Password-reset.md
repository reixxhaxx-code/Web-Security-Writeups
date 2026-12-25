# Password Reset Broken Logic

**Platform:** PortSwigger Web Security Academy

**Category:** Authentication – Other mechanisms

**Difficulty:** Apprentice

**Lab:** Password reset broken logic

## 1. The Mystery

What if I could reset someone else's password using my own email?

sound impossible ? I’ll show you how 

In this lab the password reset logic is vulnerable.

Normally, a website sends a password-reset link to the user's email.

But what if I could use that process to change someone else's password?

Let's find out.

## 2. The Idea

I had two accounts:

- My account: `wiener`
- Target account: `carlos`

At First my hypothesis was:

**What if I requested a password reset for Carlos but used my own account to receive the reset link?**

Could I change his password?

## 3. The Experiment

I opened the login page and I entered `carlos` as the username. 

and then clicked **Forgot your password?**

When the website asked for the email address, I entered my own username, `wiener`.

I received the reset link in my email client.

I opened it and the page has:

new password: 123.

confirm new password: 123 (I entered) 

and click Submit !!

Then I tried logging in:

- Username: `carlos`
- Password: 123

-( I got `Invalid username or password.`)-

It failed. 

When I tried with my own account  “”It worked with that password.””

So my first attempt changed my own password, not Carlos's. 

## 4. The Failure

My first idea didn't work.

I thought requesting a reset for Carlos and receiving the link myself would be enough.

But the website changed my own password.

But why and which username website decided to change for the password ? 

to answer this question 

I needed to understand how the password-reset function works.

I decided to investigate the request using Burp Suite.

## 5. The Discovery

I repeated the password-reset process for my own account.

With Burp Suite running, I intercepted the password-change request.

I found these parameters:

```
temp-forgot-password-token=REDACTED
&username=wiener
&new-password-1=123
&new-password-2=123
```

I noticed the `username` parameter.

It contained `wiener`.

A question came to my mind:

**What if I changed `wiener` to `carlos`?**

I modified the username and forwarded the request. I left the token and other parameters unchanged.

The website accepted the request.

Now I tried logging in:

- Username: `carlos`
- Password: `123`

**““Success! I was inside Carlos's account.””**

I opened the **My account** page and solved the lab.

## 6. The Explanation

The website had two problems.

**1. The reset token was not properly checked.**

When submitting the new password, the application did not verify the reset token.

**2. The username was trusted.**

The application used the `username` parameter to decide whose password to change.

I could modify it from `wiener` to `carlos`.

This allowed me to change Carlos's password and access his account.

A secure application must validate the reset token and make sure it belongs to the correct account.

## 7. The Lesson

This lab taught me:

- Firstly understand the workflow of the function.
- failure can help me asking the right questions.
- Password-reset requests need proper server-side authorization.
- A reset token must be linked to the correct user account.
- Burp Suite helps test how applications handle modified requests.

**How can developers prevent this?** 

- Validate reset tokens on the server.
- Link each token to one specific account.
- Check that the user is authorized to change that account's password.
- Expire tokens after a short time.
- Allow each token to be used only once.

---

**Final thought**

I started by experimenting with the password-reset form.

But the real discovery came when I looked inside the HTTP request.

> “See what is unseen and think out of the box”
>