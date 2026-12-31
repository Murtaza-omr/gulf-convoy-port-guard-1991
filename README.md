# قافلة الخليج: حراسة الميناء 1991 | Gulf Convoy: Port Guard 1991

⚓ لعبة بحرية ثلاثية الأبعاد من **MURTAZA GAME STUDIO** — احرس سفينة إمداد مدنية بزورق دورية سريع حتى تصل الميناء، ودمّر الزوارق المعادية والألغام البحرية في طريقك.

A 3D naval escort game from **MURTAZA GAME STUDIO** — guard a civilian supply ship with your fast patrol boat until she reaches port, destroying hostile fast boats and sea mines along the way.

> 📜 ملاحظة تاريخية: في عام 1991 كانت قوافل الإمداد البحرية في الخليج تبحر بحراسة زوارق دورية لحماية الشحن المدني والموانئ. لعبة تعليمية مستوحاة من تلك الحقبة — بلا تمجيد لأشخاص أو دعاية.
> Historical note: in 1991, Gulf supply convoys sailed under patrol-boat escort to protect civilian shipping and ports. An educational game inspired by that era — no glorification of persons, no propaganda.

## طريقة اللعب | How to play

- 🕹️ **القيادة:** الجويستك الافتراضي على الهاتف، أو `WASD` / الأسهم — وزر ⚡ أو `Shift` للدفع السريع.
- 💥 **المدفع:** زر الإطلاق (112px) أو `Space` أو نقرة الماوس — التصويب تلقائي لأقرب تهديد، أو حرّك الماوس للتصويب اليدوي.
- 📷 `C` لتبديل الكاميرا (مطاردة / علوية / سينمائية)، `P` إيقاف، `M` كتم الصوت.
- 💣 الألغام الوامضة تنفجر عند الاقتراب — دمّرها من بعيد (+نقاط وكومبو 🔥).
- 🧰 صناديق الإصلاح تشفي زورقك والسفينة، و🔥 صناديق الذخيرة تمنح إطلاقاً سريعاً.
- 🏆 **الفوز:** وصول سفينة الإمداد إلى الميناء (مسار 0–100% خلال ~150 ثانية).
- 💥 **الخسارة:** غرق سفينة الإمداد، أو غرق زورقك، أو انتهاء الوقت (3:05).
- Steer with the virtual joystick or `WASD`/arrows, boost with ⚡/`Shift`, fire with the FIRE button, `Space`, or mouse click (auto-aim, or mouse-aim). `C` camera, `P` pause, `M` mute. Win by escorting the ship to port; lose if she sinks, you sink, or time runs out.

## الميزات | Features

- مشهد Three.js/WebGL كامل: ماء متحرك بشيدر، سفينة حاويات، زورق دورية بمدفع دوّار، زوارق عدو بذكاء اصطناعي (مطاردة/إطلاق/صدم)، ألغام وامضة، ميناء برافعات ومنارة، ساحل ونخيل وجبال وغروب.
- Full Three.js/WebGL scene: animated shader water, container ship, patrol boat with rotating cannon, AI enemy boats (chase/shoot/ram), blinking mines, port with cranes and lighthouse, coast, palms, mountains, sunset.
- HUD زجاجي متحرك: نقاط، كومبو ×5، صحة الزورق والسفينة، تقدم المسار، رادار حي.
- صوت WebAudio طبقي (محرك/موج/مدفع/انفجارات/التقاط) مع زر كتم، اهتزاز لمس على الهاتف.
- ثنائي اللغة عربي RTL / English بزر تبديل فوري، أفضل نتيجة محفوظة محلياً.
- ملف واحد `index.html` — افتحه بالمتصفح والعب فوراً (يحتاج إنترنت لتحميل Three.js من CDN).

## الروابط | Links

- 🎮 العب الآن | Play: https://murtaza-omr.github.io/gulf-convoy-port-guard-1991/
- 💾 itch.io: قريباً — مجاني / ادفع ما تريد (Coming soon — Free / pay what you want)
- 🏠 منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/
- ⚓ MURTAZA GAME STUDIO: https://murtaza-omr.github.io/murtaza-game-studio/

## الاختبار | Testing

- منطق Node (`test-logic.js`): بوت حراسة يفوز 7/7 بذور، خامل يخسر، مدفع/كومبو/ألغام/صدمات/إصلاح/إيقاف/حدود — 62/62 PASS.
- متصفح حقيقي headless بمقاس هاتف 390×844 (`test-browser.js`): بدء/قيادة/دفع/إطلاق لمس وكيبورد/إيقاف/كاميرا/لغة/كتم/رادار/فوز وخسارة وإعادة — 27/27 PASS، كونسول نظيف.
- لعب آيفون حقيقي غير مختبر بعد. Real iPhone play not yet tested.

---

**DEVELOPED BY MURTAZA • MURTAZA GAME STUDIO**
المطور مرتضى / Developer Mortada
Instagram @hd34 • +17633422732 • +447576061496
