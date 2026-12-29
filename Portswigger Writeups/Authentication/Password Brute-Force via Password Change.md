# Lab 4: Password Brute-Force via Password Change

**Category:** Authentication – Password-based login

**Difficulty:** Practitioner

**Platform:** PortSwigger Web Security Academy

**Lab Link:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change

**Tools used:** Burp Suite — Proxy and Intruder

**Intruder attack type:** Sniper

**Payload:** PortSwigger password list

## 1. The Mystery — What I am trying to discover?

Firstly, The lab title gave me a clue that the password change feature might have a weakness.

I had two accounts:

- My account: `wiener:peter`
- Target account: `carlos`

and my goal was to discover Carlos's password and access his account. and change his password.

But first, I need to understand how the password change feature worked.

What happens when I enter the wrong current password? What happens when the new passwords do not match?

Maybe the application gives different responses that reveal something useful.

## 2. The Idea — What do I think might happen?

 A password change form usually asks for three things:

1. Current password
2. New password
3. Confirm new password

My idea was to test how the application responds when I change each value.

I wanted to figure out that error msg could tell me if the password was correct. so 

I will test this for another user account.

## 3. The Experiment — What did I try?

First, I opened my own account using:

`wiener:peter`

- Current password: `peter`
- New password: `123`
- Confirm password: `123`

I changed my password to `123`.

The application responded:

**"Your password has changed." and 200 ok in status line of the response**

Good. Now I knew that the feature was working.

Next, I started testing different situations.

**Test 1: Wrong current password with same new passwords**

When I entered an incorrect current password.

- Current password: `incorrect`
- New password: `111`
- Confirm password: `111`

```python
HTTP/2 302 Found
Location: /login
```

The application redirect me into the login page and when I tried to login my account.

I found that my account was locked for a min and the application responded:

**“You have made too many incorrect login attempts. Please try again in 1 minute(s).”**

I wrote this down in my notebook.

**Test 2: Wrong current password with different new passwords**

This time, I entered:

- Current password: `Incorrect`
- New password: `111`
- Confirm password: `222`

The response was :

**"Incorrect current password."**

that’s useful because the application check only current password and respond for it.

Then I tried something different.

**Test 3: Correct current password with different new passwords**

I entered my real current password.

But I kept the two new password fields different:

- New password: `111`
- Confirm password: `222`

This time, the application responded:

**"New password does not match."**

That was interesting.

The error message had changed!

It means the website check current password then check whether the both new passwords entered matched or not.

## 4. The Failure — What didn't work, and why?

At first I was only testing different values for my account. 

those test did not give me carlos accounts password.

but I get the idea of how can I differentiate between correct password and incorrect password.

for figuring out his password, first I have to check the burp’s request.

## 5. The Discovery — What finally worked?

so I opened Burp Suite and examined the password change request.

I found these four parameters:

```python
username=wiener&current-password=peter&new-password-1=111&new-password-2=222
```

here I discover username parameter,

I wondered:

**What if I changed my username to Carlos?**

I immediately modified the request and replaced my username with `carlos`.

As expected the application allowed me to use the password change functionality with Carlos's username.

Now I can test candidate passwords against his account.

I prepared a Burp Suite Intruder attack:

- **Attack type:** Sniper
- **Payload position:** Current password
- **Username:** `carlos`
- **New password 1:** `111`
- **New password 2:** `222`
- **Enable auto-pause** (if this appear in the response): **`New password does not match.`**

look I deliberately kept the new password different from each other.

Why ? 

because my Idea is:

| If the Password is | Response | From the Test |
| --- | --- | --- |
| Incorrect | **Incorrect current password.** | Test 2 |
| Correct | **New password does not match.** | Test 3 |

then,

I loaded the candidate password list provided by PortSwigger lab and I started the attack.

Then the attack was paused at the response that contained this

**"New password does not match."**

I had found Carlos's correct current password!

I used the discovered password to log in to Carlos's account and access his **My Account** page and then solve the lab by changing his password.

## 6. The Explanation — Why did it work?

The weakness was in the password change functionality.

The application appeared to process the information in this order:

1. Check whether the current password is correct.
2. Check whether the two new passwords match.
3. Change the password.

This created an information leak.

Think about it:

- If the current password is wrong and new passwords are same, the application says **"Incorrect current password."**
- If the current password is correct but the new passwords are different, it says **"New password does not match."**

So the application was unintentionally telling me whether a password guess was correct.

This is called an **authentication oracle**.

An oracle is something that gives you information about a hidden value based on your input.

In this case, the error msg helped me identify the correct password.

also the username parameter made this issue more serious because I could target another user account instead of being in my own account.

## 7. The Lesson — What did we learn?

This lab taught me that the password change functionality can give me more information than intended.

The important lessons:

- Always inspect the complete HTTP request.
- Check whether parameters such as `username` can be changed. (I like this one)
- Pay attention to differences in error messages. (help me get useful info)
- Test how the application validates input.
- Think about the order in which the application checks each condition.

**The biggest lesson:** An error message is not always just an error. Sometimes, it reveals information that should have remained secret.

---