# File House — file.edumatecenter.com

This isolated branch contains the original user-uploaded File House website at `site/index.html` (complete HTML + browser-side CSS/JS).

## Cloudflare deploy

1. Authorize the **Edumatecenter@gmail.com Cloudflare account** that owns `edumatecenter.com`.
2. On this branch, run `npx wrangler deploy --config wrangler.jsonc` using appropriate scoped credentials. Wrangler uploads the static assets from `site/` and configures the route `file.edumatecenter.com/*` in the existing `edumatecenter.com` zone.
3. Create/verify the proxied DNS hostname `file.edumatecenter.com` if Cloudflare has not created it automatically. Do not edit existing www or root records.
4. Verify HTTPS, Bangla/English toggle, light/dark, PDF/Image tools, external CDN JavaScript dependencies and mobile responsiveness.

Current main EduMate website and database should remain unchanged. This branch is a staging environment and does not by itself make the subdomain live.
