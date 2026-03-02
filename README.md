# Recovered — Combined Recovery Guides

Three recovery guides bundled as one project for deployment on a single domain.

## Structure

```
/                    → Main hub (index.html)
/marathon/           → The Complete Recovery Guide for Marathon Runners
/heat/               → The Heat Race Recovery Playbook
/sick/               → Sick, Panicking, and 3 Weeks Out From Race Day
```

## Files

```
combined_project/
├── index.html           ← Main hub page
├── nginx.conf           ← Nginx config (copy to /etc/nginx/sites-available/)
├── README.md
├── marathon/
│   └── index.html       ← Self-contained (all assets inline)
├── heat/
│   ├── index.html
│   └── assets/
│       ├── index-*.js
│       └── index-*.css
└── sick/
    ├── index.html
    └── assets/
        ├── index-*.js
        └── index-*.css
```

## Deployment Options

### Option 1: Nginx (VPS / dedicated server)

1. Copy all files to `/var/www/html/`:
   ```bash
   cp -r combined_project/* /var/www/html/
   ```

2. Copy nginx config:
   ```bash
   cp nginx.conf /etc/nginx/sites-available/recovered
   ln -s /etc/nginx/sites-available/recovered /etc/nginx/sites-enabled/
   nginx -t && systemctl reload nginx
   ```

### Option 2: Netlify / Vercel (static hosting)

Create a `_redirects` file (Netlify) or `vercel.json` (Vercel) — see below.

**Netlify** — add `_redirects` file to project root:
```
/marathon/*   /marathon/index.html   200
/heat/*       /heat/index.html       200
/sick/*       /sick/index.html       200
```

**Vercel** — add `vercel.json` to project root:
```json
{
  "rewrites": [
    { "source": "/marathon/(.*)", "destination": "/marathon/index.html" },
    { "source": "/heat/(.*)", "destination": "/heat/index.html" },
    { "source": "/sick/(.*)", "destination": "/sick/index.html" }
  ]
}
```

### Option 3: Apache

Add `.htaccess` to project root:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^marathon/(.*)$ /marathon/index.html [L]
RewriteRule ^heat/(.*)$ /heat/index.html [L]
RewriteRule ^sick/(.*)$ /sick/index.html [L]
```

### Option 4: GitHub Pages

Use the Netlify `_redirects` approach or configure via `404.html` redirect trick.

## Notes

- The `marathon/index.html` is fully self-contained (all JS/CSS inlined as base64).
- The `heat/` and `sick/` projects are React SPAs with separate asset files.
- Asset paths in `heat/index.html` and `sick/index.html` have been updated to use absolute paths (`/heat/assets/...` and `/sick/assets/...`).
