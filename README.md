# Supreme-Googles
// Afronet VIP Access System (Node.js + Express) // Ready to deploy on Render.com // Includes: M-Pesa STK Push, Auto Verification, VIP Delivery API

const express = require("express"); const axios = require("axios"); const bodyParser = require("body-parser");

const app = express(); app.use(bodyParser.json());

// ========================== // 🔐 CONFIGURATION // ========================== const CONFIG = { CONSUMER_KEY: process.env.CONSUMER_KEY, CONSUMER_SECRET: process.env.CONSUMER_SECRET, SHORTCODE: process.env.SHORTCODE, PASSKEY: process.env.PASSKEY, CALLBACK_URL: process.env.CALLBACK_URL, // Render public URL VIP_LINK: process.env.VIP_LINK || "https://t.me/YourVIPGroup", };

// ========================== // 🔑 GENERATE MPESA ACCESS TOKEN // ========================== async function getAccessToken() { const auth = Buffer.from(${CONFIG.CONSUMER_KEY}:${CONFIG.CONSUMER_SECRET}).toString("base64");

const res = await axios.get( "https://sandbox.safaricom.co.ke/oauth/v1/generate?grant_type=client_credentials", { headers: { Authorization: Basic ${auth} }, } );

return res.data.access_token; }

// ========================== // 📲 INITIATE STK PUSH // ========================== app.post("/pay", async (req, res) => { try { const { phone, amount } = req.body; const token = await getAccessToken();

const timestamp = new Date()
  .toISOString()
  .replace(/[^0-9]/g, "")
  .slice(0, 14);

const password = Buffer.from(CONFIG.SHORTCODE + CONFIG.PASSKEY + timestamp).toString("base64");

const stk = await axios.post(
  "https://sandbox.safaricom.co.ke/mpesa/stkpush/v1/processrequest",
  {
    BusinessShortCode: CONFIG.SHORTCODE,
    Password: password,
    Timestamp: timestamp,
    TransactionType: "CustomerPayBillOnline",
    Amount: amount,
    PartyA: phone,
    PartyB: CONFIG.SHORTCODE,
    PhoneNumber: phone,
    CallBackURL: CONFIG.CALLBACK_URL,
    AccountReference: "AFRONET-VIP",
    TransactionDesc: "VIP Access Payment",
  },
  {
    headers: { Authorization: `Bearer ${token}` },
  }
);

res.json({ success: true, data: stk.data });

} catch (err) { res.json({ success: false, error: err.message }); } });

// ========================== // 🔁 MPESA CALLBACK (CONFIRM PAYMENT) // ========================== app.post("/mpesa/callback", (req, res) => { const body = req.body.Body.stkCallback;

if (body.ResultCode === 0) { console.log("PAYMENT SUCCESS ✔✔✔"); console.log(body.CallbackMetadata); } else { console.log("Payment failed ❌", body.ResultDesc); }

res.json({ status: "ok" }); });

// ========================== // 🔗 DELIVER VIP ACCESS // ========================== app.get("/vip", (req, res) => { res.json({ success: true, vip_link: CONFIG.VIP_LINK }); });

// ========================== // 🚀 START SERVER // ========================== const PORT = process.env.PORT || 3000; app.listen(PORT, () => console.log(AFRONET VIP server running on ${PORT}));
