# Lab: URL-based access control can be circumvented
**Category**: Access Control — Privilege Escalation

**Difficulty**: Practitioner

**Platform**: PortSwigger Web Security Academy

**Lab Link**: https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented

**Tools used**: Burp Suite
## The Mystery

The lab had an unauthenticated admin panel at `/admin` but when I tried to open it, I got **403 Forbidden — Access denied**.

The description gave me a clue: the front-end was blocking external access to `/admin`, while the back-end framework supported the `X-Original-URL` header.

At first, I didn't know what this header did. I only knew that the issue had something to do with URL handling.

## The Idea

I started with access the `/admin`page and after getting **403 Forbidden (Access Denied)**.  I opened Burp Suite and inspected the request and looked for hidden parameters, cookies, or anything else that might help, but I couldn't find anything useful.

Then I read the description again and focused on the difference between the front-end and the back-end.

I searched for what `X-Original-URL` does and learned that some frameworks can use this header to determine which URL the back-end should process.

So I wondered: what if I put the restricted URL `/admin` in the `X-Original-URL` header?

## The Experiment

My first attempt was to request `/admin` and add the `X-Original-URL`header:

```
GET /admin HTTP/1.1
Host: <lab-host>
X-Original-URL: /admin
```

I thought this might be enough to access the page, but it still returned **403 Forbidden**.

After trying for a while, I realised why. The request line still contained `/admin`, so the front-end could block it before the back-end handled the header.

I changed the request line to an allowed path, `/login`, and kept `/admin` in the header:

```
GET /login HTTP/1.1
Host: <lab-host>
X-Original-URL: /admin
```

This time, I could access the admin panel.

## The Failure

After accessing the admin panel, I found the user list and tried to delete Carlos. The delete action generated a request for the admin delete endpoint 

```json
GET /admin/delete?username=carlos HTTP/1.1
Host: <lab-host>
```

It returned:

**403 Forbidden (Access Denied)**

It’s because I forgot to add the `X-Original-URL`, so I did this

```json
GET /login HTTP/1.1
Host: <lab-host>
X-Original-URL: /admin/delete?username=carlos
```

My attempt returned:

**400 Bad Request — Missing parameter 'username'.**

At first, I was confused because I could already open the admin panel. I went back to Burp Suite and inspected the delete request more carefully.

I had been confused by the request path and the query parameter at first, but checking the request in Burp Suite helped me work it out.

I noticed that the path was `/admin/delete`, and the query parameter was `username=carlos`. I had to keep the required parameter in the request line ; otherwise, the back-end could not identify which user to delete.

```json
GET ?username=carlos HTTP/1.1
Host: <lab-host>
X-Original-URL: /admin/delete
```

This helped me understand that changing the URL for the bypass and preserving the parameters required by the endpoint are two separate things. 

The **400 response** was not the same as the original **403 access-denied** response.

## The Discovery

After forwarding the correct request, I got the GET request for the `/admin` page again. I added the header again:

```
GET /login HTTP/1.1
Host: <lab-host>
X-Original-URL: /admin
```

The lab then completed and showed **“User deleted successfully!”**

Again Sorry Carlos…

## The Explanation

The vulnerability was caused by inconsistent URL handling between the front-end and the back-end.

The front-end checked the URL in the HTTP request line and blocked restricted paths such as `/admin`. 

However, The back-end framework supported the `X-Original-URL` header and could use that URL when routing the request.

This meant the two components could take one HTTP request differently:

- The front-end saw an allowed path, such as `/login`.
- The back-end used the path supplied in `X-Original-URL`, such as `/admin`.

## The Lesson

- When a lab description mentions a specific HTTP header, understand what it does before randomly changing requests and wasting time.
- Inspect the complete request: method, request target, headers, and query parameters.
- Keep required parameters such as `username=carlos` when modifying a request.
- A 400 response is different from a 403 response. Read the error carefully and check whether a required parameter is missing.
- Front-end filtering should never be the only protection for sensitive functionality. The back-end must enforce authorization too.
- The 400 response taught me another detail: The path tells the application which endpoint to handle; the query parameter tells it which user the action applies to.

**Key takeaway:** When the front-end and back-end process different URL values from the same request, URL-based access restrictions can be bypassed.