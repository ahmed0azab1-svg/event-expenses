# دفتر تسديدات الإيفنتات

أبلكيشن موبايل بتسجّل بيه مصاريف كل إيفنت والفلوس اللي وصلت من العميل، وبتعلّم على اللي اتدخل الإكسل.
البيانات بتتحفظ في Firebase وبتتزامن بين الموبايل واللابتوب، وبتشتغل أوفلاين وتتزامن لما النت يرجع.

## الملفات
- `index.html` — الأبلكيشن كله.
- `firebase-config.js` — إعدادات Firebase بتاعتك.
- `firestore.rules` — قواعد الحماية: كل مستخدم يشوف بياناته بس.

## الإعداد (مرة واحدة)

### 1) Firebase
1. ادخل https://console.firebase.google.com واعمل مشروع جديد (Google Analytics مش لازم).
2. **Build → Firestore Database → Create database** ← اختار مكان قريب (مثلاً `europe-west`) ← Production mode.
3. في Firestore افتح تبويب **Rules**، امسح اللي فيه والزق محتوى `firestore.rules`، ودوس **Publish**.
4. **Build → Authentication → Get started → Email/Password** ← فعّله.
5. في Authentication افتح **Users → Add user** واكتب الإيميل والباسورد اللي هتدخل بيهم.
6. **Project settings (الترس) → Your apps → Web (`</>`)** ← سجّل أبلكيشن، وانسخ قيم `firebaseConfig` في `firebase-config.js`.
7. **Authentication → Settings → Authorized domains → Add domain** ← ضيف `USERNAME.github.io`.

### 2) GitHub Pages
1. ارفع الملفات دي على ريبو في GitHub.
2. **Settings → Pages → Build and deployment → Deploy from a branch** ← `main` و `/ (root)` ← Save.
3. بعد دقيقة هيبقى اللينك: `https://USERNAME.github.io/REPO/`.

### 3) على الآيفون
افتح اللينك في Safari ← زرار المشاركة ← **Add to Home Screen**.
