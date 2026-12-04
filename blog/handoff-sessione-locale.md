Riprendi il lavoro SEO su www.toscani.store (WordPress + WooCommerce + Elementor Pro + Yoast, dietro Cloudflare piano free). Usa Claude in Chrome nel mio browser, dove sono già loggato su Cloudflare e su wp-admin.

Contesto già fatto (sessione cloud del 4/12/2026):
- Audit: https://claude.ai/artifact/D7fi2SjprYu8KURZaU7EUH
- Bozze dei 5 articoli del blog: repo fabiomru-pixel/cerca-porcini, ramo ccr-4cd60a07-t7p1yv, file blog/bozze-articoli-blog.md (con domande [DA CONFERMARE] ancora aperte)
- Schema PetStore già inserito nella pagina Contatti (id 24215). llms.txt esiste già.

Da fare adesso, in ordine:
1. Cloudflare → toscani.store → AI Crawl Control. ClaudeBot (198 riusciti / 478 non riusciti in 7 giorni) e PerplexityBot (95 / 152) falliscono spesso, GPTBot no. Trova i codici di risposta e gli URL dei tentativi falliti (Metrics o Security events filtrati per bot), capisci la causa (404 su vecchi URL, redirect, Bot Fight Mode, WAF, plugin come Really Simple Security o Turnstile) e proponimi la correzione prima di applicarla.
2. Meta-ExternalAgent: 84.320 richieste e 4,76 GB in 7 giorni. Mostrami nelle Metrics se le richieste fanno picchi; non bloccarlo senza il mio ok.
3. Velocità: LCP mobile 4,3 s. In wp-admin controlla WP Fastest Cache → opzione "Mobile" (se attiva senza Premium, i telefoni non ricevono la cache), le impostazioni di Perfmatters (cart fragments, lazy load dell'immagine principale) e in Cloudflare se c'è una regola di cache per l'HTML. Dimmi cosa trovi prima di cambiare.
Chiedimi conferma prima di ogni modifica.
