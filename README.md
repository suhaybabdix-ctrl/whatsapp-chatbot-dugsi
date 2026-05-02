# pip install flask anthropic requestswhatsapp-chatbot-dugsi
WhatsApp Chatbot Dugsiga
python3 -c "
content = '''from flask import Flask, request
import requests, os
from anthropic import Anthropic

app = Flask(__name__)
client = Anthropic(api_key=os.environ.get(\"ANTHROPIC_API_KEY\", \"\"))
VERIFY_TOKEN = \"my_secret_token\"
WHATSAPP_TOKEN = os.environ.get(\"WHATSAPP_TOKEN\", \"\")
WHATSAPP_PHONE_ID = os.environ.get(\"WHATSAPP_PHONE_ID\", \"\")
history = {}

@app.route(\"/webhook\", methods=[\"GET\"])
def verify():
    if request.args.get(\"hub.verify_token\") == VERIFY_TOKEN:
            return request.args.get(\"hub.challenge\"), 200
                return \"Forbidden\", 403

                @app.route(\"/webhook\", methods=[\"POST\"])
                def webhook():
                    try:
                            msg = request.get_json()[\"entry\"][0][\"changes\"][0][\"value\"][\"messages\"][0]
                                    phone, text = msg[\"from\"], msg[\"text\"][\"body\"]
                                            h = history.get(phone, [])
                                                    h.append({\"role\": \"user\", \"content\": text})
                                                            reply = client.messages.create(model=\"claude-sonnet-4-20250514\", max_tokens=500,
                                                                        system=\"Waxaad tahay khabiir waxbarasho.\", messages=h).content[0].text
                                                                                h.append({\"role\": \"assistant\", \"content\": reply})
                                                                                        history[phone] = h[-20:]
                                                                                                requests.post(f\"https://graph.facebook.com/v18.0/{WHATSAPP_PHONE_ID}/messages\",
                                                                                                            headers={\"Authorization\": f\"Bearer {WHATSAPP_TOKEN}\", \"Content-Type\": \"application/json\"},
                                                                                                                        json={\"messaging_product\": \"whatsapp\", \"to\": phone, \"type\": \"text\", \"text\": {\"body\": reply}})
                                                                                                                            except: pass
                                                                                                                                return \"ok\", 200

                                                                                                                                @app.route(\"/\")
                                                                                                                                def home(): return \"<h1>Chatbot Shaqaynayaa!</h1>\"

                                                                                                                                if __name__ == \"__main__\":
                                                                                                                                    app.run(host=\"0.0.0.0\", port=5000)
                                                                                                                                    '''
                                                                                                                                    with open('main.py', 'w') as f:
                                                                                                                                        f.write(content)
                                                                                                                                        print('main.py la sameeyay!')
                                                                                                                                        "