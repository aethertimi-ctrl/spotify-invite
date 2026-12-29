# Spotify Invite

A lightweight, mobile-friendly referral page that lets visitors send their WhatsApp number to the page owner, then claim a Spotify referral link.

The project is a single static HTML page and does not use a framework, database, or backend.

## How it works

1. The visitor enters a Nigerian local number or an international number.
2. The page validates the number and requires consent before continuing.
3. A prefilled WhatsApp message opens for the configured page owner.
4. After opening WhatsApp, the visitor can select the Spotify invite link.

The page currently performs all logic in the browser. It does not save, transmit, or store phone numbers outside the visitor's WhatsApp message.

## Run locally

Open `index.html` directly in a browser, or serve the project with any static web server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Configuration

Update the two values in the `EDIT THESE` section near the bottom of `index.html`:

```js
const MY_WHATSAPP = "2348139342375";
const REFERRAL = "https://open.spotify.com/referral/...";
```

- `MY_WHATSAPP`: WhatsApp country code and phone number with no `+` or spaces.
- `REFERRAL`: the Spotify referral or invite URL to show after WhatsApp is opened.

## Deployment

Deploy `index.html` to GitHub Pages or any static hosting provider:

- **GitHub Pages:** From the repository settings, enable Pages and deploy from the `main` branch, using the repository root.
- **Other hosts:** Upload `index.html` unchanged to the public web directory.

## Number validation

The form accepts Nigerian numbers beginning with `080`, `081`, `090`, or `091` and international numbers beginning with `+` and a country code. It normalizes Nigerian local numbers to the `+234` format for the prefilled message.

## Privacy and disclaimer

Phone numbers are used only in the URL for the visitor's prefilled WhatsApp message and are not sent to or stored by this page. Visitors should review WhatsApp and Spotify privacy terms before sharing or using personal information.

This is a personal referral page. It is not operated by or affiliated with Spotify, and Spotify terms apply to the referral offer.
