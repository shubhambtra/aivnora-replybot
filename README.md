# AIVNORA reply bot — GitHub Actions

Ghar ki machine band ho tab Instagram comment ke reply chalate rehne ke liye. Code bilkul wahi
hai jo ghar par chalta hai (`replyBot.js`), bas runner GitHub ka hai. Server ki zarurat nahi.

## Setup (ek baar, ~10 minute)

1. GitHub par naya **PRIVATE** repo banao, naam kuch bhi (jaise `aivnora-replybot`).
2. Is folder ki saari file upload karo — `.github/workflows/reply.yml` samet.
   (Web se upload karo to pehle "Add file → Upload files" me folder drag karna kaafi hai.)
   **`.env` kabhi upload mat karna.**
3. Repo → **Settings → Secrets and variables → Actions → New repository secret** — do secret:
   - `IG_AIVNORA_ACCESS_TOKEN`
   - `IG_AIVNORA_BUSINESS_ID`
   Dono ki value ghar ke `.env` se copy karo.
4. Repo → **Actions** tab → agar "I understand my workflows, go ahead and enable them" dikhe
   to usey enable karo.
5. **Ghar par pehle `pm2 stop ig-poster` chalao** (niche wajah).
6. Actions → `reply-bot` → **Run workflow** — pehla run haath se chalao aur log dekh lo.

## Wapas aane par

1. Repo → Actions → `reply-bot` → **Disable workflow** (ya `.github/workflows/reply.yml` hata do).
2. Ghar par `pm2 start ig-poster` (ya `pm2 restart ig-poster --update-env`).
3. Jo adhoore keyword chhoot gaye unka sweep (cron me `--loose` nahi hota):
   `node replyBot.js --emoji --loose --gap 8` — pehle bina `--live`, phir `--live` ke saath.
4. `node replyBot.js audit` se dekh lo kaun chhoot raha hai.

## Teen cheezein jo galat ho sakti hain

- **Dono jagah ek saath mat chalao.** (1 Dec 2026: ghar wala cron ab `poster-settings.json`
  ke `"replyBot": false` se BAND hai, to ye workflow akela chal sakta hai. On karna ho to wahi
  flag `true` karna hai — par tab ye workflow disable karo.) Ghar ka pm2 aur ye workflow dono live honge to ek hi
  bande ko do baar reply ja sakta hai (dono ka timing alag hai), aur 24 Nov 2026 ka Instagram
  spam block isi dohraav se aaya tha. Ek waqt par EK.
- **Naye reel ka rule pehle daalo.** `replyBot.js` ke `RULES` me us reel ka keyword aur uski
  `media` id honi chahiye. `game` rule ka `media: []` abhi KHAALI hai aur `strict: true` ki
  wajah se wo poora rule tab tak inert hai — us reel par koi reply nahi jayega.
  Rule yahan badlo to repo me file dobara update karni padegi (ghar wali copy se alag hai).
- **Token expire.** Instagram ka Page token expire ho to har run fail hoga. Actions tab me
  laal cross dikhega; naya token secret me update kar do.

## Jo is runner par NAHI hota

- Carousel aur Reels post nahi honge (wo render karte hain, yahan sirf reply bot hai).
- `--loose` aur `audit` nahi chalte (jaan-boojh ke — upar dekho).
- `editor-replies.json` record nahi banta. Zarurat bhi nahi: "dobara reply nahi" wala check
  Instagram se hota hai (`already` set, replyBot.js), state file se nahi.

## 1 Dec 2026 ka fix — do baar reply ki wajah

30 Nov se 1 Dec tak @aivnora ke HAR reply do baar gaye: 39 jode, 5-77 second ke faasle pe,
bilkul same text. Ghar ke pm2 log me ek hi send tha — doosra is runner se gaya tha, kyunki
dono saath chal rahe the. 39 duplicates delete kar diye gaye.

`replyBot.js` me do fix lage hain aur ye file pehle se un fix ke saath hai:

1. **`alreadyRepliedNow()`** — POST se THEEK PEHLE Instagram se poochta hai ki hamara reply us
   comment ke neeche pehle se hai ya nahi. Yahan ye sabse zaroori hai: is runner par
   `editor-replies.json` nahi banta, to ab tak ek hi bachav tha — run ke SHURU me banaya gaya
   `already` set. Pehla POST us ke 40s baad hota hai aur andar ka loop har 2 minute me naya
   pass chalata hai, to pichhle pass ka reply agle pass ko dikhta hi nahi tha aur dobara chala
   jata tha. Ek extra read call per reply, bas.
2. **Zinda pid ka lock kabhi stale nahi.** 15-minute wala steal hat gaya; ek run 500 reply tak
   chalta hai, to heartbeat ka ek miss do process ko saath chala deta tha.

File badalne ka tarika wahi hai: ghar ki `replyBot.js` yahan copy karo aur repo me upload karo.
