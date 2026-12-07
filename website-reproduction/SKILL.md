---
name: website-reproduction
description: Reproduce a public website or web app faithfully in a local, self-contained folder — recon, dependency graph, asset mirroring, engine recipes, path fixes, verification, packaging. Use when asked to "clone", "mirror", "replicate", "download this site", "make an offline copy", or rebuild a site's layout and behaviour. Includes a clean-room track for cases where copying assets is not authorized.
license: For authorized reference, learning and archival use. Respect the original owner's rights.
---

# Website Reproduction Playbook

## 0. Quick start (read this first)

**Goal:** produce a folder that runs the same site locally, with every asset present and every path working — or, where asset copying is not authorized, a rebuild that reproduces layout, motion and interaction with new assets.

**The whole method in six lines:**

1. Fingerprint the stack from the HTML (framework signatures).
2. Build the dependency graph (every file the site actually requests).
3. Mirror it with the original directory structure and case preserved.
4. Apply the engine recipe for that stack.
5. Fix paths (root-absolute to relative), then verify in a real browser.
6. Package as a zip and report exactly what was and was not included.

**Two rules that prevent most failures:**

- Never assume a download succeeded. Proof = HTTP 200 **and** the first bytes of the file are not an HTML error page.
- Never fill a missing asset with something you invented. Either retrieve the real file or report it missing.

---

## 1. Scope and authorization (do this before step 2)

There are two tracks. Pick one deliberately, and say which one you are running.

| Track | When to use it | What you may copy |
|---|---|---|
| **A — Mirror** | The user owns the site, has written permission, or the site is explicitly open-source / public-domain licensed | The site's own HTML, CSS, JS, fonts, images, models |
| **B — Clean-room rebuild** | No clear authorization, or the user only wants the look and behaviour | Layout, structure, motion timings, interaction patterns — rebuilt by you, with your own or licensed assets |

How to decide:

- If the user says "my site", "our site", "I built this", or provides credentials or written permission, that is Track A.
- If the user only says "clone this" with no authorization, run **Track B** by default and say so in one line. Track B is not a downgrade: a rebuild with matching layout, type scale, spacing, motion and interaction is usually what people actually need, and it is safe to publish.
- If a track is blocked partway, do not silently switch and do not fabricate. Report which files are missing and offer the other track.

**Never do this, on either track:**

- Do not defeat authentication, paywalls, bot protection, CAPTCHAs, `robots.txt` rules or rate limits. If a response is 401/403 or a challenge page, stop and report it.
- Do not remove attribution, licence headers or watermarks.
- Do not republish someone else's brand, trademark or content as your own product.
- Do not claim "100% complete" when assets were dropped. Name them.

---

## 2. Environment detection (tool-agnostic)

Do not assume tools exist. Probe once, then use what is available.

| Capability | Probe | If missing |
|---|---|---|
| Shell | run `echo ok` | Use the platform's file read/write APIs |
| `curl` | `curl --version` | Use Node `fetch` or Python `urllib` |
| `wget` | `wget --version` | Use the curl loop or Node loop |
| `python3` | `python3 -V` | Use Node for zipping and JSON parsing |
| Node | `node -v` | Use Python |
| Headless browser | the platform's browser tool, if any | Skip network-log recon, rely on grep + manifest files |
| File upload | the platform's storage API, if any | Deliver a local zip path plus instructions |

Every command in this document has at least two implementations below. Use whichever your environment supports.

---

## 3. Phase 1 — Recon (fingerprint the stack)

Fetch the root document and inspect it. Fetch as a normal browser would: send a desktop user-agent and an `Accept: text/html` header, follow redirects, allow compression.

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
curl -sSL --compressed -A "$UA" "https://site.com/" -o index.html -w "%{http_code} %{size_download}\n"
head -c 3000 index.html
```

```js
// Node fallback
const fs = require("fs");
const r = await fetch("https://site.com/", { headers: { "user-agent": "Mozilla/5.0 ... Chrome/131", accept: "text/html" } });
console.log("status", r.status);
fs.writeFileSync("index.html", await r.text());
```

### Fingerprint table

| Signature in the HTML/JS | Stack | Asset root |
|---|---|---|
| `/_next/static/`, `self.__next_f`, `__NEXT_DATA__` | Next.js | `_next/static/{chunks,immutable/chunks,media,css}` |
| `/_nuxt/`, `__NUXT__`, `entry.*.js` | Nuxt 3 | `_nuxt/*.js`, `*.css` |
| `/_app/immutable/`, `__sveltekit` | SvelteKit | `_app/immutable/{entry,start,nodes,chunks,assets}` |
| `_astro/`, `astro-island` | Astro | `_astro/*.js|css` |
| `assets/js/app.<13-digit-ts>.js` + `assets/data/uil.<ts>.json` | UIL engine (Active Theory style) | `assets/{js,data,geometry,images,fonts,shaders}` |
| `assets/index-<hash>.js` + `App3D-*.js` | Vite + three.js | `assets/*` |
| `webflow.js`, `data-wf-page` | Webflow | whole `assets/` tree |
| `_bem`, `static.parastorage.com` | Wix | `_partials/`, `static/` |
| `cdn.shopify.com`, `shopify-section` | Shopify | theme assets |
| `spline-viewer`, `*.splinecode` | Spline | `*.splinecode` |
| `*.riv`, `rive-canvas` | Rive | `*.riv` |
| `*.splat`, `*.ksplat` | Gaussian splatting | splat + worker |
| `data-reactroot` + `/static/js/main.*.js` | CRA | `static/{js,css,media}` |

Always also collect: `manifest.json`, `favicon*`, `theme-color`, `og:image`, `<link rel="preload">`, `<link rel="modulepreload">`. These are the real asset map.

---

## 4. Phase 2 — Dependency graph

### 4.1 Grep (fast, works on minified code)

```bash
grep -oE '"[^"]+\.(js|mjs|css|json|glb|gltf|bin|ktx2|basis|exr|hdr|woff2?|ttf|otf|png|jpe?g|webp|avif|gif|svg|mp4|webm|mp3|ogg|wav|riv|splat|ksplat|cube|vs|fs|glsl|wasm)"' \
  index.html assets/js/*.js assets/css/*.css 2>/dev/null | tr -d '"' | sort -u > list.txt
```

### 4.2 Breadth-first crawl

```
queue = [entry files]
seen  = {}
while queue:
    f = queue.pop()
    if f in seen: continue
    seen[f] = 1
    for p in grep_paths(f):
        if exists_locally(p): queue.push(p)
        else: report_missing(p)
```

`report_missing` is your download list. Keep it separate from files already present.

### 4.3 Source maps, if published

A `.js.map` `sources` array names the original modules and textures.

```bash
curl -sSL -A "$UA" https://site/assets/app.js.map -o app.js.map
python3 -c "import json;d=json.load(open('app.js.map'));print('\n'.join(d.get('sources',[])[:200]))"
```

### 4.4 Network log (most accurate, needs a headless browser)

Load the page, scroll it to trigger lazy loading, open a couple of sections, then record every request URL, status and content type. This catches runtime-loaded files that grep cannot see.

Look specifically for:

- `new Worker(...)`, `importScripts(`, `Thread.PATH` — workers
- `.wasm` — Draco / Basis / KTX2 transcoders
- `fetch("assets/...")`, `load("assets/...")` — runtime assets
- `msdf`, `font`, `atlas` — text rendering atlases
- `_lighting`, `arealights`, `*.cube`, `.hdr`, `.exr` — lighting and grading

---

## 5. Phase 3 — Download and mirror

Preserve the original directory structure and letter case exactly. Write a log line per file: status, byte count, path.

```bash
UA="Mozilla/5.0 ... Chrome/131.0.0.0 Safari/537.36"
mkdir -p site && cd site
while read -r p; do
  p="${p#/}"; mkdir -p "$(dirname "$p")"
  curl -sSL --compressed -A "$UA" "https://site.com/$p" -o "$p" \
       -w "%{http_code} %{size_download} $p\n"
done < ../list.txt | tee ../download.log
```

```js
// Node fallback
const fs = require("fs"), path = require("path");
const UA = "Mozilla/5.0 ... Chrome/131";
const list = fs.readFileSync("list.txt", "utf8").split("\n").filter(Boolean);
for (const p of list) {
  const rel = p.replace(/^\//, "");
  const r = await fetch("https://site.com/" + rel, { headers: { "user-agent": UA } });
  if (!r.ok) { console.log("FAIL", r.status, rel); continue; }
  const buf = Buffer.from(await r.arrayBuffer());
  fs.mkdirSync(path.dirname(rel), { recursive: true });
  fs.writeFileSync(rel, buf);
  console.log("OK", buf.length, rel);
}
```

```bash
# wget alternative
wget --mirror --page-requisites --adjust-extension --no-parent \
     -U "$UA" -P out https://site.com/
```

### Verify the download honestly

```bash
grep -c '^200' download.log            # successes
grep -v '^200' download.log            # everything else — inspect each
grep -rl "<!DOCTYPE" --include="*.js" --include="*.json" .   # HTML saved under an asset name
```

A file saved as `.js` that starts with `<!DOCTYPE` is an error page, not a script. Delete it, re-fetch it, or record it as missing.

### When a request is refused

1. Confirm you are using a normal browser user-agent, `Accept`, `Accept-Language` and `Referer` headers, and compression.
2. Retry once with a short delay. Transient 429s and 5xx are common.
3. If the response is 401, 403 or an interstitial challenge, **stop**. Do not attempt to bypass it. Record the path in the missing-assets report and tell the user what it needs (authorization, a login, or a direct export from the site's owner).

---

## 6. Phase 4 — Engine recipes

### 6.1 Next.js

- Needs `index.html` plus `_next/static/{chunks,immutable/chunks,media,css}`.
- Keep the inline `self.__next_f.push(...)` scripts; without them hydration fails.
- `?_rsc=` prefetch requests are not needed for client navigation.
- `_next/image?url=...&w=...` — decode `url` and fetch the original file locally.

### 6.2 Nuxt 3

- Needs `_nuxt/*.js`, `entry.*.css`, and the payload files; keep the inline `window.__NUXT__`.
- Missing payload means blank pages.

### 6.3 SvelteKit

- Needs `_app/immutable/{entry,start,nodes,chunks,assets}`.
- Missing `nodes/*.js` gives a blank route and "Failed to fetch dynamically imported module" in the console.

### 6.4 Astro

- `_astro/*.js|css`; pages are static, interactive islands are separate scripts.
- Preserve `<astro-island>` attributes exactly, or the island never hydrates.

### 6.5 UIL engine (three.js scene graph driven by JSON)

| File | Role |
|---|---|
| `assets/js/app.<ts>.js` | engine + scene code |
| `assets/data/uil.<ts>.json` | layout, transitions, camera config |
| `assets/geometry/<scene>/*.json` | geometry per scene |
| `assets/images/**` | textures, `_lighting/arealights.json`, `_scenelayout/*.cube` |
| `assets/fonts/*.json` | MSDF fonts |
| `assets/shaders/compiled.vs` | compiled vertex shader |
| `assets/js/hydra/hydra-thread.js` | worker |
| `assets/js/lib/{basis_transcoder,bvh.min,_draco/*}` | decoders |

Traps:

- `modules.<ts>.js` is a dev hot-reload loader. A 404 there is harmless.
- Worker path = `Thread.PATH` + `Thread.create("/hydra-thread.js")`.
- Never rename the timestamped `uil.<ts>.json`; the code looks for that exact name.
- Dropping video or audio can leave the engine waiting for a "load complete" event. Say so, or remove that block from the config and re-test.

### 6.6 Vite + three.js

- `assets/index-<hash>.js`, `App3D-<hash>.js|css`, models, KTX2 textures, EXR environments, decoders, `*worker*.js`.
- `import.meta.url`-relative workers must sit beside the bundle.

### 6.7 Webflow / Wix / Shopify

- Webflow: whole `assets/{css,js,images}` plus `webflow.js`; keep `data-wf-*` attributes.
- Wix: hosted CSS/JS from `static.parastorage.com`; download and remap locally.
- Shopify: theme `assets/*.css|js` plus product images from the CDN.

---

## 7. Phase 5 — Path and runtime fixes

### 7.1 Root-absolute to relative

```bash
sed -i 's|="/assets/|="./assets/|g; s|="/_next/|="./_next/|g; s|="/_nuxt/|="./_nuxt/|g' index.html
sed -i 's|url(\s*["'"'"']\?/|url(./|g' assets/css/*.css
sed -i 's|"/assets/|"./assets/|g' assets/js/*.js
```

### 7.2 Remove `<base href="/">`

It breaks any subfolder deployment.

### 7.3 Drop `crossorigin` from module scripts

Useful when the folder must open from `file://`.

### 7.4 Decoder paths

`dracoLoader.setDecoderPath("./assets/draco/")`, `basis.setTranscoderPath("./assets/basis/")` — keep the trailing slash.

### 7.5 Media autoplay

Add `muted`, `playsinline`, `autoplay`. If media was dropped, dispatch the engine's load-complete event or remove that block from the config, then re-test which option keeps the scene intact.

---

## 8. Phase 6 — Verify (evidence, not opinion)

```bash
cd site && python3 -m http.server 8000
# then open http://localhost:8000/
```

With a headless browser, capture console messages, page errors and every non-200 response.

Checklist:

- [ ] Every request returns 200 and is the real file (not an HTML fallback)
- [ ] Console clean: no CORS, MIME or wasm errors
- [ ] Loader reaches 100% and dismisses
- [ ] Animation, scroll, pointer and touch input all work
- [ ] Responsive at 360 / 768 / 1440 px
- [ ] `prefers-reduced-motion: reduce` does not break the page
- [ ] Hard reload works (no stale cache dependency)

---

## 9. Phase 7 — Package

```bash
python3 -c "
import zipfile, os
z = zipfile.ZipFile('clone.zip', 'w', zipfile.ZIP_DEFLATED, 9)
for r, _, fs in os.walk('site'):
    for f in fs:
        p = os.path.join(r, f); z.write(p, p)
z.close()"
du -sh clone.zip
```

- mp4, glb, ktx2 and bin barely compress. Measure before promising a size.
- If the target platform caps upload size, split: `split -b 25m clone.zip clone.zip.part-` and give the reassembly command `cat clone.zip.part-* > clone.zip`.
- Provide a short README in the zip: how to run it, which files were excluded, and the licence/attribution of the original.

---

## 10. Phase 8 — Handover

Report, in this order:

1. Track used (mirror or clean-room) and why.
2. File count, total size, zip name.
3. What runs and how (`python3 -m http.server 8000`, or double-click `index.html`).
4. **Exact list of missing or excluded files**, with the reason for each.
5. Known limitations (large assets load slowly, video re-encoded, etc.).

Never close a task with "done" if a file is missing or unverified.

---

## 11. Symptom to fix matrix

| Symptom | Likely cause | Try 1 | Try 2 | Try 3 |
|---|---|---|---|---|
| Blank black/white screen | root-absolute paths, `<base>` | §7.1 + §7.2 | find 404s in the network log | read the console error |
| Loader stuck at 100% | missing video/audio/texture | restore the file | remove the block from config | dispatch the event manually |
| Models or textures absent | Draco/Basis decoder missing | mirror decoder folder | trailing slash on path | fetch the `.wasm` too |
| Font falls back | woff2 missing or CORS | mirror woff2 + woff | local `@font-face` | drop `crossorigin` |
| 3D text invisible | MSDF json missing | mirror `fonts/*.json` | check atlas PNG | fix font-loader path |
| `modules.<ts>.js` 404 | dev-only loader | ignore | — | — |
| All 200 but nothing renders | JS runtime error | read console | `pageerror` log | map the minified line |
| Some images broken | bad `srcset`/`sizes` | fix `src` | decode CDN URL | `onerror` fallback |
| Video will not play | codec, CORS, range requests | fetch without compression | `playsinline muted` | re-encode locally |
| Works in browser, fails in zip | case-sensitive names | match case with `find` | `./` fixes | test from `file://` |
| 401/403/challenge | access control | **stop and report** | ask the user for authorization | offer the clean-room track |

---

## 12. Clean-room track (Track B) in practice

When asset copying is not authorized, reproduce the experience rather than the files:

1. **Measure the original:** capture viewport screenshots at 360/768/1440, note the type scale, spacing rhythm, colour values, grid, motion durations and easing curves, and the interaction states.
2. **Rebuild the structure:** same section order, same layout proportions, same hierarchy. Write your own markup and CSS.
3. **Replace the media:** your own photography, generated imagery, or licensed stock in the same framing and aspect ratios.
4. **Match motion:** same entrance order and durations, expressed in your own code.
5. **Verify** against the screenshots section by section, and state which differences remain.

The result is publishable, and it is what most "clone this" requests actually need.

---

## 13. Do-not list

- Do not substitute invented assets for files you could not retrieve.
- Do not "clean up" the original's meta tags, inline styles or hydration scripts.
- Do not edit minified engine code beyond asset paths.
- Do not hand-write framework hydration.
- Do not bypass access controls, challenges, `robots.txt` or rate limits.
- Do not rebrand someone else's site as your own product.
- Do not drop media and then call the result complete.
- Do not claim success without a verification log.

---

## 14. Final checklist

- [ ] Track declared (mirror or clean-room) and authorization stated
- [ ] Original `index.html` with its meta, styles and fallbacks intact
- [ ] All CSS, all JS bundles, lazy chunks and workers
- [ ] All fonts (woff2/woff and MSDF json)
- [ ] All 3D models, textures and decoders
- [ ] All images (logo, og, favicon set)
- [ ] Audio/video present, or explicitly listed as excluded
- [ ] Shaders (`.vs`, `.fs`, `compiled.vs`)
- [ ] Runs locally with a clean console
- [ ] Zip builds and its size is measured
- [ ] Missing-files report attached
- [ ] README with run steps and attribution inside the zip

**Rule of thumb:** most of the work is getting the dependency graph right and catching HTML-fallback 404s. The rest is paths and decoders. Do those three properly and the site runs.
