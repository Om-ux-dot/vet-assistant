# 🐾 Vet Assistant — مساعد البيطري

تطبيق ويب بسيط لطالب الطب البيطري: **حاسبة جرعات** + **فلاش كاردز للمذاكرة**،
يعمل بالكامل من ملف واحد (`index.html`) بدون أي خادم أو تثبيت، ويحفظ بياناتك على جهازك.

A lightweight web app for veterinary students: a **dosage calculator** and
**study flashcards** in a single `index.html` file — no server, no install,
data saved locally in the browser.

## المميزات — Features

- 💉 **حاسبة جرعات**: الوزن × الجرعة (mg/kg) ÷ التركيز (mg/ml) = الحجم بالمللي،
  مع وضع الأقراص أيضًا.
- 💊 **أدوية محفوظة**: احفظ أدويتك المتكررة بجرعتها وتركيزها واستخدمها بضغطة واحدة.
- 🃏 **فلاش كاردز**: مجموعات مذاكرة، قلب الكارت، وزر «لسه» يعيد الكارت في نفس الجلسة
  حتى تتقنه. تأتي مجموعة جاهزة عن **Glycogen Storage Disease**.
- 📱 واجهة عربية (RTL) مصممة للهاتف أولًا، وتعمل بدون إنترنت بعد فتحها.
- 💾 كل البيانات تُحفظ محليًا (`localStorage`) — لا حسابات ولا خوادم.

## التشغيل — How to run

افتح ملف `index.html` في أي متصفح. هذا كل شيء.

Just open `index.html` in any browser. That's it.

## التقنية — Tech

HTML + CSS + Vanilla JavaScript في ملف واحد، بدون مكتبات خارجية.

## خارطة الطريق — Roadmap

- [ ] تصدير/استيراد المجموعات كملف JSON
- [ ] تكرار متباعد (Spaced Repetition) بجدولة أيام
- [ ] حاسبة سوائل وريدية (Fluid therapy)
- [ ] وضع ليلي/نهاري

## تنبيه — Disclaimer

أداة تعليمية فقط. تحقق دائمًا من الجرعات والتركيزات من مصدر موثوق قبل أي استخدام عملي.

Educational tool only. Always verify doses and concentrations from a trusted
source before any clinical use.

## الرخصة — License

MIT
