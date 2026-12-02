# ASF Joining App

اردو میں ASF کی تیاری کے لیے ویب ایپ۔

## شائع کرنے کا طریقہ
1. GitHub repository کھولیں: https://github.com/multanistar4457/asf-preparation-pro-2026
2. Settings → Pages کھولیں۔ اگر GitHub Actions کی اجازت/Configuration دکھے تو اسے منتخب کریں۔
3. Actions ٹیب میں "Deploy ASF Joining App to GitHub Pages" workflow مکمل ہونے کا انتظار کریں۔
4. Settings → Pages میں بننے والا ویب سائٹ URL کھولیں۔

## Firebase لازمی سیٹنگ
1. Firebase Console میں Authentication → Sign-in method → Email/Password فعال کریں۔
2. Realtime Database → Rules میں repository کی database.rules.json فائل کے قواعد paste کرکے Publish کریں۔
3. Admin account پہلے سے موجود Firebase Auth اکاؤنٹ ہونا چاہیے اور اس کا UID app کے ADMIN_UID سے ملنا چاہیے۔

## اہم حفاظتی نوٹ
یہ static web app ہے۔ Browser میں چلنے والی mock-test scoring کو high-stakes/official exam scoring نہ سمجھیں، کیونکہ مکمل server-side scoring کے لیے Firebase Cloud Functions یا الگ backend deploy کرنا ضروری ہے۔ Firebase rules کو Publish کیے بغیر signup/approval/question features کام نہیں کریں گے۔ کبھی بھی Firebase Admin private key یا account password GitHub یا chat میں نہ ڈالیں۔
