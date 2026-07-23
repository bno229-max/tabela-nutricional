# NutriScan 🌱

PWA que analisa rótulos de alimentos com IA (Google Gemini Vision). Fotografe a tabela
nutricional / lista de ingredientes e receba um **FoodScore** e explicações em linguagem simples.

## Rodar localmente
Precisa de um servidor HTTP (o service worker não funciona em `file://`):

```bash
npx serve .
# ou
python -m http.server 8080
```

Abra `http://localhost:8080`, vá em **Perfil › Chave da IA (Gemini)** e cole uma chave gratuita
de https://aistudio.google.com/app/apikey.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `nutriscan`).
2. `git remote add origin https://github.com/SEU_USUARIO/nutriscan.git`
3. `git push -u origin main`
4. No GitHub: **Settings › Pages › Branch: main / root › Save**.
5. Acesse `https://SEU_USUARIO.github.io/nutriscan/` e instale o app.

## Estrutura
- `index.html` — app completo (single-file)
- `manifest.webmanifest` — configuração PWA
- `sw.js` — service worker (cache offline)
- `icons/` — ícones do app

> ⚠️ A chave Gemini fica no navegador (localStorage). Para produção, mova-a para uma
> Cloud Function (proxy) para não expô-la.
