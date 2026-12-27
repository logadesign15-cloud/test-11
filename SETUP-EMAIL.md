# NESH booking email — Google Gmail API over HTTPS

This version removes Resend. Booking notifications are sent using the official Gmail API with OAuth 2.0. No Gmail password or app password is used.

## 1. Create Google OAuth credentials

1. Open https://console.cloud.google.com/ and sign in with the Gmail account that will send booking emails (ideally `computerservicesnesh@gmail.com`).
2. Create or select a Google Cloud project.
3. Open **APIs & Services → Library**, search for **Gmail API**, and enable it.
4. Open **Google Auth Platform**. Configure the app name and support email. For a personal/internal one-account setup, add the sending Gmail account as a test user if the app is in Testing mode.
5. Under **Clients**, create an **OAuth client ID**. Choose **Web application** if using the OAuth Playground redirect below, or use the client type supported by your setup. Copy the Client ID and Client Secret.
6. If you created a **Web application** OAuth client, add `https://developers.google.com/oauthplayground` under **Authorized redirect URIs** and save. Open https://developers.google.com/oauthplayground/ . Click the settings gear, enable **Use your own OAuth credentials**, and enter the Client ID and Client Secret.
7. In Step 1, enter this scope: `https://www.googleapis.com/auth/gmail.send` and authorize using the Gmail account that should send the bookings.
8. In Step 2, click **Exchange authorization code for tokens**. Copy the **Refresh token**. Treat it like a password. Do not share it in chat or commit it to GitHub.

Important: if the OAuth consent screen is External and remains in Testing mode, Google generally expires refresh tokens after 7 days for Gmail scopes. For reliable long-term production use, you may need to publish the consent screen and complete Google verification for the Gmail scope. Keep the OAuth secrets private.

## 2. Add environment variables in Vercel

Open Vercel → your NESH project → Settings → Environment Variables. Add these for **Production**:

- `GOOGLE_CLIENT_ID` = OAuth Client ID
- `GOOGLE_CLIENT_SECRET` = OAuth Client Secret
- `GOOGLE_REFRESH_TOKEN` = OAuth Refresh Token
- `BOOKING_TO_EMAIL` = `computerservicesnesh@gmail.com`

Save, then redeploy the latest deployment. Remove the old `RESEND_API_KEY` and `BOOKING_FROM_EMAIL` variables after confirming the Gmail version is deployed; this code does not use them.

## 3. Check configuration

Open `/api/booking?check=1` on your deployed website. The response should show version `gmail-api-https-2026-12-28`, all three `GOOGLE_*` entries as `configured`, and `ready_to_send: true`.

This diagnostic only confirms that environment variables exist. Submit a test booking and confirm the email arrives. If it fails, check Vercel → Deployments → Functions/Logs for the Gmail API error. Never share OAuth secrets or refresh tokens.

The Gmail account used to authorize OAuth is the sender. The recipient defaults to `computerservicesnesh@gmail.com`.
