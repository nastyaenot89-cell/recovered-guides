# Recovered — Combined Recovery Guides

Five recovery guides bundled as one project for deployment on a single domain.

## Structure

```
/                        → Main hub (index.html)
/marathon/               → The Complete Recovery Guide for Marathon Runners
/heat/                   → The Heat Race Recovery Playbook
/sick/                   → Sick, Panicking, and 3 Weeks Out From Race Day
/taper/                  → My Garmin Says I'm Unproductive and I Want to Throw It in a Lake
/recovery-after-40/      → I Used to Bounce Back in 2 Days. What the Hell Happened?
```

## Files

```
/
├── index.html                    ← Main hub page
├── nginx.conf                    ← Nginx config
├── _redirects                    ← Netlify redirects
├── vercel.json                   ← Vercel rewrites
├── README.md
├── marathon/
│   └── index.html                ← Self-contained (all assets inline)
├── heat/
│   ├── index.html
│   └── assets/
├── sick/
│   ├── index.html
│   └── assets/
├── taper/
│   ├── index.html
│   └── assets/
└── recovery-after-40/
    ├── index.html
    └── assets/
        ├── index-*.js
        └── index-*.css
```

## Deployment Options

### Option 1: Nginx (VPS / dedicated server)

1. Copy all files to `/var/www/html/`:
   ```bash
   cp -r * /var/www/html/
   ```

2. Copy nginx config:
   ```bash
   cp nginx.conf /etc/nginx/sites-available/recovered
   ln -s /etc/nginx/sites-available/recovered /etc/nginx/sites-enabled/
   nginx -t && systemctl reload nginx
   ```

### Option 2: Netlify / Vercel (static hosting)

`_redirects` (Netlify) and `vercel.json` (Vercel) are already included in the repo root.

### Option 3: Apache

Add `.htaccess` to project root:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^marathon/(.*)$ /marathon/index.html [L]
RewriteRule ^heat/(.*)$ /heat/index.html [L]
RewriteRule ^sick/(.*)$ /sick/index.html [L]
RewriteRule ^taper/(.*)$ /taper/index.html [L]
RewriteRule ^recovery-after-40/(.*)$ /recovery-after-40/index.html [L]
```

## Notes

- The `marathon/index.html` is fully self-contained (all JS/CSS inlined).
- All other guides are React SPAs with separate asset files in their `assets/` subdirectory.
- Asset paths in each `index.html` use relative paths (`./assets/...`) for subfolder compatibility.
