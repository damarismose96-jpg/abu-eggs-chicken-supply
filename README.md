# Abu Eggs and Chicken Supply website

A responsive business website for Abu Eggs and Chicken Supply, Nakuru, with product information, contact links, an order form and a Safaricom Daraja STK Push integration starter.

## 1. Requirements

- Node.js 18 or newer
- A Safaricom Daraja account and approved shortcode for live payments
- A public HTTPS website URL for the M-Pesa callback when using Daraja

## 2. Run the website on your computer

1. Extract the ZIP file.
2. Open a terminal in the extracted project folder.
3. Run `npm install`.
4. Copy `.env.example` to a new file named `.env`.
5. Run `npm start`.
6. Open `http://localhost:3000`.

The website pages and order form can be previewed locally. M-Pesa checkout will show a setup message until Daraja credentials are configured.

## 3. Configure M-Pesa

1. Register/sign in to Safaricom Daraja and create an app.
2. Obtain the Consumer Key and Consumer Secret.
3. Obtain the correct shortcode and Lipa Na M-Pesa passkey for your account.
4. Set `DARAJA_ENV=sandbox` while testing, then use `production` only after Safaricom has approved your live setup.
5. Put your credentials in `.env`. Never put secret credentials in browser JavaScript or publish the `.env` file.
6. Deploy this Node.js server to a host that supports Node.js and HTTPS.
7. Set `CALLBACK_URL` to your deployed public HTTPS address ending in `/api/mpesa/callback`.
8. Test the full payment flow in sandbox before switching to live.

The example callback logs the callback payload but does not create a permanent order database or verify and reconcile payments. Before taking real customer payments, add persistent order storage and verify the callback result and transaction details with Safaricom. Do not treat a successful STK prompt request as proof of payment.

## 4. Business details to edit

- Phone and WhatsApp number: search for `0740284747` and `254740284747` in `public/index.html`.
- Location and business copy: edit `public/index.html`.
- Product list: edit the product cards and the product dropdown in `public/index.html`.
- Prices are shown as "Price on enquiry" because no prices were provided. Customers should agree the total with the business before entering the amount in the order form.

## 5. Important security notes

- Keep `.env` private and do not upload it to a public repository.
- Do not ask customers for their M-Pesa PIN.
- Use HTTPS in production.
- The sample server validates input but is a starter, not a complete production order-management system.
- Add rate limiting, persistent order records, callback signature/transaction validation, monitoring and proper payment reconciliation before launch.
