# QA jurnali — kompyuter-tashkil-etish

**Sana:** 2026-11-28. **Kim:** Claude (QA sessiyasi), subagentlar yordamida.

## Usul
- Har bir dars (o‘zbekcha) headless Chrome’da ochildi: konsol xatolari, barcha vidjet/test yechim bilan sinaldi (`sinov_brauzer.py`) — **0 xato**.
- 375px va 1366px kenglikda gorizontal toshish, singan rasm, profil sayt havolasi tekshirildi.
- Statik tekshiruv: reja.py bandlari ↔ h2 (hammasi mos), emoji, tashqi havolalar (`target=_blank`), rasmlar, Mustaqil ish.
- Mazmun: subagentlar har darsni faktik/test/imlo/syllabus bo‘yicha o‘qib chiqdi; har bir topilma manbada tekshirilib, keyin tuzatildi.
- Python yechimlari `tekshir.py` bilan qayta sinaldi.

## Umumiy tuzatishlar
- `tema.css`: tor ekran uchun «QA-mobil» bloki (select/pre/svg/code, vidjet jadvallari, tab qatorlari, grid min-width).
- Dvigatel CSS (pager, checklist, topbar, code) — dvigatel egasi tuzatdi.

## Manbadagi tuzatishlar (darslar/*.html)
- **m01**: «Protsessor faqat RAMdagi (aniqrog‘i — keshdagi) ma’lumot bilan bevosita ishlaydi.» → «Protsessor bevosita registrlardagi ma’lumot bilan ishlaydi; ma’lumot registrlarga keshdan (u yerga esa RAMdan) yuklanadi»
- **m01**: «Ilova o‘rnatilganda uning kodi» → «Ilova ishga tushirilganda uning kodi»
- **m03**: «Har bir buyruq 32 bit. Opcode» → «ARM64 da har bir buyruq aniq 32 bit; RISC-V da asosiy buyruqlar 32 bit (siqilgan «C» kengaytmasida 16 bitlilari ham bor)»
- **m05**: «Python 3.13 dan GIL siz eksperimental yig‘ma ham paydo bo‘ldi.» → «Python 3.13 da GIL siz (free-threaded) yig‘ma eksperimental tarzda paydo bo‘ldi, 3.14 da esa rasman qo‘llab-quvvatlanadi»
- **m09**: «7.0 (2025)» → «7.0 (2025; 2026-yil holatiga ko‘ra 8.0 ishlab chiqilmoqda)»
- **m11**: «11.2-jadval. Standart IRQ taqsimoti (ustuvorlik: kichik raqam — yuqori)» → «11.2-jadval. Standart IRQ taqsimoti (kaskadli ikki 8259 da ustuvorlik tartibi: IRQ0, IRQ1, IRQ8–15, so‘ng IRQ3–7)»
- **m12**: «NVIDIA’ning Ada Lovelace (RTX 40 seriyasi) arxitekturasida» → «NVIDIA’ning Ada Lovelace (RTX 40 seriyasi; o‘quv misoli — 2026-yil holatiga ko‘ra yangi avlod Blackwell, RTX 50) arxitek»
- **m12**: «Noutbuklardagi Intel Iris Xe, AMD Radeon 780M, Apple M-seriyasi GPU’lari» → «Noutbuklardagi Intel Iris Xe / Arc, AMD Radeon 780M / 890M, Apple M-seriyasi GPU’lari»
- **m12**: «Muhandisning vazifasi — ishni to‘g‘ri bo‘lish.» → «Muhandisning vazifasi — ishni ikkalasi o‘rtasida to‘g‘ri taqsimlash.»
- **m12**: ««xotira ga nisbatan hisob»» → ««xotira o‘tkazuvchanligiga nisbatan hisoblash quvvati»»
- **m13**: «x264 kodlovchisining tezligi katta qismi» → «x264 kodlovchisi tezligining katta qismi»
- **m13**: «13.4-jadval. Ishlab chiqaruvchilarning apparat video bloklari» → «13.4-jadval. Ishlab chiqaruvchilarning apparat video bloklari (2026-yil holatiga ko‘ra; yangi avlodlar imkoniyatlarni ke»
- **m15**: «(2024-yil avlodlari):» → «(2024-yil avlodlari; 2025–2026-yillardagi yangi avlodlarda ko‘rsatkichlar yana oshgan, joriy qiymatni ishlab chiqaruvchi»
- **m15**: «Microsoft «Copilot+ PC» belgisini faqat» → «2026-yil holatiga ko‘ra Microsoft «Copilot+ PC» belgisini faqat»
- **m15**: «Windows ML / DirectML — Windows dagi» → «Windows ML (DirectML ustiga qurilgan, 2026-yil holatiga ko‘ra Microsoft tavsiya etadigan interfeys) — Windows dagi»
- **a04**: «SHA3-256 xeshlash» → «SHA3-512 xeshlash»
- **a04**: «"result":"Queen da i5 oldinda, Julia da esa 7700X","why":"i5-13600K ning 8 ta yadrosi teja» → «"result":"Simulyatorning taxminiy ma’lumotida: Queen da i5 oldinda, Julia da esa 7700X","why":"Natija test turiga bog‘li»
- **a14**: «14.2-jadval. Videoxotira turlari (taxminiy)» → «14.2-jadval. Videoxotira turlari (taxminiy, 2026-yil holatiga ko‘ra)»
- **a14**: «RTX 3080/3090, RTX 4080/4090» → «RTX 3080/3090, RTX 4080/4090     GDDR728–32+ Gbit/sPAM3 signal (GPU-Z ko‘paytuvchisi versiyaga bog‘liq)RTX 50 seriyasi (»
- **a17**: «GPU da har piksel (fragment) yoki uchun bajariladigan» → «GPU da har bir uch (vertex) yoki har bir piksel (fragment) uchun bajariladigan»

## Ataylab o‘zgartirilmaganlar
- Tayanch iboralardagi ruscha/inglizcha muqobillar (masalan «Rus tilida: …») — MUALLIF_QOLLANMA qoidasi bo‘yicha (atama muqobili qavsda) ataylab.
- O‘zbekcha birliklar (Gs, MGs, GGs) — o‘zbek ilmiy yozuvida to‘g‘ri.
- Kod ichidagi izoh/print matnlaridagi ASCII apostroflar — testlar buzilmasligi uchun tegilmadi.
- `data-sub="Lugʻat"` (U+02BB) — dvigatel/shablon darajasida, dvigatel egasiga yuborildi.
