# 🚀 Deployment Guide - Tasel Delivery

## قبل الإطلاق (Pre-deployment)

### ✅ Checklist

- [ ] جميع الاختبارات تعمل: `flutter test`
- [ ] لا توجد Warnings: `flutter analyze`
- [ ] تحديث رقم النسخة في `pubspec.yaml`
- [ ] تحديث CHANGELOG.md
- [ ] اختبار على أجهزة فعلية
- [ ] تقييم الأداء والذاكرة
- [ ] اختبار جميع الميزات

### Version Management

```yaml
version: 1.0.0+1
# Format: major.minor.patch+buildNumber
# 1.0.0 = First release
# 1.0.1 = Patch/Bug fix
# 1.1.0 = Minor feature
# 2.0.0 = Major update
```

## 📱 Android Deployment

### 1. إعداد البناء

```bash
# إنشاء Key Store
keytool -genkey -v -keystore ~/key.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias tosel
```

### 2. إعداد Signing

```bash
# android/key.properties
storeFile=/path/to/key.jks
storePassword=your_password
keyPassword=your_password
keyAlias=tosel
```

### 3. بناء APK

```bash
flutter build apk --release
# الملف: build/app/outputs/apk/release/app-release.apk

# أو بناء AAB (موصى به)
flutter build appbundle --release
# الملف: build/app/outputs/bundle/release/app-release.aab
```

### 4. تحميل على Google Play

1. اذهب إلى Google Play Console
2. اختر التطبيق
3. اضغط "Internal Testing"
4. ارفع الـ AAB
5. أضف معلومات الإصدار
6. اختبر في Beta
7. انشر في Production

## 🍎 iOS Deployment

### 1. إعداد البناء

```bash
cd ios
pod install --repo-update
```

### 2. إعداد Signing

```bash
# فتح في Xcode
open ios/Runner.xcworkspace

# إعدادات:
# - Team ID
# - Bundle Identifier
# - Certificates & Identifiers
```

### 3. بناء IPA

```bash
flutter build ios --release
# أو
flutter build ipa --release
```

### 4. تحميل على App Store

```bash
# استخدام Transporter
# أو من خلال Xcode Organizer

# Command line
xcrun altool --upload-app -f build/ios/ipa/*.ipa \
  -t ios \
  -u your_email@example.com \
  -p your_app_password
```

## 🌐 Web Deployment

```bash
# بناء Web Release
flutter build web --release

# الملفات: build/web/

# الرفع على Firebase Hosting
firebase deploy --only hosting
```

## 🐳 Docker Deployment (إن وجد)

```dockerfile
FROM google/dart:latest

WORKDIR /app
COPY . .

RUN dart pub get
RUN dart pub build

EXPOSE 8080
CMD ["dart", "bin/server.dart"]
```

## 📊 Analytics & Monitoring

### Firebase Setup

```dart
// في main.dart
await FirebaseAnalytics.instance.logAppOpen();

// تتبع الأحداث
FirebaseAnalytics.instance.logEvent(
  name: 'order_created',
  parameters: {
    'order_id': orderId,
    'amount': price,
  },
);
```

### Crash Reporting

```dart
import 'package:firebase_crashlytics/firebase_crashlytics.dart';

void main() async {
  await Firebase.initializeApp();
  
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterError;
}
```

## 🔐 Security Checklist

- [ ] جميع APIs محمية بـ Authentication
- [ ] البيانات الحساسة مشفرة
- [ ] لا توجد Keys في الكود
- [ ] استخدم Environment Variables
- [ ] تفعيل SSL/TLS
- [ ] تحديث جميع المكتبات

### .env Example

```
FIREBASE_API_KEY=xxx
GOOGLE_MAPS_API_KEY=xxx
API_BASE_URL=https://api.tosel.app
ENVIRONMENT=production
```

## 📝 Release Notes

```markdown
## Version 1.0.0 - Initial Release

### ✨ Features
- Customer registration and authentication
- Order creation and tracking
- Real-time chat with drivers
- Driver management
- Admin dashboard

### 🐛 Bug Fixes
- Fixed location loading issue
- Improved performance

### 📈 Performance
- 30% faster app startup
- Reduced memory usage
```

## 🚨 Post-Deployment

### Monitoring

```bash
# مراقبة الأخطاء
firebase functions:log

# عرض Analytics
# Google Play Console Dashboard
# App Store Analytics
```

### Hotfixes

إذا لزم الأمر:

```bash
# إصلاح سريع
git hotfix start v1.0.1
# ... اعمل على الإصلاح
git hotfix finish v1.0.1
flutter build appbundle --release
```

## 📋 Checklist النشر النهائي

```bash
# 1. اختبار نهائي
flutter test
flutter analyze

# 2. بناء الإصدارات
flutter clean
flutter pub get
flutter build apk --release
flutter build ipa --release

# 3. التوقيع والتحميل
# ... تحميل على المتاجر

# 4. التحقق
# اختبر التطبيق على جهاز فعلي
# تحقق من البيانات الحقيقية

# 5. الإعلان
# أعلن عن الإصدار الجديد
# أرسل إشعارات المستخدمين
```

---

**ملاحظات مهمة:**
- احتفظ بنسخة احتياطية من الـ Keys
- وثّق جميع العمليات
- اختبر الإصدار في بيئة اختبار قبل الإنتاج
- راقب الأخطاء بعد الإطلاق

