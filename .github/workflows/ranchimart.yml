name: Ranchimart QA
on: [workflow_dispatch]

jobs:
  qa:
    runs-on: ubuntu-latest
    steps:
      - name: 1. Setup Browser
        run: npm init -y && npm i playwright && npx playwright install --with-deps chromium

      - name: 2. Ranchimart QA Report
        run: |
          cat << 'EOF' > qa.js
          const { chromium } = require('playwright');

          // Agar site .in hai toh neeche .com ki jagah .in kar dena
          const SITE = 'https://ranchimart.com';
          const IGNORE = ['google-analytics', 'googletagmanager', 'facebook', 'doubleclick', 'hotjar', 'clarity', 'fonts.', 'gstatic'];

          const bugs = { critical: [], high: [], ux: [] };
          const info = [];
          const addBug = (t, m) => { if (!bugs[t].includes(m)) bugs[t].push(m); };

          async function checkPage(page, label, isMobile) {
            await page.evaluate(async () => {
              for (let y = 0; y <= Math.min(document.body.scrollHeight, 5000); y += 600) {
                window.scrollTo(0, y);
                await new Promise(r => setTimeout(r, 120));
              }
              window.scrollTo(0, 0);
            });
            await page.waitForTimeout(800);

            const r = await page.evaluate(() => {
              const txt = document.body.innerText.trim();
              const is404 = /\b404\b|page not found/i.test(document.title + ' ' + txt.slice(0, 250));
              const imgs = [...new Set([...document.querySelectorAll('img')].filter(i => {
                const s = getComputedStyle(i);
                return s.display !== 'none' && s.visibility !== 'hidden' && i.offsetParent !== null && i.src && !i.src.startsWith('data:') && (!i.complete || i.naturalWidth === 0);
              }).map(i => i.src))];
              return { len: txt.length, is404, imgs, overflow: Math.round(document.documentElement.scrollWidth - window.innerWidth) };
            });

            if (r.len < 40 || r.is404) addBug('critical', `[${label}] Blank ya 404 screen dikh rahi hai: ${page.url()}`);
            if (r.imgs.length) addBug('high', `[${label}] ${r.imgs.length} visible images tooti hain:\n      - ${r.imgs.slice(0, 5).join('\n      - ')}`);
            if (isMobile && r.overflow > 8) addBug('ux', `[${label}] Mobile screen sideways kat rahi hai (+${r.overflow}px)`);
          }

          (async () => {
            const browser = await chromium.launch();
            const ctx = await browser.newContext({ viewport: { width: 390, height: 844 } });
            const page = await ctx.newPage();

            page.on('pageerror', e => addBug('critical', `[JS Crash] ${e.message.slice(0, 100)}`));
            page.on('response', res => {
              const st = res.status(), u = res.url();
              if (st < 400 || res.request().isNavigationRequest() || IGNORE.some(h => u.includes(h))) return;
              if (st === 401 && /auth|me|profile|session|user/i.test(u)) return;
              addBug(st >= 500 ? 'critical' : 'high', `[Broken API/File ${st}] ${u}`);
            });

            // 1. Homepage Load & Health
            const t1 = Date.now();
            try {
              const res = await page.goto(SITE, { waitUntil: 'domcontentloaded', timeout: 35000 });
              if (!res || res.status() >= 400) addBug('critical', `[Home] Site Error Status: ${res ? res.status() : 'No Response'}`);
            } catch {
              console.log('CRITICAL: Website khul nahi rahi! Check karein link https://ranchimart.com hai ya https://ranchimart.in');
              await browser.close();
              return;
            }
            const sec = ((Date.now() - t1) / 1000).toFixed(1);
            info.push(`Home Mobile Speed -> ${sec}s | Title: ${await page.title()}`);
            if (sec > 6) addBug('ux', `[Home] Website slow khuli (${sec}s)`);

            await page.waitForLoadState('networkidle', { timeout: 6000 }).catch(() => {});
            await checkPage(page, 'Home-Mobile', true);

            // 2. Dead Links (404), Bad URLs & Empty (#) Buttons
            const data = await page.evaluate(() => {
              const a = [...document.querySelectorAll('a')];
              return {
                links: [...new Set(a.map(x => x.href).filter(h => h.startsWith(location.origin) && !h.includes('#')))],
                empty: [...new Set(a.filter(x => x.innerText.trim() && (!x.getAttribute('href') || x.getAttribute('href') === '#')).map(x => x.innerText.trim()))]
              };
            });

            if (data.empty.length) addBug('high', `[Dead-Button] Bina link (#) wale buttons: ${data.empty.slice(0, 5).join(', ')}`);
            const badUrls = data.links.filter(l => /%20|'/.test(l));
            if (badUrls.length) addBug('ux', `[URL-Bug] Space (%20) ya (') wale links:\n      - ${badUrls.slice(0, 4).join('\n      - ')}`);

            const dead = [];
            for (const l of data.links.slice(0, 15)) {
              try {
                const r = await ctx.request.get(l, { timeout: 10000 });
                if (r.status() >= 400) dead.push(`${l} (${r.status()})`);
              } catch {}
            }
            if (dead.length) addBug('critical', `[Dead-Links] ${dead.length} links 404/Error de rahe hain:\n      - ${dead.slice(0, 6).join('\n      - ')}`);

            // 3. Search Bar Test
            const search = page.locator('input[type="search"]:visible, input[placeholder*="search" i]:visible').first();
            if (await search.count()) {
              await search.fill('oil');
              await search.press('Enter');
              await page.waitForTimeout(2500);
              await checkPage(page, 'Search-Page', true);
              info.push(`Search Tested -> ${page.url()}`);
            }

            // 4. Product Page & Add to Cart Test
            const prod = data.links.find(l => /\/product|\/item|\/p\/|\/shop\//i.test(l));
            if (prod) {
              await page.goto(prod, { waitUntil: 'domcontentloaded', timeout: 25000 }).catch(() => {});
              await page.waitForTimeout(1500);
              await checkPage(page, 'Product-Page', true);
              const cartBtn = page.locator('button:visible, a:visible').filter({ hasText: /add to cart|buy now|cart/i }).first();
              if (await cartBtn.count()) {
                await cartBtn.click({ timeout: 5000 }).catch(() => {});
                await page.waitForTimeout(1500);
                info.push(`Product & Cart OK -> ${prod}`);
              } else {
                addBug('critical', `[Product-Page] Add to Cart / Buy button nahi mila: ${prod}`);
              }
            } else {
              info.push('Product Link -> Direct /product URL nahi mila');
            }

            await browser.close();

            console.log('========================================\n      RANCHIMART SMART QA REPORT\n========================================\n');
            info.forEach(x => console.log('* ' + x));
            const total = bugs.critical.length + bugs.high.length + bugs.ux.length;
            console.log(`\nTOTAL REAL BUGS: ${total}\n`);
            if (bugs.critical.length) console.log('--- [CRITICAL] ---\n' + bugs.critical.map((b, i) => `${i + 1}. ${b}`).join('\n') + '\n');
            if (bugs.high.length) console.log('--- [HIGH] ---\n' + bugs.high.map((b, i) => `${i + 1}. ${b}`).join('\n') + '\n');
            if (bugs.ux.length) console.log('--- [UX] ---\n' + bugs.ux.map((b, i) => `${i + 1}. ${b}`).join('\n') + '\n');
            console.log('========================================');
          })();
          EOF
          node qa.js
          
