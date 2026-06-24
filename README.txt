MGC CONSOLE — free PWA app (no Glide, no Adalo, $0)
====================================================

ISME KYA HAI:
  index.html      -> poori app (login, dashboard, tasks, leads, check-in, settings)
  manifest.json   -> app ka naam/icon/colour (install ke liye)
  sw.js           -> service worker (offline chalane ke liye)
  icon-192/512, apple-icon -> app icons

------------------------------------------------------------
TURANT TRY KARNA (bina hosting):
  index.html ko phone/computer me browser se kholo — app chal jayegi.
  (Note: "Add to Home Screen" install + offline ke liye neeche wala hosting step karo.)

------------------------------------------------------------
PROPER APP BANANA (free, GitHub Pages — jo tere paas already hai):
  1. GitHub pe ek naya repo banao (ya maagurucommercial wale me ek folder).
  2. Ye 6 files upload kar do (index.html, manifest.json, sw.js, 3 icons).
  3. Repo Settings -> Pages -> Branch = main -> Save.
  4. 1 min me ek HTTPS link milega (jaise https://tumhara-naam.github.io/mgc/).
  5. Wo link phone (Chrome/Safari) me kholo -> menu -> "Add to Home Screen".
  6. Home screen pe MGC icon aa jayega -> tap -> full-screen app, offline bhi chalega.

DEMO LOGIN:  admin@mgc.com  /  1234
  (ya "Sign up" se naya account — employee khud bana sakta hai.)

------------------------------------------------------------
HONEST NOTE:
  - Data is device par save hota hai (browser ke andar). Yani jo phone pe
    bharoge wahi us phone pe dikhega — abhi team-wide cloud sync nahi.
  - Notifications nahi (PWA limitation) — par baaki app jaisa feel poora hai.
  - Pure team ka data ek jagah chahiye (supervisor sabka dekhe) -> free
    Firebase/Supabase tier jod sakte ho. Bolna, main wo setup bana dunga.
