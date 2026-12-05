# Blank Signature (100)

**Event:** TCS HackQuest Season 11
**Category:** Web / authentication
**Flag:** `HQ11{8051e66c0f6f71cbfb2ff1079e2ff21e}`

## Challenge description

A cyberpunk-styled login page. The flavour text hints that some admin ticket or pass isn't being checked properly.

![Blank Signature challenge card on the dashboard](screenshots/01-challenge-card.png)

## Provided

- The challenge URL (`challenge.tcshackquest.com`) — a login page posting to `/auth`.

![The login page](screenshots/02-login-page.png)

## Approach

**Step 1: Try bogus credentials.** Got **Authentication Failed**, with a popup pointing at the console.

![Wrong credentials — app points you at the console](screenshots/03-auth-failed-console-hint.png)

**Step 2: Check the console.** The demo credentials were sitting in plain sight: `cyberpunk` / `edgerunners`.

![Console hint — username and password](screenshots/04-console-credentials.png)

**Step 3: Log in.** Landed on `/private` as "a common user," with two more hints on the page: inspect the auth token, and "check the biscuits" (cookies).

![Logged in as a common user — hints about the token and cookies](screenshots/05-logged-in-common-user.png)

**Step 4: Find the token.** DevTools → Storage → Cookies had a cookie named `token` holding a JWT (`HttpOnly`, `SameSite=Strict`, `Path=/`). Also visible in the raw request headers on the Network tab.

![Request headers — the token cookie going out on /private](screenshots/06-request-headers-token-cookie.png)

**Step 5: Decode the JWT.** Base64-decoded the header and payload in CyberChef, then cross-checked with a one-line Python script:

```json
{"alg": "HS256", "typ": "JWT"}
{"username": "cyberpunk", "role": "user", "iat": ..., "exp": ...}
```

![CyberChef decoding the JWT from Base64](screenshots/07-cyberchef-jwt-decode.png)

![Same decode, double-checked with a Python one-liner](screenshots/08-python-jwt-decode.png)

**Step 6: Confirm the shape at jwt.io.** Pasted the token into jwt.io's Decoder. It reads the claims fine without any secret (normal — decoding never needs the secret) and flags "Invalid Signature," which is expected since jwt.io doesn't know the server's real secret. The real question was whether the **server** actually checks that signature at all.

![jwt.io Decoder — claims readable, signature unverifiable without the real secret](screenshots/09-jwtio-decoder.png)

**Step 7: Forge a new token.** The challenge is literally called **Blank Signature**, so instead of hunting for the real secret, I switched to jwt.io's **Encoder** tab, kept the header as-is, and edited the payload:

- `"username": "cyberpunk"` → `"username": "admin"`
- `"role": "user"` → `"role": "admin"`

Signed it with jwt.io's default/arbitrary secret — I didn't know the server's real secret, and it turned out I didn't need it.

![jwt.io Encoder — payload changed to admin/admin, signed with an arbitrary secret](screenshots/10-jwtio-encoder-admin.png)

**Step 8: Swap the cookie.** Copied the newly-encoded token and replaced the `token` cookie value in DevTools → Storage, then reloaded `/private`.

![Swapping in the forged cookie from the Network/Storage panel](screenshots/11-swap-forged-cookie.png)

**Step 9: Admin access.** The app never checked that the signature matched its own secret — it just trusted the payload: **"Hello, longz! You are logged in as ADMIN."** — and the flag was right there.

![Admin access granted — flag displayed](screenshots/12-admin-access-flag.png)

## Flag

`HQ11{8051e66c0f6f71cbfb2ff1079e2ff21e}`

## Root cause

The server decodes the JWT and trusts the `username`/`role` claims without ever verifying the HS256 signature against its own secret, so a token re-signed with *any* arbitrary key is accepted just the same.

## Fix

- Verify the signature with the server's real secret on every request.
- Pin the expected algorithm server-side instead of trusting the `alg` field from the token (prevents `alg=none` and algorithm-confusion attacks too).
- Reject any token that fails verification.
- Check expiry (`exp`) on every request.

## Tools used

Browser DevTools (Console, Storage, Network), CyberChef, jwt.io (Decoder + Encoder), a short Python script to cross-check the base64 decode.
