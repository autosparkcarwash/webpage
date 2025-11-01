# AutoSpark Car Wash v3.2

## 🇪🇸 Instrucciones
1. Descomprime `autosparkcarwash_v3.2.zip`.
2. Coloca tus imágenes en `/img`.
3. Ejecuta un servidor local:
   - `python3 -m http.server 8080`
   - o `npx serve .`
4. Abre [http://localhost:8080](http://localhost:8080)

## 🇬🇧 Instructions
1. Unzip `autosparkcarwash_v3.2.zip`.
2. Place your images inside `/img`.
3. Run a local server:
   - `python3 -m http.server 8080`
   - or `npx serve .`
4. Open [http://localhost:8080](http://localhost:8080)

---
## 🧠 generate_mockups.py
Run this script to automatically create screenshots (desktop + mobile) in `/preview/`.
Requires:
- Python 3
- Selenium & WebDriver Manager

Install dependencies:
pip install selenium webdriver-manager pillow

Run script:
python3 generate_mockups.py
