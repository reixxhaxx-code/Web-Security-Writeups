# Lab 1: Username Enumeration via Account Lock

**Category:** Authentication – Password-based Login

**Difficulty:** Practitioner

**Platform:** PortSwigger Web Security Academy

**Lab Link:** Open Lab

## 1. The Mystery: Can We Find a Real Username?

Imagine you are looking at a login page, but you don't know which usernames are real.

You try a random username and enter a wrong password.

The website :

`Invalid username or password.`

You try another username. The website gives you the same message.

interesting isn’t it ?

The website isn’t telling us whether username exist or not.

So I decided to find another way.

## 2. Understanding the Idea

Many websites have a security feature called **Account Lockout**. (I know this because of lab name)

It works like this:

If someone enters the wrong password too many times, the website temporarily locks the account.

But…

What if the website only locks accounts that actually exist?

Think about it:

- Real username → Can eventually get locked. (after some few attempts)
- Fake username → Nothing to lock. (after same few attempts)

This could help us find real username.

**This is called Username Enumeration**.

It means finding out which usernames belongs to real accounts.

## 3. First Investigation: Checking Error Messages

I started with the simplest test.

I entered different usernames with incorrect passwords.

I checked whether the website showed different error messages.

**What I found:**

Every attempt returned the same error message.

No clue here!

## 4. Second Investigation: Comparing HTTP Responses

Maybe the website was hiding information in its HTTP responses.

An HTTP response is simply the answer a website sends back after receiving a request. (googled for a good writeup)

I checked three things:

- Status code: Was the request successful or unsuccessful?
- Response length: Was one response longer than another?
- Response content: Was there any hidden difference?

I tested 99 fake usernames and 1 real username. ( the given username list contains 100 usernames)

**What I found:**

All responses had the same status code and length.

Another dead end!

## 5. Third Investigation: Checking Response Time

I had another idea.

What if the website takes more time to check a real username than a fake one?

My thinking was:

- Real username: The website might check the password before rejecting it. (and takes some extra time)
- Fake username: The website might reject it immediately.

If that happened, response time could reveal valid usernames.

I used Burp Suite Intruder with a Sniper attack to test 100 usernames.

**What I found:**

The response times were almost the same.

So, no clue here !

Three attempts, and still no username!

But I hadn't investigated the account lockout feature yet.

## 6. The Breakthrough: Account Lockout!

Now I started thinking about the account lockout feature.

What if I sent several wrong login attempts using the same username?

If the username belonged to a real account. the website would eventually locks it after some N number of attempts.

but I was confused how many attempts it might required to lock the account. 

I decided to test this idea with ( 5 attempts)

### Setting up Burp Suite Intruder

I used a Sniper attack.

I configured:

- First payload position: Username list (edited this list with writing the python programme so every username repeated 5 times.

with invalid password.

btw after checking the solution I found my approach is unique, but :| little bit lengthy.

what you can do instead: Cluster Bomb attack + 1st payload $username$ and empty payload $$ after password(invalid) repeated five times. like this 

`username=§candidate-username§&password=invalid§§`

### What happened?

Most usernames returned the same error message.

But one username behaved differently !!

Starting from its third attempt, the response became longer.

I opened the response and found this message:

`You have made too many incorrect login attempts.`

Wait... what?

This was the clue I was looking for!

The website had revealed that this username belonged to a real account.

**I had successfully found a valid username!**

## 7. Finding the Password

Now I had a valid username.

But I still needed its password.

I used Burp Suite Intruder again.

This time, I kept the username fixed (valid one I found) and tested different passwords from the given password list.

My configuration:

- Attack type: Sniper.
- Username: Previously discovered username.
- Password: Candidate passwords from given list.
- Grep-Extract: Used to identify the usual login error message.

I looked for a response that didn't contain the usual error.

After the account lockout period had passed, I checked the results.

`HTTP/1.1 302 Found`

The usual error message was also missing.

A 302 response is a redirect. By itself, it alone doesn’t prove the password is correct.

So I tried logging in with those credentials.

And it worked!

**Lab solved!**

## 8. What Actually Happened?

Let's understand the main problem.

The website was doing a good job of hiding usernames through normal login error messages.

But it forgot something important.

Its account lockout feature worked differently for real and fake usernames.

| Username | What happened |
| --- | --- |
| Real username | Eventually triggered account lockout |
| Fake username | Never triggered account lockout |

This small difference allowed us to identify real usernames.

**The website's own security feature accidentally helped us discover valid accounts.**

## 9. How Can Developers Fix This?

Developers should make sure that security features don't reveal whether an account exists.

Some ways to improve security (searched with chatgpt):

1. Show consistent login error messages.
2. Design account lockout responses carefully so they don't reveal account existence.
3. Add rate limits to stop repeated login attempts.
4. Monitor suspicious login activity.
5. Use temporary account restrictions carefully.

## 10. What I Learned

This lab taught me something important.

At first, I tried finding usernames through error messages, response lengths, and response times.

None of these methods worked.

Then I started looking at a completely different feature: account lockout.

And that was where I found the vulnerability.

lesson learned: 

**Sometimes, a website can hide info in its msg but accidentally reveal it through its actions.**

---