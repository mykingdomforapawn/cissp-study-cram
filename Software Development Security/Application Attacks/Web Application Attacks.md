Web applications run **custom code exposed to the Internet** and driven by input the user controls, so they are attacked directly and often. This note covers the flaws that are not injection (see [[Injection Attacks]]): failures of **authorization**, abuse of the **browser's trust**, and **session takeover**. The defensive side is in [[Application Security Controls]].

## Authorization Flaws

These let a user reach something they should not by changing a request, because the server did not check that this user may have it.

- **Insecure direct object reference (IDOR)** — the application exposes an internal identifier (an account number, record ID, or filename in the URL or a parameter) and does not verify the requester's right to that object. Changing `?invoice=1001` to `1002` returns someone else's data. This is **horizontal privilege escalation** (see [[Access Control Attacks]]). The fix is a **server-side authorization check on every request**, not obscure identifiers.
- **Parameter manipulation (tampering)** — changing values the application sends back and trusts: form fields, hidden fields, URL parameters, cookies (a price, a role, an account number). IDOR is one form of it. The server must **revalidate every value** and keep authoritative data such as prices on the server.
- **Directory traversal (path traversal)** — input such as `../../etc/passwd` climbs out of the intended folder to read files elsewhere on the server. Defenses: do not build paths from input, **canonicalize** the path and check it stays inside the allowed directory, and run the web server with least privilege.
- **File inclusion** — the application includes a file chosen by input. **Local file inclusion (LFI)** loads a file already on the server; **remote file inclusion (RFI)** loads and runs a file from an attacker's server, which is **code execution**. Defenses: never include files by user-supplied name, use an allowlist of permitted files, and disable remote includes.

## Cross-Site Scripting (XSS)

The application puts **untrusted input into a page without encoding it**, so the victim's browser runs the attacker's **script** as if it came from the trusted site. The script can steal session cookies, act as the user, or alter the page. The victim is the **user**, and the trust abused is **the user's trust in the site**.

- **Reflected XSS** — the script is part of the **request** (a crafted link) and is echoed straight back in the response. The victim has to be lured into clicking.
- **Stored (persistent) XSS** — the script is **saved** by the application (a comment, profile, or forum post) and runs for **every visitor** who views it. More dangerous, because no link is needed.
- **DOM-based XSS** — the flaw is in client-side script that writes input into the page, so the payload may never reach the server.

Defenses: **output encoding** in the right context, input validation, a **content security policy**, and marking session cookies `HttpOnly` so scripts cannot read them.

## Request Forgery

- **Cross-site request forgery (CSRF / XSRF)** — a malicious page or email makes the victim's **already authenticated browser** send a request to a site, which accepts it because the browser attaches the valid session cookie. The abuse is **the site's trust in the user's browser**. Defenses: **anti-CSRF tokens** unguessable per session, `SameSite` cookies, and re-authentication for sensitive actions.
- **Server-side request forgery (SSRF)** — the attacker makes the **server** send requests to a destination of their choosing, typically **internal systems** or a cloud metadata service the attacker cannot reach directly. The server's position inside the network is the abused trust. Defenses: **allowlist** permitted destinations, block internal address ranges, and segment the network (see [[Network Segmentation]]).

XSS abuses the user's trust in a site; CSRF abuses the site's trust in a user; SSRF abuses a server's trust position.

## Session Hijacking

The attacker takes over a valid session by stealing or predicting the **session token**, through XSS, network sniffing, or weak token generation, and then acts as the user without logging in. See [[Credential and Session Management]] for token handling and [[Network Attacks]] for hijacking at the network level. Defenses: encrypt all traffic, generate random tokens, regenerate the token at login, set timeouts, and mark cookies `Secure` and `HttpOnly`.

## Key Points

- **IDOR is a missing authorization check on an object**; directory traversal escapes a folder; file inclusion runs a chosen file, and remote inclusion is code execution.
- **Reflected XSS is echoed from the request; stored XSS persists and hits every visitor.**
- **XSS targets users via the site; CSRF forges a user's request using their session; SSRF makes the server call somewhere it should not.**
- **CSRF is stopped by anti-CSRF tokens; XSS by output encoding; SSRF by destination allowlists.**
- **Always authorize on the server; hiding an identifier is not access control.**
