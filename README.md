# NESH Computer Services — Website

Static website + Vercel serverless booking endpoint.

## Deploy to Vercel

1. Extract this project folder.
2. Upload the **contents of this folder** to your GitHub repository (so `index.html`, `booking.html`, `api/`, and `vercel.json` are at the repository root).
3. Import the repository into Vercel. Select **Other** as the framework preset. Leave the build command and output directory empty.
4. Deploy the site.
5. Configure the email provider as described below, then redeploy.

## Booking emails — required setup

The booking form sends requests to `api/booking.js`. The endpoint uses Resend's HTTPS API, which is the recommended approach for Vercel serverless functions. It sends booking notifications to:

**computerservicesnesh@gmail.com**

### A. Create the Resend account and API key

1. Create/sign in to a Resend account at https://resend.com/ using **computerservicesnesh@gmail.com** as the account email.
2. In the Resend dashboard, create an API key with permission to send emails. Copy the key; it starts with `re_`.
3. Keep the key private. Never put it in `script.js`, HTML, or any public repository.

### B. Add the Vercel environment variables

In Vercel, open your project → **Settings → Environment Variables** and add:

| Name | Value |
|---|---|
| `RESEND_API_KEY` | Your private Resend API key (`re_...`) |
| `BOOKING_TO_EMAIL` | `computerservicesnesh@gmail.com` |
| `BOOKING_FROM_EMAIL` | `NESH Computer Services <onboarding@resend.dev>` |

Select **Production** (and Preview/Development if needed). Save the variables.

**Important Resend testing restriction:** `onboarding@resend.dev` is a testing sender and can only deliver to the email address associated with your Resend account. Therefore, create/sign in to Resend using `computerservicesnesh@gmail.com` for this initial setup. If you need to send to other recipient addresses or use your own branded sender, verify a domain in Resend and change `BOOKING_FROM_EMAIL` to an address on that verified domain.

### C. Redeploy and test

Environment variable changes apply to new deployments. In Vercel → **Deployments**, redeploy the latest deployment and wait for **Ready**.

Open this URL in a browser (replace the domain if your Vercel URL differs):

`https://neshcomputerservices.vercel.app/api/booking?check=1`

The response should show:
- `RESEND_API_KEY`: `configured`
- `ready_to_send`: `true`
- `BOOKING_TO_EMAIL`: `computerservicesnesh@gmail.com`

Then submit a real test booking through the website. You should see the success message and receive the email. Check Spam/Junk the first time. The endpoint only reports success after Resend accepts the email request.

## Booking form details

Each email includes customer name, phone number, requested service, device type, preferred date, preferred time slot, service location, and job details. These are appointment requests; NESH must contact the customer to confirm the slot. The site does not store bookings in a database.

## Troubleshooting

- `RESEND_API_KEY: MISSING`: add the environment variable in Vercel and redeploy.
- `ready_to_send: false`: check the API key and recipient settings.
- Resend `401`: the API key is invalid or revoked; create a new sending key and update Vercel.
- Resend `403`: check the sender/domain verification and the testing sender's recipient restriction above.
- `404` on `/api/booking?check=1`: ensure `api/booking.js` is at the project root under the Vercel Root Directory, then redeploy.
- `Method not allowed`: the API route is deployed; the diagnostic URL must include `?check=1`.

## Security

- API credentials belong only in Vercel Environment Variables.
- Do not commit `.env` files or share API keys in chat.
- The endpoint validates booking fields, applies a basic rate limit, and includes a hidden honeypot field.

## Customising

- Public WhatsApp number: search for `601130842771` in the HTML files.
- Public email: search for `computerservicesnesh@gmail.com`.
- Colours and layout: edit `styles.css`.
