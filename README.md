# المعين في الحراسة · Al-Mouîne fi al-Hiraça

[Français](#français) · [العربية](#العربية) · [English](#english)

---

## Français

Application web hors ligne, en arabe, pour l'administration des établissements scolaires marocains (poste de surveillant général).

### Fonctionnalités

- Import des listes d'élèves (Excel Massar), classes et niveaux
- Absences et retards par séance, feuilles d'absence, statistiques
- Registre disciplinaire, convocations des parents, modèles de documents prêts à imprimer
- Registre du courrier (arrivée / départ), mouvements des élèves
- Calendrier annuel avec vacances scolaires et fêtes
- Liens utiles classés par importance
- Recherche globale (Ctrl+K), contrôle de la qualité des données
- En-tête officiel avec logos, verrouillage par mot de passe

### Installation sur téléphone (PWA)

1. Ouvrir le lien du site dans Chrome (Android) ou Safari (iPhone).
2. Menu ⋮ → **Installer l'application** (iPhone : Partager → **Sur l'écran d'accueil**).
3. Après la première ouverture, l'application fonctionne sans Internet.

### Données et confidentialité

- Les données des élèves restent **uniquement dans l'appareil** (IndexedDB du navigateur). Rien n'est envoyé au serveur d'hébergement.
- Les données du téléphone sont indépendantes de celles de l'ordinateur : utiliser **Paramètres → sauvegarde** puis restaurer pour les transférer.
- Faire une sauvegarde régulièrement : l'application affiche un rappel après 7 jours.
- Le mot de passe verrouille l'interface mais ne chiffre pas les données.

### Mise à jour

Remplacer `index.html` par la nouvelle version dans le dépôt ; l'application se met à jour à l'ouverture avec Internet.

### Fichiers

`index.html` · `sw.js` (mode hors ligne) · `manifest.webmanifest` · `icons/`

---

## العربية

تطبيق ويب يعمل دون اتصال بالإنترنت، باللغة العربية، لتدبير الإدارة بالمؤسسات التعليمية المغربية (مهام الحارس العام).

### المزايا

- استيراد لوائح التلاميذ (ملفات Excel المصدّرة من مسار) والأقسام والمستويات
- الغياب والتأخر حسب الحصص، أوراق الغياب، الإحصائيات
- السجل التأديبي، استدعاء أولياء الأمور، نماذج وثائق جاهزة للطباعة
- سجل المراسلات (الوارد والصادر)، حركية التلاميذ
- اليومية السنوية مع العطل المدرسية والأعياد
- روابط مهمة مرتبة حسب أهميتها
- بحث شامل (Ctrl+K)، فحص جودة البيانات
- ترويسة رسمية بالشعارات، قفل بكلمة مرور

### التثبيت على الهاتف (PWA)

1. افتح رابط الموقع في Chrome (أندرويد) أو Safari (آيفون).
2. القائمة ⋮ ← **تثبيت التطبيق** (آيفون: مشاركة ← **إضافة إلى الشاشة الرئيسية**).
3. بعد أول فتح يعمل التطبيق دون إنترنت.

### البيانات والخصوصية

- بيانات التلاميذ تبقى **في الجهاز فقط** (IndexedDB الخاصة بالمتصفح)، ولا يُرسل شيء إلى خادم الاستضافة.
- بيانات الهاتف مستقلة عن بيانات الحاسوب: للنقل بينهما نزّل نسخة احتياطية من **الإعدادات** ثم استرجعها.
- احفظ نسخة احتياطية بانتظام؛ يذكّرك التطبيق بعد 7 أيام.
- كلمة المرور تقفل الواجهة لكنها لا تشفّر البيانات.

### التحديث

استبدل `index.html` بالنسخة الجديدة في المستودع؛ يتحدث التطبيق عند فتحه مع توفر الإنترنت.

### الملفات

`index.html` · `sw.js` (العمل دون اتصال) · `manifest.webmanifest` · `icons/`

---

## English

An offline, Arabic-language web app for administering Moroccan school establishments (general supervisor role).

### Features

- Import student lists (Massar Excel exports), classes and levels
- Absences and lateness per session, attendance sheets, statistics
- Disciplinary register, parent summons, ready-to-print document templates
- Mail register (incoming / outgoing), student movement tracking
- Yearly calendar with school holidays and public holidays
- Useful links ranked by importance
- Global search (Ctrl+K), data quality check
- Official letterhead with logos, password lock

### Install on a phone (PWA)

1. Open the site link in Chrome (Android) or Safari (iPhone).
2. Menu ⋮ → **Install app** (iPhone: Share → **Add to Home Screen**).
3. After the first load, the app works without internet.

### Data and privacy

- Student data stays **on the device only** (the browser's IndexedDB). Nothing is sent to the hosting server.
- Phone data is separate from computer data: use **Settings → backup**, then restore, to move it.
- Back up regularly; the app shows a reminder after 7 days.
- The password locks the interface but does not encrypt the data.

### Updating

Replace `index.html` with the new version in the repository; the app updates the next time it is opened online.

### Files

`index.html` · `sw.js` (offline mode) · `manifest.webmanifest` · `icons/`
