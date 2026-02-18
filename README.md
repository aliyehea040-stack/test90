npm install -g firebase-toolsnpm install -g firebase-tools   Future<void> main() async {
     WidgetsFlutterBinding.ensureInitialized();
     try {
       await Firebase.initializeApp();
     } catch (e) {
       print('Firebase not configured: $e');
     }
     await init();
     runApp(const MyApp());
   }
      Future<void> main() async {
     WidgetsFlutterBinding.ensureInitialized();
     try {
       await Firebase.initializeApp();
     } catch (e) {
       print('Firebase not configured: $e');
     }
     await init();
     runApp(const MyApp());
   }
      Future<void> main() async {
     WidgetsFlutterBinding.ensureInitialized();
     try {
       await Firebase.initializeApp();
     } catch (e) {
       print('Firebase not configured: $e');
     }
     await init();
     runApp(const MyApp());
   }
      Future<void> main() async {
     WidgetsFlutterBinding.ensureInitialized();
     try {
       await Firebase.initializeApp();
     } catch (e) {
       print('Firebase not configured: $e');
     }
     await init();
     runApp(const MyApp());
   }
   # Tasel Delivery - Motorcycle Delivery Application

A professional Flutter application for connecting customers with motorcycle delivery drivers. Built with Clean Architecture, Firebase, and modern Flutter practices.

## 🚀 Features

### Customer App
- Google Sign-In authentication
- Location services with Google Maps
- Order placement with item details
- Real-time order tracking
- Direct messaging with drivers
- Push notifications
- Order history
- Driver rating system

### Driver App
- Driver-specific authentication
- Toggle availability for orders
- New order notifications
- Order details and route visualization
- Order status updates (picked up, delivered)
- Real-time customer communication
- Earnings tracking

### Admin Panel
- Admin authentication
- User and driver management
- Driver registration approval
- Order monitoring
- Commission rate configuration
- User/driver blocking
- Analytics dashboard

## 🏗️ Architecture

This project follows Clean Architecture principles:

```
lib/
├── core/                 # Core utilities, constants, themes, errors
│   ├── constants/        
│   ├── errors/           
│   ├── theme/            
│   ├── utils/            
│   └── network/          
├── data/                 # Data models, repositories, datasources
│   ├── models/           
│   ├── repositories/     
│   ├── datasources/      
│   └── mappers/          
├── domain/               # Business logic, entities, use cases
│   ├── entities/         
│   ├── repositories/     
│   └── usecases/         
├── presentation/         # UI, BLoCs, pages, widgets
│   ├── pages/            
│   ├── widgets/          
│   ├── bloc/             
│   ├── cubits/           
│   └── providers/        
└── features/             # Feature-based organization
    ├── auth/
    ├── home/
    ├── map/
    ├── tracking/
    ├── chat/
    ├── orders/
    ├── profile/
    ├── driver/
    └── admin/
```

## 🛠️ Tech Stack

- **Flutter SDK**: 3.10.1+
- **Firebase**: Authentication, Firestore, Storage, FCM
- **State Management**: BLoC/Cubit
- **Navigation**: Go Router
- **Maps**: Google Maps
- **UI/UX**: Material 3 Design with Dark/Light themes
- **Architecture**: Clean Architecture with separation of concerns

## 🔧 Setup Instructions

### Prerequisites
- Flutter SDK 3.10.1+
- Android Studio/Xcode
- Firebase project configured

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd tosel
```

### Step 2: Install Dependencies
```bash
flutter pub get
```

### Step 3: Configure Firebase

1. Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Add an Android and iOS app to your Firebase project
3. Download `google-services.json` for Android and `GoogleService-Info.plist` for iOS
4. Place `google-services.json` in `android/app/src/main/`
5. Add `GoogleService-Info.plist` to your iOS project in Xcode

### Step 4: Enable Firebase Services
Enable the following Firebase services:
- Authentication (with Google Sign-In)
- Firestore Database
- Firebase Storage
- Firebase Cloud Messaging

### Step 5: Configure Google Maps
1. Get Google Maps API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Add the API key to your platform-specific configuration:
   - Android: Add to `android/app/src/main/AndroidManifest.xml`
   - iOS: Add to `ios/Runner/AppDelegate.swift`

### Step 6: Run the Application
```bash
flutter run
```

## 📱 Firebase Firestore Structure

### Users Collection
```
users/
├── [user_id]/
│   ├── id: string
│   ├── name: string
│   ├── email: string
│   ├── phone: string?
│   ├── role: string (customer|driver|admin)
│   ├── avatar_url: string?
│   ├── rating: number?
│   ├── total_orders: number?
│   ├── created_at: timestamp
│   ├── is_active: boolean
│   └── is_online: boolean
```

### Orders Collection
```
orders/
├── [order_id]/
│   ├── id: string
│   ├── customer_id: string
│   ├── driver_id: string?
│   ├── customer_name: string
│   ├── driver_name: string?
│   ├── pickup_location: string
│   ├── destination_location: string
│   ├── pickup_lat: number
│   ├── pickup_lng: number
│   ├── destination_lat: number
│   ├── destination_lng: number
│   ├── order_details: string
│   ├── estimated_price: number
│   ├── status: string (pending|accepted|picked_up|delivered|cancelled)
│   ├── payment_method: string (cash|card)
│   ├── is_paid: boolean
│   ├── driver_rating: number?
│   ├── customer_notes: string?
│   ├── created_at: timestamp
│   ├── accepted_at: timestamp?
│   ├── picked_up_at: timestamp?
│   ├── delivered_at: timestamp?
│   ├── distance: number?
│   └── estimated_delivery_time: number?
```

### Chats Collection
```
chats/
├── [chat_room_id]/
│   ├── messages/
│   │   ├── [message_id]/
│   │   │   ├── sender_id: string
│   │   │   ├── sender_type: string (customer|driver)
│   │   │   ├── content: string
│   │   │   ├── timestamp: timestamp
│   │   │   └── is_read: boolean
│   ├── participants/
│   │   ├── customer_id: string
│   │   └── driver_id: string
│   └── last_message: string
```

## 🎨 UI Components

- Modern Material 3 design
- Responsive layouts
- Smooth animations
- Dark/Light mode support
- Professional color scheme (Primary: Dark Green #1B5E20)

## 🧪 Testing

Run tests:
```bash
flutter test
```

Generate test coverage:
```bash
flutter test --coverage
```

## 🚀 Deployment

### Android
```bash
flutter build apk --release
# Or for app bundle
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support, please open an issue in the repository.