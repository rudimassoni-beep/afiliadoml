from flask import Flask, render_template, request, jsonify, session, redirect, url_for
from flask_cors import CORS
import os, requests, json, base64, re
from datetime import datetime
from apscheduler.schedulers.background import BackgroundScheduler
from dotenv import load_dotenv
import urllib.parse

load_dotenv()
app = Flask(__name__)
app.secret_key = os.getenv("SECRET_KEY", "dev-secret-key-change-in-prod")
CORS(app)

scheduler = BackgroundScheduler()
scheduler.start()

# ─── In-memory queue (use Redis/DB in production) ───────────────────────────
scheduled_posts = []

# ════════════════════════════════════════════════════════════════
#  MERCADO LIVRE – Afiliados API
# ════════════════════════════════════════════════════════════════

ML_CLIENT_ID     = os.getenv("ML_CLIENT_ID", "")
ML_CLIENT_SECRET = os.getenv("ML_CLIENT_SECRET", "")
ML_REDIRECT_URI  = os.getenv("ML_REDIRECT_URI", "http://localhost:5000/ml/callback")

def ml_get_token_from_session():
    return session.get("ml_access_token")

def ml_refresh_if_needed():
    refresh = session.get("ml_refresh_token")
    if not refresh:
        return False
    r = requests.post("https://api.mercadolibre.com/oauth/token", data={
        "grant_type": "refresh_token",
        "client_id": ML_CLIENT_ID,
        "client_secret": ML_CLIENT_SECRET,
        "refresh_token": refresh
    })
    if r.ok:
        data = r.json()
        session["ml_access_token"]  = data["access_token"]
        session["ml_refresh_token"] = data.get("refresh_token", refresh)
        return True
    return False

@app.route("/ml/auth")
def ml_auth():
    url = (
        "https://auth.mercadolibre.com.br/authorization"
        f"?response_type=code&client_id={ML_CLIENT_ID}"
        f"&redirect_uri={urllib.parse.quote(ML_REDIRECT_URI)}"
    )
    return redirect(url)

@app.route("/ml/callback")
def ml_callback():
    code = request.args.get("code")
    r = requests.post("https://api.mercadolibre.com/oauth/token", data={
        "grant_type": "authorization_code",
        "client_id": ML_CLIENT_ID,
        "client_secret": ML_CLIENT_SECRET,
        "code": code,
        "redirect_uri": ML_REDIRECT_URI
    })
    if r.ok:
        data = r.json()
        session["ml_access_token"]  = data["access_token"]
        session["ml_refresh_token"] = data.get("refresh_token")
        session["ml_user_id"]       = data.get("user_id")
        return redirect("/?connected=ml")
    return redirect("/?error=ml_auth_failed")

@app.route("/api/ml/status")
def ml_status():
    token = ml_get_token_from_session()
    return jsonify({"connected": bool(token)})

@app.route("/api/products/search")
def search_products():
    token = ml_get_token_from_session()
    if not token:
        return jsonify({"error": "Mercado Livre não conectado"}), 401

    query     = request.args.get("q", "")
    category  = request.args.get("category", "")
    min_price = request.args.get("min_price", "")
    max_price = request.args.get("max_price", "")
    limit     = int(request.args.get("limit", 12))

    params = {"limit": limit, "sort": "relevance"}
    if query:    params["q"]          = query
    if category: params["category"]   = category
    if min_price: params["price"]     = f"{min_price}-*"
    if max_price:
        lo = min_price if min_price else "0"
        params["price"] = f"{lo}-{max_price}"

    headers = {"Authorization": f"Bearer {token}"}
    r = requests.get("https://api.mercadolibre.com/sites/MLB/search", params=params, headers=headers)

    if r.status_code == 401:
        ml_refresh_if_needed()
        token = ml_get_token_from_session()
        headers = {"Authorization": f"Bearer {token}"}
        r = requests.get("https://api.mercadolibre.com/sites/MLB/search", params=params, headers=headers)

    if not r.ok:
        return jsonify({"error": "Erro ao buscar produtos"}), 500

    items = r.json().get("results", [])
    products = []
    for it in items:
        img = it.get("thumbnail", "").replace("I.jpg", "O.jpg")  # higher res
        products.append({
            "id":        it["id"],
            "title":     it["title"],
            "price":     it["price"],
            "currency":  it.get("currency_id", "BRL"),
            "image":     img,
            "url":       it.get("permalink", ""),
            "seller":    it.get("seller", {}).get("nickname", ""),
            "condition": it.get("condition", "new"),
        })
    return jsonify({"products": products})

@app.route("/api/products/affiliate-link")
def affiliate_link():
    """Generate affiliate tracking link via ML Afiliados"""
    token = ml_get_token_from_session()
    if not token:
        return jsonify({"error": "Não conectado"}), 401

    product_url = request.args.get("url", "")
    user_id     = session.get("ml_user_id", "")

    # ML Afiliados deep link format
    encoded = urllib.parse.quote(product_url, safe="")
    affiliate_url = f"https://mercadolivre.com/sec/afiliados?url={encoded}&source={user_id}"
    return jsonify({"affiliate_url": affiliate_url})

# ════════════════════════════════════════════════════════════════
#  INSTAGRAM – Graph API
# ════════════════════════════════════════════════════════════════

IG_APP_ID       = os.getenv("IG_APP_ID", "")
IG_APP_SECRET   = os.getenv("IG_APP_SECRET", "")
IG_REDIRECT_URI = os.getenv("IG_REDIRECT_URI", "http://localhost:5000/ig/callback")

@app.route("/ig/auth")
def ig_auth():
    scope = "instagram_basic,instagram_content_publish,pages_read_engagement"
    url = (
        f"https://www.facebook.com/v19.0/dialog/oauth"
        f"?client_id={IG_APP_ID}"
        f"&redirect_uri={urllib.parse.quote(IG_REDIRECT_URI)}"
        f"&scope={scope}"
        f"&response_type=code"
    )
    return redirect(url)

@app.route("/ig/callback")
def ig_callback():
    code = request.args.get("code")
    # Exchange code for short-lived token
    r = requests.get("https://graph.facebook.com/v19.0/oauth/access_token", params={
        "client_id": IG_APP_ID,
        "client_secret": IG_APP_SECRET,
        "redirect_uri": IG_REDIRECT_URI,
        "code": code
    })
    if not r.ok:
        return redirect("/?error=ig_auth_failed")

    short_token = r.json()["access_token"]
    # Exchange for long-lived token (60 days)
    r2 = requests.get("https://graph.facebook.com/v19.0/oauth/access_token", params={
        "grant_type": "fb_exchange_token",
        "client_id": IG_APP_ID,
        "client_secret": IG_APP_SECRET,
        "fb_exchange_token": short_token
    })
    long_token = r2.json().get("access_token", short_token) if r2.ok else short_token
    session["ig_token"] = long_token

    # Get IG Business Account ID
    pages = requests.get("https://graph.facebook.com/v19.0/me/accounts", params={"access_token": long_token})
    if pages.ok and pages.json().get("data"):
        page = pages.json()["data"][0]
        page_token = page["access_token"]
        page_id    = page["id"]
        ig_r = requests.get(f"https://graph.facebook.com/v19.0/{page_id}", params={
            "fields": "instagram_business_account",
            "access_token": page_token
        })
        if ig_r.ok:
            ig_id = ig_r.json().get("instagram_business_account", {}).get("id")
            session["ig_account_id"]  = ig_id
            session["ig_page_token"]  = page_token

    return redirect("/?connected=ig")

@app.route("/api/ig/status")
def ig_status():
    token = session.get("ig_token")
    ig_id = session.get("ig_account_id")
    return jsonify({"connected": bool(token and ig_id), "account_id": ig_id})

def _post_to_instagram(image_url, caption, post_type="FEED"):
    """Core function to post image to Instagram Feed or Stories"""
    ig_id    = session.get("ig_account_id")
    token    = session.get("ig_page_token") or session.get("ig_token")
    if not ig_id or not token:
        return {"success": False, "error": "Instagram não conectado"}

    media_type = "STORIES" if post_type == "STORIES" else "IMAGE"

    # Step 1: Create media container
    container_r = requests.post(
        f"https://graph.facebook.com/v19.0/{ig_id}/media",
        params={"access_token": token},
        data={
            "image_url": image_url,
            "caption": caption,
            "media_type": media_type
        }
    )
    if not container_r.ok:
        return {"success": False, "error": container_r.json().get("error", {}).get("message", "Erro desconhecido")}

    container_id = container_r.json()["id"]

    # Step 2: Publish
    publish_r = requests.post(
        f"https://graph.facebook.com/v19.0/{ig_id}/media_publish",
        params={"access_token": token},
        data={"creation_id": container_id}
    )
    if publish_r.ok:
        return {"success": True, "media_id": publish_r.json().get("id")}
    return {"success": False, "error": publish_r.json().get("error", {}).get("message")}

@app.route("/api/post/now", methods=["POST"])
def post_now():
    data       = request.json
    image_url  = data.get("image_url")
    caption    = data.get("caption")
    post_types = data.get("post_types", ["FEED"])  # ["FEED", "STORIES"]

    results = {}
    for pt in post_types:
        results[pt] = _post_to_instagram(image_url, caption, pt)

    all_ok = all(v["success"] for v in results.values())
    return jsonify({"success": all_ok, "results": results})

@app.route("/api/post/schedule", methods=["POST"])
def schedule_post():
    data = request.json
    post = {
        "id":         len(scheduled_posts) + 1,
        "image_url":  data.get("image_url"),
        "caption":    data.get("caption"),
        "post_types": data.get("post_types", ["FEED"]),
        "scheduled":  data.get("scheduled_at"),
        "status":     "scheduled",
        "product":    data.get("product", {})
    }
    scheduled_posts.append(post)
    return jsonify({"success": True, "post": post})

@app.route("/api/queue")
def get_queue():
    return jsonify({"posts": scheduled_posts})

@app.route("/api/queue/<int:post_id>", methods=["DELETE"])
def delete_from_queue(post_id):
    global scheduled_posts
    scheduled_posts = [p for p in scheduled_posts if p["id"] != post_id]
    return jsonify({"success": True})

# ════════════════════════════════════════════════════════════════
#  AI CAPTION GENERATOR (via Anthropic API key if set, else template)
# ════════════════════════════════════════════════════════════════

@app.route("/api/caption/generate", methods=["POST"])
def generate_caption():
    data    = request.json
    product = data.get("product", {})
    tone    = data.get("tone", "urgency")
    link    = data.get("affiliate_url", product.get("url", ""))

    title    = product.get("title", "Produto incrível")
    price    = product.get("price", 0)
    currency = product.get("currency", "BRL")
    price_fmt = f"R$ {price:,.2f}".replace(",", "X").replace(".", ",").replace("X", ".")

    ANTHROPIC_KEY = os.getenv("ANTHROPIC_API_KEY", "")

    if ANTHROPIC_KEY:
        try:
            prompt = f"""Você é um copywriter especialista em marketing de afiliados para Instagram brasileiro.
Gere EXATAMENTE 2 legendas criativas para Instagram sobre este produto:

Produto: {title}
Preço: {price_fmt}
Link: {link}
Tom: {tone}

Regras:
- Cada legenda deve ter emojis relevantes
- Incluir call-to-action claro
- Terminar com o link: {link}
- Adicionar 5-8 hashtags relevantes em português
- Tom "{tone}": urgência=escassez/oferta imperdível, casual=descontraído, premium=exclusividade/qualidade
- Separar as 2 legendas com o texto exato: ---LEGENDA2---

Retorne APENAS as 2 legendas, sem explicações."""

            r = requests.post("https://api.anthropic.com/v1/messages",
                headers={"x-api-key": ANTHROPIC_KEY, "anthropic-version": "2023-06-01", "content-type": "application/json"},
                json={"model": "claude-sonnet-4-20250514", "max_tokens": 800, "messages": [{"role": "user", "content": prompt}]}
            )
            if r.ok:
                text = r.json()["content"][0]["text"]
                parts = text.split("---LEGENDA2---")
                captions = [p.strip() for p in parts if p.strip()]
                return jsonify({"captions": captions[:2]})
        except Exception:
            pass

    # Fallback templates
    hashtags = {
        "urgency":  "#oferta #promoção #mercadolivre #compras #desconto #oportunidade #imperdível #afiliado",
        "casual":   "#achados #compraonline #mercadolivre #dica #produto #novidade #tendência #afiliado",
        "premium":  "#qualidade #premium #exclusivo #mercadolivre #estilo #investimento #vale #afiliado"
    }.get(tone, "#mercadolivre #oferta #afiliado")

    c1 = f"🔥 {title}\n\n💰 Por apenas {price_fmt}!\n\n⚡ Corre que é por tempo limitado!\n\n👉 Compre agora: {link}\n\n{hashtags}"
    c2 = f"✨ Você precisa ver isso! {title}\n\n💸 {price_fmt} — um baita negócio!\n\n🛒 Link na bio ou acesse: {link}\n\n{hashtags}"

    return jsonify({"captions": [c1, c2]})

# ════════════════════════════════════════════════════════════════
#  CATEGORIES
# ════════════════════════════════════════════════════════════════

ML_CATEGORIES = [
    {"id": "MLB1051",  "name": "📱 Celulares e Telefonia"},
    {"id": "MLB1648",  "name": "💻 Computação"},
    {"id": "MLB1144",  "name": "🎮 Games e Consoles"},
    {"id": "MLB1000",  "name": "🏠 Casa, Móveis e Decoração"},
    {"id": "MLB1246",  "name": "💪 Esportes e Fitness"},
    {"id": "MLB1132",  "name": "🧴 Beleza e Cuidado Pessoal"},
    {"id": "MLB1430",  "name": "👗 Moda e Roupas"},
    {"id": "MLB1499",  "name": "🔧 Ferramentas e Construção"},
    {"id": "MLB1574",  "name": "🍳 Eletrodomésticos"},
    {"id": "MLB1743",  "name": "🚗 Autos e Moto"},
    {"id": "MLB1367",  "name": "📚 Livros e Revistas"},
    {"id": "MLB1168",  "name": "🎵 Música e Instrumentos"},
]

@app.route("/api/categories")
def get_categories():
    return jsonify({"categories": ML_CATEGORIES})

# ════════════════════════════════════════════════════════════════
#  MAIN ROUTE
# ════════════════════════════════════════════════════════════════

@app.route("/")
def index():
    return render_template("index.html")

@app.route("/health")
def health():
    return jsonify({"status": "ok", "time": datetime.now().isoformat()})

if __name__ == "__main__":
    port = int(os.getenv("PORT", 5000))
    app.run(host="0.0.0.0", port=port, debug=os.getenv("FLASK_DEBUG", "false").lower() == "true")
