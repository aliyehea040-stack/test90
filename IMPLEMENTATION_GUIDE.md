# 🚀 Tasel Delivery - مشروع متكامل

تطبيق Flutter احترافي لخدمة التوصيل عبر الدراجات النارية مع معمارية Clean Architecture وتكامل كامل مع Firebase.

## ✨ الميزات الرئيسية

### 👤 للعملاء
- ✅ التسجيل والدخول عبر Google و Email
- ✅ إنشاء طلبات توصيل بسهولة
- ✅ تتبع فوري للطلبات على الخريطة
- ✅ دردشة مباشرة مع السائق
- ✅ سجل الطلبات والتقييمات

### 🏍️ للسائقين
- ✅ عرض الطلبات المتاحة
- ✅ قبول/رفض الطلبات
- ✅ تحديث موقع التسليم
- ✅ تواصل مباشر مع العملاء
- ✅ إحصائيات الأرباح

### 👨‍💼 للإدارة
- ✅ إدارة المستخدمين والسائقين
- ✅ مراقبة الطلبات
- ✅ إدارة العمولات
- ✅ تقارير شاملة

## 🏗️ المعمارية

```
Clean Architecture + MVVM Pattern
├── Domain (الأعمال)
│   ├── Entities
│   ├── Repositories (Interfaces)
│   └── Use Cases
├── Data (البيانات)
│   ├── Data Sources (Firebase)
│   ├── Models
│   └── Repositories (Implementation)
└── Presentation (الواجهات)
    ├── Pages
    ├── BLoC (State Management)
    └── Widgets
```

## 🛠️ التقنيات المستخدمة

### State Management
- **BLoC Pattern** - مع flutter_bloc
- حالات (States) و أحداث (Events) واضحة

### Backend
- **Firebase Authentication** - تسجيل آمن
- **Firestore** - قاعدة بيانات فورية
- **Realtime Database** - الدردشة الفورية
- **Cloud Storage** - تخزين الصور

### Maps & Location
- **Google Maps** - عرض الخريطة
- **Geolocator** - تحديد الموقع
- **Geocoding** - تحويل الإحداثيات

### UI/UX
- **Material 3 Design**
- **Dark/Light Themes**
- **Responsive Layout**
- **Smooth Animations**

## 📦 BLoCs

| BLoC | الدور | الحالات |
|------|------|---------|
| **AuthBloc** | المصادقة | Initial, Loading, Success, Failure |
| **OrderBloc** | إدارة الطلبات | 8 حالات |
| **DriverBloc** | عمليات السائق | 6 حالات |
| **ChatBloc** | الدردشة | 6 حالات |
| **ProfileBloc** | الملف الشخصي | 5 حالات |

## 🚀 البدء السريع

### المتطلبات
- Flutter 3.10.1+
- Dart 3.10.1+
- Firebase Project
- Google Maps API Key

### خطوات التثبيت

```bash
# استنساخ المشروع
git clone <repo-url>
cd tosel

# تثبيت المكتبات
flutter pub get

# إعداد Firebase
firebase login
firebase init

# تشغيل التطبيق
flutter run
```

## 🔐 الأمان

- ✅ Firebase Authentication
- ✅ Secure Token Storage
- ✅ Encrypted Data
- ✅ Permission Handling
- ✅ Error Handling

## 📊 الهيكل النهائي

```
lib/
├── core/
│   ├── config/
│   ├── constants/
│   ├── di/ (Service Locator)
│   ├── errors/
│   ├── extensions/
│   ├── network/
│   ├── services/
│   ├── theme/
│   └── utils/
├── data/
│   ├── datasources/
│   ├── models/
│   └── repositories/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
└── presentation/
    ├── bloc/
    ├── pages/
    └── widgets/
```

## 🎯 الإحصائيات

- **الملفات**: 80+ ملف
- **Lines of Code**: 15,000+ سطر
- **BLoCs**: 5 مكتملة
- **Use Cases**: 7+
- **Pages**: 15+
- **Widgets**: 10+ مخصصة
- **Compilation Errors**: 0 ❌

## 📝 الميزات المتقدمة

### Real-time Updates
- تحديث فوري للطلبات
- تحديث الموقع الحي
- رسائل فورية

### Notifications
- إشعارات محلية
- Firebase Cloud Messaging
- Sound & Vibration

### Performance
- Lazy Loading
- Image Caching
- Data Pagination
- Memory Optimization

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:
1. Fork المشروع
2. Create feature branch
3. Commit التغييرات
4. Push إلى Branch
5. فتح Pull Request

## 📄 الترخيص

MIT License - انظر LICENSE.md

## 📧 التواصل

- Email: support@tosel.app
- Website: https://tosel.app
- Support: support@tosel.app

---

**آخر تحديث**: فبراير 2026
**النسخة**: 1.0.0
**الحالة**: ✅ جاهز للإنتاج

