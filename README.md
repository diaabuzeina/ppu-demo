# ppu-demo - WhatsApp FAQ bot (Meta WhatsApp Cloud API)

SQLite (faqs.csv -> faqs.db) + Whoosh search + FastAPI, deployed on Render.

## Render
- Build Command : pip install -r requirements.txt
- Start Command : uvicorn app:app --host 0.0.0.0 --port $PORT
- Environment   :
    META_TOKEN         = access token from Meta (no extra spaces / new lines)
    META_PHONE_ID      = Phone number ID of the test number
    META_VERIFY_TOKEN  = ppu-verify
    GRAPH_VERSION      = v23.0   (optional)

## Meta (developers.facebook.com)
- Webhook Callback URL : https://<your-service>.onrender.com/meta-webhook
- Verify token         : ppu-verify
- Webhook fields       : subscribe "messages"
- Graph API Explorer   : POST <WhatsApp Business Account ID>/subscribed_apps
- App settings         : Privacy policy URL = https://<your-service>.onrender.com/privacy
- Publish the app

## Routes
- /                 health check  {"status":"ok","faqs":14}
- /privacy          privacy policy page
- /meta-webhook     Meta WhatsApp Cloud API (GET verify, POST messages)
- /whatsapp-webhook Twilio (TwiML) - the chapter's original version

## Local test
pip install -r requirements.txt
python test_app.py
