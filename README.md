# Deriv M1 Signal Scanner

Android-এ install করা যায় এমন, বিনা-খরচের static PWA source। এটি Deriv-এর public WebSocket থেকে market data পড়ে এবং M1 closed candle-এ আগের Quotex scanner-এর ছয়টি setup পরীক্ষা করে। এটি account login চায় না, trade place করে না, এবং Quotex app-এ click করে না।

## কীভাবে চালাবে

1. এই folder-এর ফাইলগুলো HTTPS-এ থাকা কোনো static host-এ প্রকাশ করতে হবে। উদাহরণ: নিজের GitHub Pages repository-তে ফাইলগুলো upload করা। কোনো backend/API key লাগে না।
2. Android Chrome-এ ওই HTTPS address খোলো। Browser menu থেকে **Add to Home screen** বা **Install app** বেছে নাও।
3. App খোলে pair বেছে **স্ক্যান শুরু** চাপো। প্রথমে historical candles আসবে; পরের M1 candle বন্ধ হলে strategy evaluate হবে।
4. বন্ধ M1 candle-এ setup মিললেই UP/CALL বা DOWN/PUT signal card আসবে; একই setup টানা থাকলে পুনরাবৃত্ত card দেবে না। পরের ১ মিনিটের candle শেষ হলে entry price ও exit price তুলনা করে WIN/LOSS/DRAW দেখাবে। Quotex-এ trade নিজে দেবে।
5. Pair অনুযায়ী মোট signal/win/loss হিসাব এবং সাম্প্রতিক signal card এই device-এর browser storage-এ থাকে; অন্য device-এ এগুলো sync হয় না।

## সীমা

- Market data Deriv-এর; Quotex-এর quote-এর সঙ্গে সামান্য বা বেশি পার্থক্য হতে পারে।
- Signal logic আগের Python `scan_6_patterns`-এর ছয়টি rule অনুসরণ করে। এটি ৮০% win নিশ্চিত করে না।
- WIN/LOSS গণনা Deriv-এর signal-এর পরের এক মিনিটের candle-এর open ও close থেকে হয়। এটি Quotex-এর execution price বা payout-এর নিশ্চয়তা দেয় না।
- Summary count এই device-এ সব scan জুড়ে জমা হয়; সর্বশেষ ২০০টি signal-এর card বিস্তারিত হিসেবে রাখা হয়।
- Android background-এ app বন্ধ/সাসপেন্ড করলে WebSocket বন্ধ হতে পারে। নির্ভরযোগ্য ব্যবহারের জন্য app খোলা রাখো; signal চালু থাকলে screen wake lock চাইবে।
- Pair names Deriv `active_symbols` response থেকে মেলানো হয়; কোনো pair unavailable হলে card-এ তা দেখাবে।
- Telegram, Quotex login, stake amount, trade execution, analytics, historical win-rate claim—কিছুই app-এ নেই।

## ফাইল

- `index.html`: UI, Deriv WebSocket, ছয়টি signal rule, outcome ও pair-wise count.
- `manifest.webmanifest`: installable app metadata.
- `sw.js`: app shell cache; market data সবসময় online থেকে আসে.
- `icon.svg`: app icon.
