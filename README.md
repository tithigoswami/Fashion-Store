# NOVA — Fashion, Beauty & Lifestyle Store

A Django e-commerce project redesigned as a modern lifestyle storefront.

## Categories
- Men's
- Women's
- Clothing
- Gadgets
- Beauty
- Accessories

## Design updates
- New NOVA visual identity
- Modern typography using DM Sans + Manrope
- Dark/light theme toggle
- Responsive navigation and product grids
- Redesigned hero, categories, product cards, cart and authentication pages
- New mobile-first spacing, rounded cards, hover transitions and modern forms
- Jewelry-specific products, category names and images removed from the active store database

## Run locally
```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
