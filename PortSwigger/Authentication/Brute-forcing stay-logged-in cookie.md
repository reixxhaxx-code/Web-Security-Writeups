# Lab 3: Brute-forcing a stay-logged-in cookie

**Category:** Authentication – other mechanism  
**Difficulty:** Practitioner  
**Platform:** PortSwigger Web Security Academy

**Lab Link:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie

## 1. The Mystery

While doing the lab, I logged in with **Stay logged in** checked.

I noticed something interesting in Burp.

The response had two cookies: `session` and `stay-logged-in`.

That made me curious. Why does the website need two cookies? What does the second one actually do?

I wanted to understand how this cookie keeps a user logged in. More importantly, could it be misused to log in as another user without knowing their password?

## 2. Understanding the Idea

At first I started with login my own account as `wiener` with `peter` and selecting **Stay logged in**.

I opened **Burp Suite > HTTP history > POST request** having parameter like:

```http
username=wiener&password=peter&stay-logged-in=on
```

I inspected the response in Burp Suite.

I found two cookies in the response headers:

- `session` — the normal session cookie.
- `stay-logged-in` — an extra cookie created when the option was selected.

After logging out, I saw a new session value (It was completely different from what I saw earlier) while the stay-logged-in cookie was empty.

## 3. The Experiment

So I tried logging in as `carlos` with an invalid password and Stay logged in enabled, first I thought the application might give me the stay-logged-in value of `carlos` ….

#### What Happened Next?

I found that the stay-logged-in cookie was also empty. my hypothesis was wrong.

I tried three login attempts and then got blocked for about one minute. This showed that the login form had an account lockout. But I needed to understand that extra cookie.

After logging in again my own account. I found something interesting….

- `session` — changed (new again)
- `stay-logged-in` — same as earlier.

now that’s a clue

## 4. The Failure

At first, I was stuck. I decoded my stay-logged-in cookie from Base64 in Inspect option in burp suite and saw a value that looked like a username, : , and a hash like value. the whole value after decoding (Base64) was like `wiener:$0M#7#1NG`

I tried searching for the hash using cyber-chef and other tools (without AI), but I did not get the answer. I spent about an hour trying to understand what the value meant. I searched and understand what is hash and encoding and encryption etc.

In fact I know that can be the password of `wiener` (`peter`).

## 5. The Discovery

After searching online, I realized the hash was the MD5 hash of my password, `peter`. ( I was right)

The cookie was in this pattern:

```text
Base64(username:MD5(password))
```

So my cookie contained my username, a colon, and the MD5 hash of my password. The whole string was then Base64-encoded.

last time, I also noticed that after logging in again, my stay-logged-in cookie stayed the same while my session cookie changed. This showed that the stay-logged-in cookie worked separately from the normal session and doesn’t have any expiry time or something.

This time I had a better plan. If I could generate the same cookie format for `carlos` using candidate passwords, I could test those values against the lab.

I wrote a Python script that took the candidate password list and, for each password:

1. Calculated its MD5 hash.
2. Added the username `carlos` and a colon before the hash.
3. Base64-encoded the complete string.

This produced a list of possible stay-logged-in cookie values for Carlos.

Here is the Python code I used:

```python
import hashlib
import base64

username = "carlos"

password_list = """
123456
password
12345678
qwerty
123456789
12345
1234
111111
1234567
dragon
123123
baseball
abc123
football
monkey
letmein
shadow
master
666666
qwertyuiop
123321
mustang
1234567890
michael
654321
superman
1qaz2wsx
7777777
121212
000000
qazwsx
123qwe
killer
trustno1
jordan
jennifer
zxcvbnm
asdfgh
hunter
buster
soccer
harley
batman
andrew
tigger
sunshine
iloveyou
2000
charlie
robert
thomas
hockey
ranger
daniel
starwars
klaster
112233
george
computer
michelle
jessica
pepper
1111
zxcvbn
555555
11111111
131313
freedom
777777
pass
maggie
159753
aaaaaa
ginger
princess
joshua
cheese
amanda
summer
love
ashley
nicole
chelsea
biteme
matthew
access
yankees
987654321
dallas
austin
thunder
taylor
matrix
mobilemail
mom
monitor
monitoring
montana
moon
moscow
"""

for password in password_list.split():
    hashed_password = hashlib.md5(password.encode()).hexdigest()
    cookie = username + ":" + hashed_password
    encoded_cookie = base64.b64encode(cookie.encode()).decode()

    print(encoded_cookie)
```

I sent the GET request to Burp Intruder, selected the `stay-logged-in` cookie value as the payload position, and paste my generated list.

I used a Sniper attack. I also added a Grep-Match rule for `Update email`. I had seen this text on my own account page, so it helped me identify a response that had reached an authenticated account page instead of an error response.

The attack found a matching response. I decoded the successful cookie and compared its hash with the values generated from my candidate list. That revealed the matching password from the list.

I then used the recovered password to access Carlos's account and open **My account**. The lab was solved.

## 6. The Explanation

The application created the stay-logged-in cookie using a predictable format:

```text
Base64(username:MD5(password))
```

Base64 is only an encoding method. It is not encryption. Anyone who gets the cookie can decode it and read the username and password hash.

MD5 is a fast, outdated hashing algorithm. It is not suitable for protecting passwords. Because the hash was not protected with a unique salt and a password-specific slow hashing method, an attacker could test many candidate passwords offline and generate matching cookie values.

The stay-logged-in cookie acted like a login credential. If an attacker guessed a valid cookie for Carlos, the application accepted it and gave access to his account without needing the normal login form.

The one-minute lockout I observed applied to my repeated login attempts. Testing the stay-logged-in cookie through the account page was a different path, so that login-form lockout did not stop this attack.

## 7. The Lesson

- A persistent login cookie must be treated like a password. Anyone who steals or guesses it may be able to access the account.
- Base64 is encoding, not encryption.
- Do not build authentication cookies directly from a username and a fast password hash.
- Use a cryptographically random, unpredictable token for persistent login.
- Store only a secure representation of the token on the server, bind it to the correct account, and support expiry and revocation.
- Use a modern password-hashing algorithm such as Argon2id, bcrypt, or scrypt for passwords.
- Test more than the login form. Other authentication paths, such as persistent-login cookies, may have separate weaknesses. (credit goes to chatgpt, I searched a lot)

**Final thought:** I first thought the stay-logged-in cookie was just another session value. After decoding it, I found that it exposed a predictable structure based on the username and password hash. That turned the cookie into something I could brute-force with a candidate list.
