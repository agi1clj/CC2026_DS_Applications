# P3 challenge: login and per-device access

The Infra walkthrough gives you a Cognito user pool with two users. Connect this repository to it. You write the code. This file gives hints only.

| User | Password | Claims in the ID token |
|---|---|---|
| `admin@test.com` | the password you set in Infra | `cognito:groups = ["admin"]` |
| `test@test.com` | the same password | `custom:deviceId = "device-001"` |

- **Admin** sees the data of all devices.
- **User** sees only the data of the device in the claim, and this is enforced in the **backend**. The frontend filter is only for looks.

## 1. Flow

![P3 architecture: login, token, JWT check, device filter](img/architecture.png)

1. The browser redirects to the Cognito hosted login (authorization code + PKCE).
2. Cognito redirects back to the app with a `code`. The OIDC library exchanges it for tokens.
3. The frontend calls the API with `Authorization: Bearer <id_token>`.
4. The backend checks the token (signature, issuer, audience, expiry) and reads the claims.

Use the **ID token**. It carries `custom:deviceId` and `cognito:groups`. Its `aud` claim is the app client ID. (An access token has no `aud` and no custom attributes.)

## 2. Settings you need

Public values, no secrets. Infra gives them as `cognito_issuer`, `cognito_client_id` and `cognito_hosted_ui_url` (AWS: `terraform output`; Azure track: from the user pool you created by hand).

| Variable | Used by | Example |
|---|---|---|
| `COGNITO_ISSUER` | backend, frontend | `https://cognito-idp.eu-central-1.amazonaws.com/eu-central-1_AbCdEfGhI` |
| `COGNITO_CLIENT_ID` | backend, frontend | `1abc23def4ghi5jkl6mno7pqr` |
| `COGNITO_DOMAIN` | frontend (sign-out) | `https://cc2026-xyz-dev-123456789012.auth.eu-central-1.amazoncognito.com` |

Local: put them in `.env` (see `.env.example`) and run `docker compose up --build`. The callback `http://localhost:3000/` is already allowed in the app client.
On AWS the Elastic Beanstalk environment passes them to both containers through `.env`.

## 3. Required work

### Backend (`backend/`) – about 1.5 hours

1. Add `PyJWT[crypto]` to `requirements.txt`. Read `COGNITO_ISSUER` and `COGNITO_CLIENT_ID` in `app/config.py`.
2. Create `app/auth.py` with a FastAPI dependency `current_user`. Hint:

   ```python
   jwks = jwt.PyJWKClient(f"{issuer}/.well-known/jwks.json")   # create once, it caches the keys
   key = jwks.get_signing_key_from_jwt(token)
   claims = jwt.decode(token, key.key, algorithms=["RS256"], issuer=issuer, audience=client_id)
   ```

   - No token, a bad signature, a wrong issuer or audience, or an expired token: **401**.
   - Check `claims["token_use"] == "id"`.
   - Admin: `"admin" in claims.get("cognito:groups", [])`. Otherwise read `claims.get("custom:deviceId")`. No claim: **403**.
   - Log every failure (`logging`, level WARNING). These lines are your auth log in CloudWatch.
3. Protect all `/api/*` routes with the dependency. `/health` stays public.
4. Filter on the server: a user gets only rows with `device_id == claim`. A request for another device (`?device_id=` or `/api/data/{device_id}`) gives **403**. Do not trust a device sent by the client.
5. Add `GET /api/profile`. It returns `{"email": ..., "role": "admin"}` or `{"email": ..., "role": "user", "device_id": "device-001"}`.
6. Tests (pytest). Do not call Cognito in tests. Create an RSA key with `cryptography`, sign test tokens with it, and replace the JWKS client with `app.dependency_overrides`. Cover: no token, expired, wrong audience, admin sees all devices, user sees one, user asks for another device.

   Test hint (the part students find hardest): make your own key pair, sign test tokens with it, and tell the app to trust that key.

   ```python
   from cryptography.hazmat.primitives.asymmetric import rsa
   KEY = rsa.generate_private_key(public_exponent=65537, key_size=2048)

   class FakeJwks:                                   # replaces jwt.PyJWKClient
       def get_signing_key_from_jwt(self, token):
           return type("K", (), {"key": KEY.public_key()})()

   app.dependency_overrides[get_jwks_client] = FakeJwks   # your JWKS dependency
   token = jwt.encode({"iss": ISSUER, "aud": CLIENT_ID, "token_use": "id", "sub": "u1",
                       "exp": time.time() + 300, "custom:deviceId": "device-001"}, KEY, algorithm="RS256")
   client.get("/api/data", headers={"Authorization": f"Bearer {token}"})
   ```

   Set `COGNITO_ISSUER` and `COGNITO_CLIENT_ID` in the environment before the app is imported. Clear overrides with `pop`, not `clear()`, so a later test keeps the fake keys.

If you added the P2 endpoints (`/api/energy/*`, `/api/readings/latest`), apply the same rule: the gold files have `device_id` too.

### Frontend (`frontend/`) – about 1.5 hours

1. `npm install --save-exact react-oidc-context oidc-client-ts`.
2. Extend the runtime config. `docker/40-runtime-config.sh` writes `/config.js` from the environment: add `COGNITO_ISSUER`, `COGNITO_CLIENT_ID` and `COGNITO_DOMAIN` (validate them like `API_BASE_URL`, then extend `RuntimeConfig` in `src/types.ts` and `src/config.ts`).
3. Wrap the app in `AuthProvider`. Hint:

   ```tsx
   const oidcConfig = {
     authority: COGNITO.issuer,
     client_id: COGNITO.clientId,
     redirect_uri: `${window.location.origin}/`,   // must match a callback URL of the app client
     response_type: 'code',
     scope: 'openid email profile',
     onSigninCallback: () => window.history.replaceState({}, document.title, window.location.pathname),
   }
   ```

4. `useAuth()` gives `isAuthenticated`, `user?.id_token`, `signinRedirect()` and `removeUser()`. Show a **Sign in** button when not authenticated.
5. Send `Authorization: Bearer ${auth.user.id_token}` in every `fetch`. Hint: give your fetch functions a `token` parameter and pass it from the component that calls `useAuth()`; add `token` to the dependency list of your `useEffect`, so the data reloads after login. Show a clear message for 401 and 403.
6. Show the user's email and role (admin or user) from `GET /api/profile`. For a user, show the `device_id` too.
7. Sign out: Cognito has no standard end-session endpoint. Call `removeUser()`, then go to `${COGNITO_DOMAIN}/logout?client_id=<id>&logout_uri=<encoded app URL>`. The logout URI must also be in the app client (`logout_urls`).

## 4. Check your result

| Step | Expected |
|---|---|
| Open the app, not signed in | Sign-in button, no data |
| Sign in as `admin@test.com` | Role `admin`, all 5 devices |
| Sign in as `test@test.com` | Role `user`, device `device-001`, only its rows |
| `curl <app>/api/data` without a token | 401 |
| `curl -H "Authorization: Bearer <test@ token>" "<app>/api/data?device_id=device-002"` | 403 |
| `curl <app>/health` | 200, no token needed |

To get a token for `curl`, copy `id_token` from the browser: Developer tools, Application, Session storage, key `oidc.user:...`. Decode it at jwt.io (never paste a production token there) and read the claims.

Common errors:
- `redirect_mismatch` at the login page: the redirect URI is not in `callback_urls` of the app client (trailing `/` counts).
- Always 401 with a valid login: wrong `COGNITO_CLIENT_ID` (audience) or you sent the access token.
- A user gets 403 on everything: the user has no `custom:deviceId` value.
- `config.js` shows empty Cognito values: the container did not receive the variables.

## 5. Deploy

Push to `main`: the existing `deploy-aws` workflow (or the Azure workflow) builds and deploys. No new secret is needed. Keep tokens and passwords out of the repository and out of logs.
