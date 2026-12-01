# Railway + Vercel migration (handoff for next agent)
User rule: NO Lovable Cloud / Supabase. Backend = Express in server/ on Railway; frontend = Vercel SPA via VITE_API_URL.

- [x] Supabase removed from frontend; app-store, admin, payment, auth use src/lib/api-client.ts
- [x] Server: image_url, theme/Cloudinary settings, payment_note, mark-paid, customers, make/remove admin (DB role) + env admin
- [x] Server tests pass (9/9, run against pglite-server with -e pgcrypto -m 10); app tests 17/17; typecheck OK
- [x] docs/deploy-railway.md, docs/deploy-vercel.md
- [x] Browser check (store loads from API, env admin login, Customers tab): run pglite + `node server/index.js` on :4000 and a second vite with VITE_API_URL=http://localhost:4000; test admin login, Customers tab, mark paid, product save
- [x] Verify `bun run build` produces Vercel-ready output (nitro auto-detects Vercel preset)
- [ ] Optional: move frontend into client/ (user asked for ApnaTech/client + server; kept at root because Lovable preview needs root)
- [ ] User: set Railway env vars and Vercel VITE_API_URL, then deploy
