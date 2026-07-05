# NEBULA Blockchain

یو بشپړ بلاکچین (Core, Wallet, Miner, P2P Network, Smart Contracts, REST API — 32 endpoints) چې ټول په یوه Python فایل کې دي.

## ✅ چیک شوی حالت
- سینتکس: سم ✅
- ازموینې: 54/54 بریالۍ ✅ (`test` کمانډ)
- Demo: بلاک ماین کول، والیټ جوړول، سپلای حساب — ټول سم کار کوي ✅
- API سرور: `/api/health`, `/api/status` او نور 30 endpoints ازمویل شوي ✅

## 🚀 د موبایل له لارې Deploy کول (Railway) — بغیر له Termux

### 1. فایلونه GitHub ته واچوئ
که ستاسو دا فایلونه لا تر اوسه ریپو کې نه دي، د GitHub موبایل ویب‌سایټ یا اپ له لارې یو نوی ریپو جوړ کړئ او دا 3 فایلونه پکې واچوئ:
- `nebula_blockchain_v11_fixed.py`
- `requirements.txt`
- `Procfile`

### 2. Railway سره وصل کړئ
1. https://railway.app ته لاړ شئ (موبایل براوزر کې)
2. "Login with GitHub" وکاروئ
3. "New Project" → "Deploy from GitHub repo" → خپل ریپو غوره کړئ
4. Railway به پخپله `Procfile` ولولي او سرور پیل کړي

### 3. Environment Variable (وړاندیز شوی)
Railway کې د project → Variables برخه کې دا اضافه کړئ:
```
NEBULA_API_KEY=<خپل ځانګړی سیکریټ کیلي دلته کیږدئ>
```
که یې ونه ږدئ، سرور به پخپله یو کیلي جوړه کړي خو هر ځل چې سرور بیا پیل شي بدلیږي.

### 4. خپل ژوندی لینک ترلاسه کړئ
Railway به تاسو ته یو عامه URL درکړي (لکه `https://your-app.up.railway.app`). دا لینک په هرې مبایل براوزر کې خلاصیدی شي.

### 5. ازموینه (له موبایل څخه)
دا endpoints په براوزر کې خلاص کړئ:
- `https://your-app.up.railway.app/api/health`
- `https://your-app.up.railway.app/api/status`
- `https://your-app.up.railway.app/` (لومړنی HTML dashboard)

## 📋 نور کمانډونه (که تاسو بیا هم ترمینل ولرئ)
```
python3 nebula_blockchain_v11_fixed.py test      # 42+12 ازموینې
python3 nebula_blockchain_v11_fixed.py demo      # چټک ډیمو
python3 nebula_blockchain_v11_fixed.py wallet-new
python3 nebula_blockchain_v11_fixed.py api       # لوکل API
```

## ⚠️ یادونه
- `coincurve` اختیاري دی (ECDSA ګړندی کوي)؛ که Railway یې نصب نشي کولی، سیسټم پخپله pure-Python ته لویږي — کوم ستونزه نه رامنځته کوي.
- دا یو demo/education-grade بلاکچین دی — مخکې له کوم ریښتینی پیسو کارولو، امنیتي بشپړ بیاکتنه اړینه ده.
