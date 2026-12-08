# the-rolling-bagels

Statisk sajt som deployas från main.

- Hybrid (dec 2026): www.therollingbagels.com serveras från Cloudflare Pages (projektet the-rolling-bagels på Severals Cloudflare-konto). GitHub Action .github/workflows/cloudflare-pages.yml publicerar dit vid varje push till main (kräver hemligheten CLOUDFLARE_API_TOKEN i repot). _headers och _redirects speglar vercel.json. DNS och mejl ligger kvar hos Websupport. Vercel-projektet finns kvar för huvuddomänen, som skickar vidare till www. Ändras cache eller omskrivningar: uppdatera både vercel.json och _headers/_redirects.
