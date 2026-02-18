# 🧪 Testing Guide - Tasel Delivery

## أنواع الاختبارات

### 1. Unit Tests
اختبار الوحدات الفردية بدون تبعيات خارجية.

```bash
flutter test test/unit/
```

**مثال اختبار Use Case:**
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

void main() {
  group('GetUserOrdersUseCase', () {
    late GetUserOrdersUseCase useCase;
    late MockOrderRepository mockOrderRepository;

    setUp(() {
      mockOrderRepository = MockOrderRepository();
      useCase = GetUserOrdersUseCase(mockOrderRepository);
    });

    test('should return list of orders when successful', () async {
      // Arrange
      final userId = 'test-user-id';
      final orders = [/* test data */];
      when(mockOrderRepository.getUserOrders(userId))
          .thenAnswer((_) async => Right(orders));

      // Act
      final result = await useCase(userId);

      // Assert
      expect(result, Right(orders));
      verify(mockOrderRepository.getUserOrders(userId));
    });
  });
}
```

### 2. Widget Tests
اختبار الـ UI والـ Widgets.

```bash
flutter test test/widget/
```

**مثال اختبار Widget:**
```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('CustomElevatedButton renders correctly', (tester) async {
    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: CustomElevatedButton(
            text: 'Test Button',
            onPressed: () {},
          ),
        ),
      ),
    );

    expect(find.byType(CustomElevatedButton), findsOneWidget);
    expect(find.text('Test Button'), findsOneWidget);
  });
}
```

### 3. BLoC Tests
اختبار منطق الـ BLoC باستخدام bloc_test.

```bash
flutter test test/bloc/
```

**مثال اختبار BLoC:**
```dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('OrderBloc', () {
    late OrderBloc orderBloc;
    late MockGetAvailableOrdersUseCase mockGetAvailableOrders;

    setUp(() {
      mockGetAvailableOrders = MockGetAvailableOrdersUseCase();
      orderBloc = OrderBloc(
        getAvailableOrdersUseCase: mockGetAvailableOrders,
        // ... other dependencies
      );
    });

    blocTest<OrderBloc, OrderState>(
      'emits [OrderLoading, AvailableOrdersLoaded] when GetAvailableOrdersEvent is added',
      build: () => orderBloc,
      act: (bloc) {
        when(mockGetAvailableOrders.call())
            .thenAnswer((_) async => Right(testOrders));
        bloc.add(const GetAvailableOrdersEvent());
      },
      expect: () => [
        const OrderLoading(),
        AvailableOrdersLoaded(testOrders),
      ],
    );
  });
}
```

### 4. Integration Tests
اختبار سير العمل الكامل.

```bash
flutter test integration_test/
```

## تشغيل الاختبارات

```bash
# جميع الاختبارات
flutter test

# اختبار معين
flutter test test/unit/order_repository_test.dart

# مع تقرير التغطية
flutter test --coverage

# اختبارات محددة
flutter test -k "OrderBloc"
```

## Coverage

```bash
# تثبيت أدوات التقرير
pub global activate coverage

# تشغيل وتحليل
flutter test --coverage
pub global run coverage:format_coverage --packages=.packages --report-on=lib

# عرض التقرير
open coverage/index.html
```

## Best Practices

✅ **استخدم Mocks بدل الـ Real Objects**
```dart
when(mockRepository.getOrders())
    .thenAnswer((_) async => Right(orders));
```

✅ **اختبر الحالات الناجحة والفاشلة**
```dart
group('Success cases', () { /* ... */ });
group('Failure cases', () { /* ... */ });
```

✅ **استخدم Fixtures للـ Test Data**
```dart
const testOrder = Order(/* ... */);
```

✅ **اختبر التفاعلات والـ Assertions**
```dart
verify(mockRepository.getOrders()).called(1);
expect(result, isA<Right>());
```

## ملفات الاختبار الموصى بها

```
test/
├── unit/
│   ├── domain/
│   │   └── usecases/
│   ├── data/
│   │   ├── datasources/
│   │   └── repositories/
│   └── presentation/
│       └── bloc/
├── widget/
│   ├── pages/
│   ├── widgets/
│   └── bloc/
└── fixtures/
    ├── order_fixtures.dart
    ├── user_fixtures.dart
    └── mock_repositories.dart
```

## GitHub Actions CI/CD

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: subosito/flutter-action@v1
      - run: flutter pub get
      - run: flutter test
      - run: flutter test --coverage
```

---

**اهداف التغطية**:
- Domain Layer: 90%+
- Data Layer: 85%+
- Presentation: 70%+

