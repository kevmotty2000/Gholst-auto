# Gholst-auto
base = "/mnt/data/gholst-auto-site"
os.makedirs(base, exist_ok=True)

netlify_toml = """# netlify.toml — Gholst auto
[build]
  publish = "."
  functions = "netlify/functions"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "no-referrer-when-downgrade"
    Permissions-Policy = "geolocation=(), microphone=(), camera=()"
    Strict-Transport-Security = "max-age=31536000; includeSubDomains; preload"

# Redirect legacy /book to the function if needed
[[redirects]]
  from = "/book"
  to = "/.netlify/functions/book"
  status = 307
  force = true
"""

with open(os.path.join(base, "netlify.toml"), "w", encoding="utf-8") as f:
    f.write(netlify_toml)

# Zip folder
zip_path = "/mnt/data/gholst-auto-website-netlify.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for root, _, files in os.walk(base):
        for name in files:
            full = os.path.join(root, name)
            rel = os.path.relpath(full, base)
            z.write(full, arcname=f"gholst-auto-site/{rel}")