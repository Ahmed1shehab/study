# The Complete Flutter Mastery Guide: GetIt, GetX & RxDart

> From Zero to Expert — Every concept, every pattern, every line of code explained.

---

# PART 1: GetIt — Dependency Injection & Service Locator

---

## Chapter 1: Understanding Dependency Injection

### 1.1 What is Dependency Injection (DI)?

Dependency Injection is a design pattern where an object receives its dependencies from an external source rather than creating them itself. Instead of a class saying "I will create what I need," it says "Give me what I need."

**Without DI (Tightly Coupled — BAD):**

```dart
class UserRepository {
  final ApiClient _apiClient = ApiClient(); // ❌ Creates its own dependency

  Future<User> getUser(int id) {
    return _apiClient.get('/users/$id');
  }
}
```

**With DI (Loosely Coupled — GOOD):**

```dart
class UserRepository {
  final ApiClient _apiClient; // ✅ Receives dependency from outside

  UserRepository(this._apiClient);

  Future<User> getUser(int id) {
    return _apiClient.get('/users/$id');
  }
}
```

### 1.2 What is a Service Locator?

A Service Locator is a central registry where you register services and retrieve them from anywhere in your app. **GetIt** is a Service Locator for Dart/Flutter.

Think of it as a **global phone book**: you register a service once, and any part of your app can look it up.

### 1.3 Why Use GetIt?

| Benefit | Explanation |
|---------|-------------|
| **Decoupling** | Classes don't know how their dependencies are created |
| **Testability** | Swap real services with mocks easily |
| **Singleton Management** | One instance shared across the entire app |
| **No Context Needed** | Unlike Provider, GetIt doesn't need BuildContext |
| **Pure Dart** | Works in non-Flutter Dart projects too |
| **Async Support** | Can handle async initialization |

---

## Chapter 2: Installation & Setup

### 2.1 Adding GetIt

```yaml
# pubspec.yaml
dependencies:
  get_it: ^7.6.4
```

```bash
flutter pub get
```

### 2.2 Creating the Service Locator

Create a file called `injection_container.dart` (or `locator.dart`):

```dart
// lib/injection_container.dart
import 'package:get_it/get_it.dart';

final getIt = GetIt.instance;
// OR shorthand:
final sl = GetIt.instance; // "sl" = service locator

Future<void> configureDependencies() async {
  // All registrations go here
}
```

### 2.3 Initializing in main.dart

```dart
// lib/main.dart
import 'injection_container.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await configureDependencies();
  runApp(const MyApp());
}
```

---

## Chapter 3: Registration Types (The Core of GetIt)

GetIt has **three** registration methods. Understanding each one deeply is critical.

### 3.1 Factory — `registerFactory`

Creates a **NEW instance every time** you request it.

```dart
getIt.registerFactory<UserRepository>(() => UserRepository());
```

**When to use:** When each consumer needs its own fresh instance (e.g., form controllers, ViewModels with local state).

```dart
// Every call creates a NEW instance
final repo1 = getIt<UserRepository>(); // Instance #1
final repo2 = getIt<UserRepository>(); // Instance #2
print(repo1 == repo2); // false ❗ Different objects
```

**Factory with Parameters:**

```dart
getIt.registerFactoryParam<EmailService, String, void>(
  (serverUrl, _) => EmailService(serverUrl: serverUrl),
);

// Usage:
final emailService = getIt<EmailService>(param1: 'https://mail.example.com');
```

You can pass up to **two** parameters (`param1` and `param2`):

```dart
getIt.registerFactoryParam<PaymentService, String, int>(
  (apiKey, retryCount) => PaymentService(
    apiKey: apiKey,
    retryCount: retryCount,
  ),
);

// Usage:
final paymentService = getIt<PaymentService>(
  param1: 'sk_live_abc123',
  param2: 3,
);
```

### 3.2 Singleton — `registerSingleton`

Creates the instance **immediately** at registration time. Only **one instance** exists.

```dart
getIt.registerSingleton<DatabaseService>(DatabaseService());
```

**When to use:** When the service must be ready immediately and shared everywhere (e.g., database connections, loggers).

```dart
final db1 = getIt<DatabaseService>(); // Same instance
final db2 = getIt<DatabaseService>(); // Same instance
print(db1 == db2); // true ✅ Same object
```

### 3.3 Lazy Singleton — `registerLazySingleton`

Creates only **one instance**, but **delays creation** until the first time it's requested.

```dart
getIt.registerLazySingleton<AuthService>(() => AuthService());
```

**When to use:** For expensive services you want shared but don't need until they're actually used (most common choice).

```dart
// AuthService is NOT created yet
print('App started'); // AuthService still doesn't exist

// NOW it gets created (first access)
final auth = getIt<AuthService>(); // ← Created here

// Returns the SAME instance
final auth2 = getIt<AuthService>();
print(auth == auth2); // true ✅
```

### 3.4 Comparison Table

| Method | When Created | How Many Instances | Use Case |
|--------|-------------|-------------------|----------|
| `registerFactory` | Every call | Multiple (new each time) | ViewModels, Controllers |
| `registerSingleton` | At registration | One (immediately) | Database, critical services |
| `registerLazySingleton` | First access | One (delayed) | API clients, repositories |

---

## Chapter 4: Working with Interfaces (Abstractions)

This is where GetIt truly shines — programming against interfaces.

### 4.1 Define Abstract Classes

```dart
// lib/domain/repositories/user_repository.dart
abstract class UserRepository {
  Future<User> getUserById(int id);
  Future<List<User>> getAllUsers();
  Future<void> saveUser(User user);
}
```

### 4.2 Create Concrete Implementations

```dart
// lib/data/repositories/user_repository_impl.dart
class UserRepositoryImpl implements UserRepository {
  final ApiClient _apiClient;
  final LocalDatabase _database;

  UserRepositoryImpl({
    required ApiClient apiClient,
    required LocalDatabase database,
  })  : _apiClient = apiClient,
        _database = database;

  @override
  Future<User> getUserById(int id) async {
    try {
      return await _apiClient.get('/users/$id');
    } catch (_) {
      return await _database.getUser(id); // Fallback to local
    }
  }

  @override
  Future<List<User>> getAllUsers() async {
    return await _apiClient.get('/users');
  }

  @override
  Future<void> saveUser(User user) async {
    await _apiClient.post('/users', user.toJson());
    await _database.saveUser(user); // Cache locally
  }
}
```

### 4.3 Register with Interface Binding

```dart
void configureDependencies() {
  // Register the IMPLEMENTATION, but expose the INTERFACE
  getIt.registerLazySingleton<UserRepository>(
    () => UserRepositoryImpl(
      apiClient: getIt<ApiClient>(),
      database: getIt<LocalDatabase>(),
    ),
  );
}
```

### 4.4 Consuming — Classes Only Know the Interface

```dart
class GetUserUseCase {
  final UserRepository _repository; // ← Uses abstract type

  GetUserUseCase(this._repository);

  Future<User> execute(int id) => _repository.getUserById(id);
}

// Usage:
final useCase = GetUserUseCase(getIt<UserRepository>());
// GetUserUseCase has NO IDEA it's UserRepositoryImpl behind the scenes
```

---

## Chapter 5: Async Registration

### 5.1 registerSingletonAsync

Some services need async initialization (databases, shared preferences, etc.):

```dart
getIt.registerSingletonAsync<SharedPreferences>(
  () async => await SharedPreferences.getInstance(),
);
```

### 5.2 Waiting for Async Services

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  configureDependencies();

  // Wait for ALL async singletons to be ready
  await getIt.allReady();

  runApp(const MyApp());
}
```

### 5.3 dependsOn — Controlling Init Order

When one service depends on another async service:

```dart
getIt.registerSingletonAsync<SharedPreferences>(
  () async => await SharedPreferences.getInstance(),
);

getIt.registerSingletonAsync<SettingsService>(
  () async {
    final prefs = getIt<SharedPreferences>();
    return SettingsService(prefs);
  },
  dependsOn: [SharedPreferences], // ← Wait for SharedPreferences first
);
```

### 5.4 isReady — Check Individual Service

```dart
// Check if a specific service is ready
await getIt.isReady<SharedPreferences>();

// Use in a FutureBuilder
FutureBuilder(
  future: getIt.isReady<DatabaseService>(),
  builder: (context, snapshot) {
    if (snapshot.hasData) {
      return const HomeScreen();
    }
    return const SplashScreen();
  },
);
```

---

## Chapter 6: Named Registrations

When you need multiple instances of the same type:

```dart
// Register two different API clients
getIt.registerLazySingleton<ApiClient>(
  () => ApiClient(baseUrl: 'https://api.main.com'),
  instanceName: 'mainApi',
);

getIt.registerLazySingleton<ApiClient>(
  () => ApiClient(baseUrl: 'https://api.backup.com'),
  instanceName: 'backupApi',
);

// Retrieve by name
final mainApi = getIt<ApiClient>(instanceName: 'mainApi');
final backupApi = getIt<ApiClient>(instanceName: 'backupApi');
```

---

## Chapter 7: Scopes

Scopes let you create temporary registrations that can be pushed and popped.

### 7.1 Pushing a Scope

```dart
// Create a new scope
getIt.pushNewScope(
  scopeName: 'userSession',
  init: (getIt) {
    getIt.registerSingleton<UserSession>(
      UserSession(userId: currentUserId),
    );
  },
);
```

### 7.2 Popping a Scope

```dart
// When user logs out, dispose all session-related services
await getIt.popScope();
```

### 7.3 Practical Example — User Login/Logout

```dart
class AuthManager {
  Future<void> onLogin(User user) async {
    getIt.pushNewScope(
      scopeName: 'authenticated',
      init: (getIt) {
        getIt.registerSingleton<UserSession>(UserSession(user: user));
        getIt.registerLazySingleton<UserProfileService>(
          () => UserProfileService(getIt<ApiClient>(), user.id),
        );
        getIt.registerLazySingleton<UserSettingsService>(
          () => UserSettingsService(getIt<SharedPreferences>(), user.id),
        );
      },
    );
  }

  Future<void> onLogout() async {
    await getIt.popScope(); // All session services destroyed
  }
}
```

---

## Chapter 8: Reset & Unregister

### 8.1 Resetting GetIt

```dart
// Reset everything — useful in tests
await getIt.reset();
```

### 8.2 Unregistering a Single Service

```dart
getIt.unregister<AuthService>();
```

### 8.3 Resetting a Lazy Singleton

Force a lazy singleton to be re-created on next access:

```dart
getIt.resetLazySingleton<CacheService>();
```

---

## Chapter 9: Disposing Services

### 9.1 dispose callback on Registration

```dart
getIt.registerLazySingleton<DatabaseService>(
  () => DatabaseService(),
  dispose: (service) => service.close(), // Called when unregistered/reset
);
```

### 9.2 Disposable Interface

```dart
class WebSocketService implements Disposable {
  WebSocket? _socket;

  @override
  FutureOr onDispose() {
    _socket?.close();
  }
}

// GetIt automatically calls onDispose() when resetting/unregistering
getIt.registerSingleton<WebSocketService>(WebSocketService());
```

---

## Chapter 10: Complete Real-World GetIt Architecture

### 10.1 Project Structure

```
lib/
├── main.dart
├── injection_container.dart
├── core/
│   ├── network/
│   │   ├── api_client.dart
│   │   └── network_info.dart
│   └── errors/
│       └── failures.dart
├── features/
│   └── authentication/
│       ├── data/
│       │   ├── datasources/
│       │   │   ├── auth_remote_datasource.dart
│       │   │   └── auth_local_datasource.dart
│       │   ├── models/
│       │   │   └── user_model.dart
│       │   └── repositories/
│       │       └── auth_repository_impl.dart
│       ├── domain/
│       │   ├── entities/
│       │   │   └── user.dart
│       │   ├── repositories/
│       │   │   └── auth_repository.dart
│       │   └── usecases/
│       │       ├── login_usecase.dart
│       │       └── register_usecase.dart
│       └── presentation/
│           ├── cubit/
│           │   └── auth_cubit.dart
│           └── pages/
│               └── login_page.dart
```

### 10.2 Full injection_container.dart

```dart
import 'package:get_it/get_it.dart';
import 'package:http/http.dart' as http;
import 'package:shared_preferences/shared_preferences.dart';
import 'package:internet_connection_checker/internet_connection_checker.dart';

final sl = GetIt.instance;

Future<void> configureDependencies() async {
  //========================================
  // EXTERNAL DEPENDENCIES
  //========================================
  final sharedPreferences = await SharedPreferences.getInstance();
  sl.registerSingleton<SharedPreferences>(sharedPreferences);
  sl.registerLazySingleton(() => http.Client());
  sl.registerLazySingleton(() => InternetConnectionChecker());

  //========================================
  // CORE
  //========================================
  sl.registerLazySingleton<NetworkInfo>(
    () => NetworkInfoImpl(sl<InternetConnectionChecker>()),
  );
  sl.registerLazySingleton<ApiClient>(
    () => ApiClient(client: sl<http.Client>()),
  );

  //========================================
  // DATA SOURCES
  //========================================
  sl.registerLazySingleton<AuthRemoteDataSource>(
    () => AuthRemoteDataSourceImpl(apiClient: sl<ApiClient>()),
  );
  sl.registerLazySingleton<AuthLocalDataSource>(
    () => AuthLocalDataSourceImpl(prefs: sl<SharedPreferences>()),
  );

  //========================================
  // REPOSITORIES
  //========================================
  sl.registerLazySingleton<AuthRepository>(
    () => AuthRepositoryImpl(
      remoteDataSource: sl<AuthRemoteDataSource>(),
      localDataSource: sl<AuthLocalDataSource>(),
      networkInfo: sl<NetworkInfo>(),
    ),
  );

  //========================================
  // USE CASES
  //========================================
  sl.registerLazySingleton(() => LoginUseCase(sl<AuthRepository>()));
  sl.registerLazySingleton(() => RegisterUseCase(sl<AuthRepository>()));

  //========================================
  // CUBITS / BLOCS (Factory — new per screen)
  //========================================
  sl.registerFactory(
    () => AuthCubit(
      loginUseCase: sl<LoginUseCase>(),
      registerUseCase: sl<RegisterUseCase>(),
    ),
  );
}
```

### 10.3 Using in Widgets

```dart
class LoginPage extends StatelessWidget {
  const LoginPage({super.key});

  @override
  Widget build(BuildContext context) {
    // Get a fresh AuthCubit (registered as Factory)
    final authCubit = sl<AuthCubit>();

    return BlocProvider(
      create: (_) => authCubit,
      child: const LoginForm(),
    );
  }
}
```

---

## Chapter 11: Testing with GetIt

### 11.1 Swapping Implementations for Tests

```dart
// test/features/auth/auth_cubit_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

class MockAuthRepository extends Mock implements AuthRepository {}

void main() {
  late AuthCubit authCubit;
  late MockAuthRepository mockAuthRepository;

  setUp(() {
    // Reset GetIt before each test
    sl.reset();

    mockAuthRepository = MockAuthRepository();

    // Register mock instead of real implementation
    sl.registerLazySingleton<AuthRepository>(() => mockAuthRepository);
    sl.registerLazySingleton(() => LoginUseCase(sl<AuthRepository>()));

    authCubit = AuthCubit(loginUseCase: sl<LoginUseCase>());
  });

  test('should login successfully', () async {
    // Arrange
    when(mockAuthRepository.login(any, any))
        .thenAnswer((_) async => Right(testUser));

    // Act
    await authCubit.login('test@email.com', 'password');

    // Assert
    expect(authCubit.state, isA<AuthSuccess>());
  });
}
```

### 11.2 allowReassignment Flag

```dart
// In test setup, allow overwriting registrations
GetIt.instance.allowReassignment = true;
```

---

# PART 2: GetX — The All-in-One Flutter Framework

---

## Chapter 12: What is GetX?

GetX is a complete ecosystem for Flutter providing:

1. **State Management** (reactive and simple)
2. **Route Management** (navigation without context)
3. **Dependency Injection** (built-in DI)
4. **Utilities** (snackbars, dialogs, translations, themes, and more)

### 12.1 Installation

```yaml
dependencies:
  get: ^4.6.6
```

### 12.2 Setup — Replace MaterialApp

```dart
import 'package:get/get.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return GetMaterialApp(  // ← Replace MaterialApp
      title: 'My App',
      home: const HomePage(),
    );
  }
}
```

---

## Chapter 13: State Management — Simple (GetBuilder)

### 13.1 The Controller

```dart
class CounterController extends GetxController {
  int count = 0;

  void increment() {
    count++;
    update(); // ← Manually notify listeners (like setState)
  }

  void decrement() {
    count--;
    update();
  }

  void reset() {
    count = 0;
    update();
  }
}
```

### 13.2 Using GetBuilder in UI

```dart
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Simple State')),
      body: Center(
        child: GetBuilder<CounterController>(
          init: CounterController(), // Initialize controller
          builder: (controller) {
            return Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Text(
                  '${controller.count}',
                  style: const TextStyle(fontSize: 48),
                ),
                const SizedBox(height: 20),
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    ElevatedButton(
                      onPressed: controller.decrement,
                      child: const Text('-'),
                    ),
                    const SizedBox(width: 20),
                    ElevatedButton(
                      onPressed: controller.increment,
                      child: const Text('+'),
                    ),
                  ],
                ),
              ],
            );
          },
        ),
      ),
    );
  }
}
```

### 13.3 Updating Specific IDs

```dart
class ProfileController extends GetxController {
  String name = 'John';
  int age = 25;

  void changeName(String newName) {
    name = newName;
    update(['name_display']); // Only rebuilds widgets with id: 'name_display'
  }

  void changeAge(int newAge) {
    age = newAge;
    update(['age_display']); // Only rebuilds widgets with id: 'age_display'
  }
}

// In UI:
GetBuilder<ProfileController>(
  id: 'name_display', // ← This ID
  builder: (c) => Text(c.name),
),
GetBuilder<ProfileController>(
  id: 'age_display', // ← This ID
  builder: (c) => Text('${c.age}'),
),
```

---

## Chapter 14: State Management — Reactive (Obx)

### 14.1 Making Variables Observable with `.obs`

```dart
class ShoppingController extends GetxController {
  // Three ways to make reactive variables:

  // Way 1: Using .obs extension
  var itemCount = 0.obs;
  var productName = 'Widget'.obs;
  var price = 9.99.obs;
  var isInStock = true.obs;

  // Way 2: Using Rx<Type>
  Rx<User?> currentUser = Rx<User?>(null);
  Rx<Color> themeColor = Rx<Color>(Colors.blue);

  // Way 3: Using RxInt, RxString, RxBool, RxDouble
  RxInt quantity = RxInt(1);
  RxString category = RxString('Electronics');
  RxBool isLoading = RxBool(false);

  // Observable Lists
  RxList<String> cartItems = <String>[].obs;
  // OR
  var cartItems2 = RxList<String>([]);

  // Observable Maps
  RxMap<String, int> inventory = <String, int>{}.obs;
  // OR
  var inventory2 = RxMap<String, int>({});

  // Observable Sets
  RxSet<String> tags = <String>{}.obs;
}
```

### 14.2 Accessing & Modifying Observable Values

```dart
class ShoppingController extends GetxController {
  var count = 0.obs;
  var items = <String>[].obs;
  var userData = <String, dynamic>{}.obs;

  void examples() {
    // READ value — use .value
    int currentCount = count.value;

    // WRITE value — use .value =
    count.value = 10;

    // For primitives, you can also use shortcuts:
    count.value++;
    count.value += 5;

    // Lists — use normal list methods (auto-reactive)
    items.add('Apple');
    items.addAll(['Banana', 'Cherry']);
    items.remove('Apple');
    items.removeAt(0);
    items.clear();
    items.sort();
    items[0] = 'Dragonfruit';

    // To REPLACE entire list:
    items.assignAll(['New', 'List', 'Here']);

    // Maps — use normal map methods (auto-reactive)
    userData['name'] = 'John';
    userData.addAll({'age': 25, 'email': 'john@email.com'});
    userData.remove('age');
  }
}
```

### 14.3 Using Obx in UI

```dart
class ShoppingPage extends StatelessWidget {
  // Find the controller (or put it)
  final ShoppingController controller = Get.put(ShoppingController());

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Obx(() {  // ← Rebuilds when ANY .obs inside changes
          return Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text('Count: ${controller.count.value}'),
              Text('Items: ${controller.items.length}'),
              Text('Loading: ${controller.isLoading.value}'),

              // List rendering
              ...controller.items.map((item) => Text(item)),

              ElevatedButton(
                onPressed: () => controller.count.value++,
                child: const Text('Increment'),
              ),
            ],
          );
        }),
      ),
    );
  }
}
```

### 14.4 Obx vs GetX widget

```dart
// Obx — simple, concise
Obx(() => Text('${controller.count.value}'))

// GetX — more control, provides controller
GetX<ShoppingController>(
  init: ShoppingController(),
  builder: (controller) {
    return Text('${controller.count.value}');
  },
)
```

### 14.5 Rules of Obx

```dart
// ✅ GOOD — Observable accessed inside Obx
Obx(() => Text('${controller.count.value}'))

// ❌ BAD — Variable extracted outside Obx (won't react)
final count = controller.count.value; // Extracted here
Obx(() => Text('$count')) // Won't update!

// ❌ BAD — No observable inside Obx
Obx(() => Text('Hello')) // Error! No .obs variable used

// ✅ GOOD — Conditional with observable
Obx(() => controller.isLoading.value
    ? const CircularProgressIndicator()
    : Text('Count: ${controller.count.value}'))
```

---

## Chapter 15: GetxController Lifecycle

### 15.1 Lifecycle Methods

```dart
class ProductController extends GetxController {
  var products = <Product>[].obs;
  var isLoading = false.obs;

  @override
  void onInit() {
    super.onInit();
    // Called immediately after the controller is created
    // Perfect for: initial data fetching, listener setup
    print('Controller created');
    fetchProducts();
  }

  @override
  void onReady() {
    super.onReady();
    // Called 1 frame after onInit (after widget is rendered)
    // Perfect for: navigation, dialogs, snackbars after load
    print('Controller ready — widget rendered');
  }

  @override
  void onClose() {
    super.onClose();
    // Called when controller is removed from memory
    // Perfect for: closing streams, disposing controllers, cleanup
    print('Controller destroyed');
  }

  Future<void> fetchProducts() async {
    isLoading.value = true;
    try {
      products.value = await ApiService.getProducts();
    } catch (e) {
      Get.snackbar('Error', 'Failed to fetch products');
    } finally {
      isLoading.value = false;
    }
  }
}
```

### 15.2 Workers — Reactive Listeners

Workers are listeners that trigger actions when observables change:

```dart
class SearchController extends GetxController {
  var searchQuery = ''.obs;
  var searchResults = <Product>[].obs;
  var selectedCategory = 'All'.obs;
  var cartItems = <Product>[].obs;

  @override
  void onInit() {
    super.onInit();

    // 1. ever — called EVERY TIME the value changes
    ever(searchQuery, (String query) {
      print('Search changed to: $query');
    });

    // 2. debounce — waits N milliseconds after the LAST change
    //    Perfect for search inputs
    debounce(
      searchQuery,
      (String query) {
        if (query.isNotEmpty) {
          performSearch(query); // Only searches after user stops typing
        }
      },
      time: const Duration(milliseconds: 500),
    );

    // 3. interval — called at most once per N milliseconds
    //    Perfect for rate limiting
    interval(
      searchQuery,
      (String query) {
        logSearchAnalytics(query);
      },
      time: const Duration(seconds: 2),
    );

    // 4. once — called only the FIRST time the value changes
    once(selectedCategory, (String category) {
      showTutorialForCategory(category);
    });

    // 5. everAll — listen to multiple observables
    everAll(
      [searchQuery, selectedCategory],
      (_) {
        print('Either search or category changed');
        refreshResults();
      },
    );
  }

  void performSearch(String query) async {
    searchResults.value = await ApiService.search(query);
  }

  void logSearchAnalytics(String query) {
    AnalyticsService.log('search', {'query': query});
  }

  void showTutorialForCategory(String category) {
    Get.snackbar('Tip', 'Browse $category products by swiping!');
  }

  void refreshResults() {
    // Combined refresh logic
  }
}
```

---

## Chapter 16: GetX Dependency Injection

### 16.1 Get.put — Immediate Injection

```dart
// Creates and inserts the controller immediately
final controller = Get.put(MyController());

// With tag (for multiple instances of the same type)
final controller1 = Get.put(MyController(), tag: 'page1');
final controller2 = Get.put(MyController(), tag: 'page2');

// Permanent — won't be disposed even if widget is removed
Get.put(AuthController(), permanent: true);
```

### 16.2 Get.lazyPut — Lazy Injection

```dart
// Only creates the controller when first accessed
Get.lazyPut<ApiController>(() => ApiController());

// With fenix: true — recreates if disposed and accessed again
Get.lazyPut<ApiController>(() => ApiController(), fenix: true);
```

### 16.3 Get.putAsync — Async Injection

```dart
Get.putAsync<DatabaseService>(() async {
  final db = DatabaseService();
  await db.initialize();
  return db;
});
```

### 16.4 Get.find — Retrieving Instances

```dart
// Find an already registered controller
final controller = Get.find<MyController>();

// Find with tag
final controller1 = Get.find<MyController>(tag: 'page1');
```

### 16.5 Get.create — Factory-like

```dart
// Creates a NEW instance every time Get.find is called
Get.create<LogEntry>(() => LogEntry(timestamp: DateTime.now()));
```

### 16.6 Bindings — Organized DI

Bindings group related dependency registrations:

```dart
class HomeBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut<HomeController>(() => HomeController());
    Get.lazyPut<ProductService>(() => ProductService());
    Get.lazyPut<CartService>(() => CartService());
  }
}

// Use with routes
GetPage(
  name: '/home',
  page: () => const HomePage(),
  binding: HomeBinding(),
),

// Or use with navigation
Get.to(() => const HomePage(), binding: HomeBinding());
```

### 16.7 BindingsBuilder — Quick Inline Bindings

```dart
GetPage(
  name: '/profile',
  page: () => const ProfilePage(),
  binding: BindingsBuilder(() {
    Get.lazyPut<ProfileController>(() => ProfileController());
  }),
),
```

---

## Chapter 17: GetX Route Management

### 17.1 Basic Navigation

```dart
// Navigate to a new page
Get.to(() => const DetailPage());

// Navigate and remove previous page from stack
Get.off(() => const HomePage());

// Navigate and remove ALL previous pages
Get.offAll(() => const LoginPage());

// Go back
Get.back();

// Go back and return result
Get.back(result: 'data from detail page');

// Get result from navigation
final result = await Get.to(() => const DetailPage());
print(result); // 'data from detail page'
```

### 17.2 Named Routes

```dart
// Define routes in GetMaterialApp
GetMaterialApp(
  initialRoute: '/splash',
  getPages: [
    GetPage(name: '/splash', page: () => const SplashPage()),
    GetPage(name: '/login', page: () => const LoginPage()),
    GetPage(name: '/home', page: () => const HomePage()),
    GetPage(
      name: '/product/:id', // ← Dynamic parameter
      page: () => const ProductPage(),
    ),
    GetPage(
      name: '/profile',
      page: () => const ProfilePage(),
      binding: ProfileBinding(),
      transition: Transition.fadeIn,
      transitionDuration: const Duration(milliseconds: 300),
    ),
  ],
)

// Navigate with named routes
Get.toNamed('/home');
Get.offNamed('/login');
Get.offAllNamed('/home');

// Pass arguments
Get.toNamed('/profile', arguments: {'userId': 123});

// Retrieve arguments
final args = Get.arguments;
print(args['userId']); // 123

// Dynamic URL parameters
Get.toNamed('/product/42');

// Retrieve URL parameters
final productId = Get.parameters['id']; // '42'

// Query parameters
Get.toNamed('/products?category=shoes&sort=price');
final category = Get.parameters['category']; // 'shoes'
final sort = Get.parameters['sort']; // 'price'
```

### 17.3 Route Transitions

```dart
GetPage(
  name: '/detail',
  page: () => const DetailPage(),
  transition: Transition.rightToLeft, // ← Slide transition
  transitionDuration: const Duration(milliseconds: 400),
  curve: Curves.easeInOut,
),

// Available transitions:
// Transition.fade
// Transition.fadeIn
// Transition.rightToLeft
// Transition.leftToRight
// Transition.upToDown
// Transition.downToUp
// Transition.rightToLeftWithFade
// Transition.leftToRightWithFade
// Transition.zoom
// Transition.topLevel
// Transition.noTransition
// Transition.cupertino
// Transition.cupertinoDialog
// Transition.size
// Transition.native
```

### 17.4 Middleware

```dart
class AuthMiddleware extends GetMiddleware {
  @override
  int? get priority => 1; // Lower number = higher priority

  @override
  RouteSettings? redirect(String? route) {
    // Check if user is authenticated
    final isLoggedIn = AuthService.isLoggedIn;
    if (!isLoggedIn) {
      return const RouteSettings(name: '/login');
    }
    return null; // null means proceed normally
  }

  @override
  GetPage? onPageCalled(GetPage? page) {
    print('Page ${page?.name} is being called');
    return page; // Can modify the page here
  }

  @override
  void onPageDispose() {
    print('Page disposed');
  }

  @override
  List<Bindings>? onBindingsStart(List<Bindings>? bindings) {
    return bindings; // Can modify bindings
  }

  @override
  GetPageBuilder? onPageBuildStart(GetPageBuilder? page) {
    return page; // Can modify page builder
  }

  @override
  Widget onPageBuilt(Widget page) {
    return page; // Can wrap the page widget
  }
}

// Apply middleware to routes
GetPage(
  name: '/dashboard',
  page: () => const DashboardPage(),
  middlewares: [AuthMiddleware()],
),
```

### 17.5 Nested Navigation

```dart
class MainPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Navigator(
        key: Get.nestedKey(1), // ← Unique ID for this navigator
        initialRoute: '/tab1',
        onGenerateRoute: (settings) {
          if (settings.name == '/tab1') {
            return GetPageRoute(page: () => const Tab1Page());
          }
          if (settings.name == '/tab2') {
            return GetPageRoute(page: () => const Tab2Page());
          }
          return null;
        },
      ),
      bottomNavigationBar: BottomNavigationBar(
        onTap: (index) {
          if (index == 0) Get.toNamed('/tab1', id: 1);
          if (index == 1) Get.toNamed('/tab2', id: 1);
        },
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Tab 1'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Tab 2'),
        ],
      ),
    );
  }
}
```

---

## Chapter 18: GetX Dialogs, Snackbars & BottomSheets

### 18.1 Snackbars

```dart
// Simple snackbar
Get.snackbar('Title', 'Message');

// Customized snackbar
Get.snackbar(
  'Success!',
  'Your profile was updated.',
  snackPosition: SnackPosition.BOTTOM,
  backgroundColor: Colors.green.withOpacity(0.8),
  colorText: Colors.white,
  icon: const Icon(Icons.check_circle, color: Colors.white),
  duration: const Duration(seconds: 3),
  margin: const EdgeInsets.all(10),
  borderRadius: 10,
  isDismissible: true,
  dismissDirection: DismissDirection.horizontal,
  forwardAnimationCurve: Curves.easeOutBack,
  mainButton: TextButton(
    onPressed: () => Get.back(),
    child: const Text('UNDO', style: TextStyle(color: Colors.white)),
  ),
  onTap: (_) {
    print('Snackbar tapped');
  },
);

// Raw snackbar (more control)
Get.rawSnackbar(
  messageText: const Row(
    children: [
      Icon(Icons.warning, color: Colors.yellow),
      SizedBox(width: 10),
      Text('Custom snackbar layout', style: TextStyle(color: Colors.white)),
    ],
  ),
  backgroundColor: Colors.grey[800]!,
  duration: const Duration(seconds: 4),
);
```

### 18.2 Dialogs

```dart
// Simple dialog
Get.defaultDialog(
  title: 'Delete Item',
  middleText: 'Are you sure you want to delete this?',
  textConfirm: 'Delete',
  textCancel: 'Cancel',
  confirmTextColor: Colors.white,
  buttonColor: Colors.red,
  onConfirm: () {
    deleteItem();
    Get.back(); // Close dialog
  },
  onCancel: () {
    print('Cancelled');
  },
);

// Custom dialog
Get.dialog(
  AlertDialog(
    title: const Text('Custom Dialog'),
    content: Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        const TextField(decoration: InputDecoration(labelText: 'Name')),
        const SizedBox(height: 16),
        ElevatedButton(
          onPressed: () => Get.back(result: 'submitted'),
          child: const Text('Submit'),
        ),
      ],
    ),
  ),
  barrierDismissible: false,
);
```

### 18.3 BottomSheets

```dart
// Simple bottom sheet
Get.bottomSheet(
  Container(
    padding: const EdgeInsets.all(20),
    decoration: const BoxDecoration(
      color: Colors.white,
      borderRadius: BorderRadius.vertical(top: Radius.circular(20)),
    ),
    child: Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        const Text('Choose an option', style: TextStyle(fontSize: 20)),
        ListTile(
          leading: const Icon(Icons.camera),
          title: const Text('Camera'),
          onTap: () {
            Get.back();
            openCamera();
          },
        ),
        ListTile(
          leading: const Icon(Icons.photo_library),
          title: const Text('Gallery'),
          onTap: () {
            Get.back();
            openGallery();
          },
        ),
      ],
    ),
  ),
  isScrollControlled: true,
);
```

---

## Chapter 19: GetX Internationalization (Translations)

### 19.1 Define Translations

```dart
class AppTranslations extends Translations {
  @override
  Map<String, Map<String, String>> get keys => {
    'en_US': {
      'hello': 'Hello',
      'welcome': 'Welcome, @name!',
      'items_count': '@count items in cart',
      'login': 'Login',
      'logout': 'Logout',
      'settings': 'Settings',
      'language': 'Language',
    },
    'ar_EG': {
      'hello': 'مرحبا',
      'welcome': 'أهلا @name!',
      'items_count': '@count عناصر في السلة',
      'login': 'تسجيل الدخول',
      'logout': 'تسجيل الخروج',
      'settings': 'الإعدادات',
      'language': 'اللغة',
    },
    'fr_FR': {
      'hello': 'Bonjour',
      'welcome': 'Bienvenue, @name!',
      'items_count': '@count articles dans le panier',
      'login': 'Connexion',
      'logout': 'Déconnexion',
      'settings': 'Paramètres',
      'language': 'Langue',
    },
  };
}
```

### 19.2 Setup

```dart
GetMaterialApp(
  translations: AppTranslations(),
  locale: const Locale('en', 'US'), // Default locale
  fallbackLocale: const Locale('en', 'US'), // Fallback
  home: const HomePage(),
)
```

### 19.3 Using Translations

```dart
// Simple translation
Text('hello'.tr) // "Hello" or "مرحبا"

// With parameters
Text('welcome'.trParams({'name': 'Ahmed'}))
// "Welcome, Ahmed!" or "أهلا Ahmed!"

Text('items_count'.trParams({'count': '5'}))
// "5 items in cart" or "5 عناصر في السلة"

// Change locale dynamically
ElevatedButton(
  onPressed: () {
    Get.updateLocale(const Locale('ar', 'EG'));
  },
  child: Text('language'.tr),
),
```

---

## Chapter 20: GetX Theme Management

```dart
// Define themes
final lightTheme = ThemeData.light().copyWith(
  primaryColor: Colors.blue,
  colorScheme: const ColorScheme.light(primary: Colors.blue),
);

final darkTheme = ThemeData.dark().copyWith(
  primaryColor: Colors.teal,
  colorScheme: const ColorScheme.dark(primary: Colors.teal),
);

// In GetMaterialApp
GetMaterialApp(
  theme: lightTheme,
  darkTheme: darkTheme,
  themeMode: ThemeMode.system,
)

// Toggle theme
Get.changeThemeMode(ThemeMode.dark);
Get.changeThemeMode(ThemeMode.light);

// Toggle between light and dark
Get.changeTheme(
  Get.isDarkMode ? lightTheme : darkTheme,
);

// Check current mode
if (Get.isDarkMode) {
  print('Dark mode is active');
}
```

---

## Chapter 21: GetConnect — HTTP Client

```dart
class UserProvider extends GetConnect {
  @override
  void onInit() {
    // Set base URL
    httpClient.baseUrl = 'https://api.example.com';

    // Set default headers
    httpClient.defaultContentType = 'application/json';

    // Request modifier (add auth token)
    httpClient.addRequestModifier<dynamic>((request) {
      request.headers['Authorization'] = 'Bearer ${AuthService.token}';
      return request;
    });

    // Response modifier (log responses)
    httpClient.addResponseModifier((request, response) {
      print('Status: ${response.statusCode}');
      return response;
    });

    // Authentication interceptor
    httpClient.addAuthenticator<dynamic>((request) async {
      final token = await refreshToken();
      request.headers['Authorization'] = 'Bearer $token';
      return request;
    });

    // Max authenticator retries
    httpClient.maxAuthRetries = 3;

    // Timeout
    httpClient.timeout = const Duration(seconds: 30);

    super.onInit();
  }

  // GET
  Future<List<User>> getUsers() async {
    final response = await get('/users');
    if (response.status.hasError) {
      throw Exception('Failed to fetch users');
    }
    return (response.body as List)
        .map((json) => User.fromJson(json))
        .toList();
  }

  // GET with query parameters
  Future<List<User>> searchUsers(String query) async {
    final response = await get('/users', query: {'search': query});
    return (response.body as List)
        .map((json) => User.fromJson(json))
        .toList();
  }

  // POST
  Future<User> createUser(User user) async {
    final response = await post('/users', user.toJson());
    if (response.status.hasError) {
      throw Exception('Failed to create user');
    }
    return User.fromJson(response.body);
  }

  // PUT
  Future<User> updateUser(int id, User user) async {
    final response = await put('/users/$id', user.toJson());
    return User.fromJson(response.body);
  }

  // DELETE
  Future<void> deleteUser(int id) async {
    final response = await delete('/users/$id');
    if (response.status.hasError) {
      throw Exception('Failed to delete user');
    }
  }

  // GraphQL
  Future<Response> queryGraphQL() async {
    final response = await query('''
      query {
        users {
          id
          name
          email
        }
      }
    ''');
    return response;
  }

  // WebSocket
  GetSocket userSocket() {
    return socket('wss://api.example.com/ws/users');
  }
}
```

---

## Chapter 22: GetxService — Persistent Services

Services that persist for the app's entire lifetime:

```dart
class StorageService extends GetxService {
  late SharedPreferences _prefs;

  Future<StorageService> init() async {
    _prefs = await SharedPreferences.getInstance();
    return this;
  }

  String? getString(String key) => _prefs.getString(key);
  Future<bool> setString(String key, String value) =>
      _prefs.setString(key, value);
  bool? getBool(String key) => _prefs.getBool(key);
  Future<bool> setBool(String key, bool value) =>
      _prefs.setBool(key, value);
}

// Initialize in main
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Get.putAsync(() => StorageService().init());
  runApp(const MyApp());
}

// Use anywhere
final storage = Get.find<StorageService>();
storage.setString('token', 'abc123');
```

---

## Chapter 23: GetX Utility Extensions

```dart
// Context-free utilities

// 23.1 Platform checks
GetPlatform.isAndroid
GetPlatform.isIOS
GetPlatform.isWeb
GetPlatform.isMacOS
GetPlatform.isWindows
GetPlatform.isLinux
GetPlatform.isFuchsia

// 23.2 Screen utilities
Get.height          // Screen height
Get.width           // Screen width
Get.context          // Current BuildContext
Get.overlayContext   // Overlay context (for snackbar, etc.)

// 23.3 Validation extensions
'test@email.com'.isEmail       // true
'https://google.com'.isURL     // true
'12345'.isNum                  // true
'+1234567890'.isPhoneNumber    // true
'abc123'.isAlphabetOnly        // false
'hello'.isLengthGreaterThan(3) // true

// 23.4 String utilities
'hello world'.capitalize       // 'Hello world'
'hello world'.capitalizeFirst  // 'Hello world'
'camelCase'.snakeCase           // 'camel_case'
'snake_case'.camelCase          // 'snakeCase'

// 23.5 Num extensions
1.5.isLowerThan(2)   // true
2.5.isGreaterThan(2) // true
2.isEqual(2)         // true
```

---

## Chapter 24: Complete GetX App Architecture

```dart
// ============================================
// CONTROLLER
// ============================================
class TodoController extends GetxController {
  final TodoRepository _repository;

  TodoController(this._repository);

  var todos = <Todo>[].obs;
  var isLoading = false.obs;
  var filter = 'all'.obs;

  List<Todo> get filteredTodos {
    switch (filter.value) {
      case 'active':
        return todos.where((t) => !t.completed).toList();
      case 'completed':
        return todos.where((t) => t.completed).toList();
      default:
        return todos;
    }
  }

  @override
  void onInit() {
    super.onInit();
    fetchTodos();
  }

  Future<void> fetchTodos() async {
    isLoading.value = true;
    try {
      todos.value = await _repository.getAllTodos();
    } catch (e) {
      Get.snackbar('Error', e.toString());
    } finally {
      isLoading.value = false;
    }
  }

  Future<void> addTodo(String title) async {
    final todo = Todo(id: DateTime.now().millisecondsSinceEpoch, title: title);
    await _repository.addTodo(todo);
    todos.add(todo);
  }

  Future<void> toggleTodo(int id) async {
    final index = todos.indexWhere((t) => t.id == id);
    if (index != -1) {
      todos[index] = todos[index].copyWith(
        completed: !todos[index].completed,
      );
      await _repository.updateTodo(todos[index]);
      todos.refresh(); // Force UI update for list item change
    }
  }

  Future<void> deleteTodo(int id) async {
    await _repository.deleteTodo(id);
    todos.removeWhere((t) => t.id == id);
  }
}

// ============================================
// BINDING
// ============================================
class TodoBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut<TodoRepository>(() => TodoRepositoryImpl());
    Get.lazyPut(() => TodoController(Get.find()));
  }
}

// ============================================
// PAGE
// ============================================
class TodoPage extends GetView<TodoController> {
  // GetView<T> auto-finds Get.find<T>() as `controller`
  const TodoPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Todos'),
        actions: [
          Obx(() => DropdownButton<String>(
            value: controller.filter.value,
            items: ['all', 'active', 'completed']
                .map((f) => DropdownMenuItem(value: f, child: Text(f)))
                .toList(),
            onChanged: (val) => controller.filter.value = val!,
          )),
        ],
      ),
      body: Obx(() {
        if (controller.isLoading.value) {
          return const Center(child: CircularProgressIndicator());
        }
        final items = controller.filteredTodos;
        return ListView.builder(
          itemCount: items.length,
          itemBuilder: (_, index) {
            final todo = items[index];
            return Dismissible(
              key: Key('${todo.id}'),
              onDismissed: (_) => controller.deleteTodo(todo.id),
              child: ListTile(
                title: Text(
                  todo.title,
                  style: TextStyle(
                    decoration: todo.completed
                        ? TextDecoration.lineThrough
                        : null,
                  ),
                ),
                trailing: Checkbox(
                  value: todo.completed,
                  onChanged: (_) => controller.toggleTodo(todo.id),
                ),
              ),
            );
          },
        );
      }),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showAddDialog(),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _showAddDialog() {
    final textController = TextEditingController();
    Get.dialog(
      AlertDialog(
        title: const Text('New Todo'),
        content: TextField(
          controller: textController,
          autofocus: true,
          decoration: const InputDecoration(hintText: 'Enter todo title'),
        ),
        actions: [
          TextButton(onPressed: () => Get.back(), child: const Text('Cancel')),
          TextButton(
            onPressed: () {
              if (textController.text.isNotEmpty) {
                controller.addTodo(textController.text);
                Get.back();
              }
            },
            child: const Text('Add'),
          ),
        ],
      ),
    );
  }
}
```

---

# PART 3: RxDart — Reactive Extensions for Dart

---

## Chapter 25: Understanding Reactive Programming & Streams

### 25.1 What are Streams?

Streams are sequences of asynchronous events. Think of them as a pipe that data flows through over time.

```
Regular value:    5           (one value, one time)
Future:           ----5       (one value, after delay)
Stream:           --1--2--3-- (multiple values, over time)
```

### 25.2 Dart's Built-in Streams

```dart
// Creating a stream from an iterable
Stream<int> numberStream = Stream.fromIterable([1, 2, 3, 4, 5]);

// Creating a periodic stream
Stream<int> timerStream = Stream.periodic(
  const Duration(seconds: 1),
  (count) => count, // 0, 1, 2, 3...
);

// Async generator stream
Stream<int> countDown(int from) async* {
  for (int i = from; i >= 0; i--) {
    await Future.delayed(const Duration(seconds: 1));
    yield i;
  }
}

// Listening to a stream
final subscription = numberStream.listen(
  (data) => print('Data: $data'),       // onData
  onError: (error) => print('Error: $error'),  // onError
  onDone: () => print('Stream done'),          // onDone
  cancelOnError: false,                        // Keep listening after errors
);

// Cancel subscription (important for cleanup!)
await subscription.cancel();
```

### 25.3 StreamController

```dart
// Single-subscription (one listener only)
final controller = StreamController<int>();

controller.sink.add(1);
controller.sink.add(2);
controller.sink.add(3);

controller.stream.listen((data) => print(data)); // 1, 2, 3

await controller.close();

// Broadcast (multiple listeners allowed)
final broadcastController = StreamController<int>.broadcast();

broadcastController.stream.listen((data) => print('Listener 1: $data'));
broadcastController.stream.listen((data) => print('Listener 2: $data'));

broadcastController.add(1); // Both listeners receive 1

await broadcastController.close();
```

### 25.4 What RxDart Adds

RxDart extends Dart's built-in Stream API with:

1. **Subjects** — Enhanced StreamControllers
2. **Operators** — Powerful stream transformation methods
3. **Combiners** — Merge, combine, zip streams

```yaml
dependencies:
  rxdart: ^0.28.0
```

---

## Chapter 26: Subjects — Enhanced StreamControllers

### 26.1 PublishSubject

Like a regular `StreamController.broadcast()` — only emits events added AFTER a listener subscribes.

```dart
import 'package:rxdart/rxdart.dart';

final subject = PublishSubject<int>();

// Listener 1 subscribes
subject.stream.listen((data) => print('L1: $data'));

subject.add(1); // L1: 1
subject.add(2); // L1: 2

// Listener 2 subscribes LATER
subject.stream.listen((data) => print('L2: $data'));

subject.add(3); // L1: 3, L2: 3 (L2 missed 1 and 2!)

await subject.close();
```

**Use case:** Event buses, button clicks — when you only care about future events.

### 26.2 BehaviorSubject

Caches the **last emitted value** and replays it to new listeners.

```dart
final subject = BehaviorSubject<int>();

subject.add(1);
subject.add(2);
subject.add(3);

// Listener subscribes AFTER values were added
subject.stream.listen((data) => print('L1: $data'));
// Immediately prints: L1: 3 (the last value!)

subject.add(4); // L1: 4

// Access current value synchronously
print(subject.value); // 4

// Check if has value
print(subject.hasValue); // true

// Create with initial/seed value
final seeded = BehaviorSubject<String>.seeded('initial');
print(seeded.value); // 'initial'

await subject.close();
await seeded.close();
```

**Use case:** State management — always need the current state (user auth status, theme, current data).

### 26.3 ReplaySubject

Caches a specified number of items and replays ALL of them to new listeners.

```dart
// Cache last 3 items
final subject = ReplaySubject<int>(maxSize: 3);

subject.add(1);
subject.add(2);
subject.add(3);
subject.add(4);
subject.add(5);

// New listener gets the last 3 values replayed
subject.stream.listen((data) => print('L1: $data'));
// L1: 3
// L1: 4
// L1: 5

// Access all cached values
print(subject.values); // [3, 4, 5]

// Without maxSize — replays ALL values ever emitted
final unlimitedReplay = ReplaySubject<int>();
unlimitedReplay.add(1);
unlimitedReplay.add(2);
unlimitedReplay.add(3);
// New listener gets: 1, 2, 3

await subject.close();
await unlimitedReplay.close();
```

**Use case:** Chat messages, event logs — need history of events.

### 26.4 Subject Comparison

| Feature | PublishSubject | BehaviorSubject | ReplaySubject |
|---------|--------------|----------------|---------------|
| Replays on subscribe | No | Last value | N values |
| Sync value access | No | `.value` | `.values` |
| Needs seed value | No | Optional | No |
| Memory usage | Lowest | Low | Higher |
| Use case | Events | State | History |

---

## Chapter 27: Transformation Operators

### 27.1 map — Transform Each Event

```dart
final source = Stream.fromIterable([1, 2, 3, 4, 5]);

source.map((value) => value * 10).listen(print);
// 10, 20, 30, 40, 50

// Real-world: Convert raw JSON to models
apiStream
    .map((json) => User.fromJson(json))
    .listen((user) => updateUI(user));
```

### 27.2 where — Filter Events

```dart
final source = Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

source.where((value) => value.isEven).listen(print);
// 2, 4, 6, 8, 10

// Real-world: Only process successful responses
responseStream
    .where((response) => response.statusCode == 200)
    .map((response) => response.body)
    .listen((data) => processData(data));
```

### 27.3 distinct — Remove Consecutive Duplicates

```dart
final source = Stream.fromIterable([1, 1, 2, 2, 3, 1, 1]);

source.distinct().listen(print);
// 1, 2, 3, 1 (consecutive duplicates removed)

// With custom equality
userStream
    .distinct((prev, next) => prev.id == next.id)
    .listen((user) => updateUI(user));
```

### 27.4 scan — Accumulate Values (like reduce but emits each step)

```dart
final source = Stream.fromIterable([1, 2, 3, 4, 5]);

source.scan<int>(0, (accumulated, value, index) => accumulated + value)
    .listen(print);
// 1, 3, 6, 10, 15 (running total)

// Real-world: Running sum of cart prices
priceStream
    .scan<double>(0, (total, price, _) => total + price)
    .listen((total) => updateCartTotal(total));
```

### 27.5 expand — One-to-Many Transformation

```dart
final source = Stream.fromIterable([1, 2, 3]);

source.expand((value) => [value, value * 10]).listen(print);
// 1, 10, 2, 20, 3, 30
```

### 27.6 buffer — Collect Events into Lists

```dart
// Buffer by count
final source = Stream.fromIterable([1, 2, 3, 4, 5, 6]);

source.bufferCount(3).listen(print);
// [1, 2, 3], [4, 5, 6]

// Buffer by time
final timedSource = Stream.periodic(
  const Duration(milliseconds: 200),
  (i) => i,
).take(10);

timedSource
    .bufferTime(const Duration(seconds: 1))
    .listen(print);
// [0, 1, 2, 3, 4], [5, 6, 7, 8, 9] (approx)

// Buffer with overlap
source.bufferCount(3, 1).listen(print);
// [1, 2, 3], [2, 3, 4], [3, 4, 5], [4, 5, 6]
```

### 27.7 window — Like Buffer, but Returns Streams

```dart
source.windowCount(3).listen((windowStream) {
  windowStream.listen((value) => print('Window item: $value'));
});
```

---

## Chapter 28: Timing Operators

### 28.1 debounceTime — Wait for Silence

Waits until a specified duration has passed with NO new events, then emits the last event.

```dart
// Perfect for search-as-you-type
final searchSubject = PublishSubject<String>();

searchSubject
    .debounceTime(const Duration(milliseconds: 500))
    .listen((query) {
      print('Searching for: $query');
      performSearch(query);
    });

// User types: H, He, Hel, Hell, Hello
// Only "Hello" triggers the search (after 500ms pause)
searchSubject.add('H');
searchSubject.add('He');
searchSubject.add('Hel');
searchSubject.add('Hell');
searchSubject.add('Hello');
// → Only prints: "Searching for: Hello"
```

### 28.2 throttleTime — Rate Limiter

Emits the first event, then ignores events for the specified duration.

```dart
// Prevent button spam
final buttonClickSubject = PublishSubject<void>();

buttonClickSubject
    .throttleTime(const Duration(seconds: 2))
    .listen((_) {
      print('Button action executed');
      submitForm();
    });

// Rapid clicks at 0ms, 100ms, 200ms, 1000ms, 2500ms
// Only executes at 0ms and 2500ms
```

### 28.3 Debounce vs Throttle Visualization

```
Events:     --A--B--C--------D--E--------
Debounce:   -----------------C--------E--   (waits for silence)
Throttle:   --A--------------D-----------   (takes first, blocks rest)
```

### 28.4 delay — Delay All Events

```dart
source
    .delay(const Duration(seconds: 1))
    .listen(print);
// Every event arrives 1 second late
```

### 28.5 sampleTime — Sample at Intervals

```dart
// GPS updates arrive rapidly, but we only need one per second
gpsStream
    .sampleTime(const Duration(seconds: 1))
    .listen((position) => updateMap(position));
```

### 28.6 timeout — Error on Inactivity

```dart
source
    .timeout(const Duration(seconds: 5))
    .listen(
      (data) => print(data),
      onError: (e) => print('Timed out! No data for 5 seconds'),
    );
```

---

## Chapter 29: Combination Operators

### 29.1 combineLatest — Combine Latest Values

When ANY source emits, combine the latest value from EACH source.

```dart
final firstName = BehaviorSubject.seeded('John');
final lastName = BehaviorSubject.seeded('Doe');
final age = BehaviorSubject.seeded(25);

Rx.combineLatest3<String, String, int, String>(
  firstName.stream,
  lastName.stream,
  age.stream,
  (first, last, age) => '$first $last, age $age',
).listen(print);
// "John Doe, age 25"

firstName.add('Jane');
// "Jane Doe, age 25" (combined with latest from others)

age.add(30);
// "Jane Doe, age 30"

// Generic version for any number of streams
Rx.combineLatestList([
  firstNameStream,
  lastNameStream,
  ageStream,
]).listen((values) {
  print('Values: $values'); // [currentFirst, currentLast, currentAge]
});
```

**Use case:** Form validation — combine all field streams to determine if form is valid.

```dart
// Form validation example
final email = BehaviorSubject<String>.seeded('');
final password = BehaviorSubject<String>.seeded('');
final confirmPassword = BehaviorSubject<String>.seeded('');

final isFormValid = Rx.combineLatest3<String, String, String, bool>(
  email.stream,
  password.stream,
  confirmPassword.stream,
  (email, password, confirm) {
    return email.contains('@') &&
           password.length >= 8 &&
           password == confirm;
  },
);

isFormValid.listen((valid) {
  submitButton.enabled = valid;
});
```

### 29.2 merge — Interleave Multiple Streams

Combines multiple streams into one. Events are emitted in the order they arrive.

```dart
final stream1 = Stream.fromIterable([1, 2, 3]);
final stream2 = Stream.fromIterable([10, 20, 30]);

Rx.merge([stream1, stream2]).listen(print);
// 1, 10, 2, 20, 3, 30 (interleaved)

// Real-world: Merge notifications from multiple sources
final chatNotifications = chatStream.map((msg) => 'Chat: ${msg.text}');
final emailNotifications = emailStream.map((email) => 'Email: ${email.subject}');
final pushNotifications = pushStream.map((push) => 'Push: ${push.title}');

Rx.merge([chatNotifications, emailNotifications, pushNotifications])
    .listen((notification) => showNotification(notification));
```

### 29.3 zip — Pair Events by Position

Waits for ALL streams to emit, then combines their emissions by index.

```dart
final names = Stream.fromIterable(['Alice', 'Bob', 'Charlie']);
final ages = Stream.fromIterable([25, 30, 35]);
final cities = Stream.fromIterable(['NYC', 'LA', 'Chicago']);

Rx.zip3<String, int, String, String>(
  names,
  ages,
  cities,
  (name, age, city) => '$name ($age) from $city',
).listen(print);
// "Alice (25) from NYC"
// "Bob (30) from LA"
// "Charlie (35) from Chicago"
```

### 29.4 concat — Sequential Streams

Play streams one after another.

```dart
final first = Stream.fromIterable([1, 2, 3]);
final second = Stream.fromIterable([4, 5, 6]);
final third = Stream.fromIterable([7, 8, 9]);

Rx.concat([first, second, third]).listen(print);
// 1, 2, 3, 4, 5, 6, 7, 8, 9 (in order)

// Real-world: Load cached data first, then fresh data
final cachedData = loadFromCache();
final freshData = fetchFromApi();
Rx.concat([cachedData, freshData]).listen((data) => updateUI(data));
```

### 29.5 forkJoin — Wait for All to Complete

Waits until ALL streams complete, then emits the LAST value from each.

```dart
Rx.forkJoin([
  fetchUserProfile(),      // Stream that completes with user profile
  fetchUserPosts(),        // Stream that completes with user posts
  fetchUserFollowers(),    // Stream that completes with followers
]).listen((results) {
  final profile = results[0];
  final posts = results[1];
  final followers = results[2];
  displayAll(profile, posts, followers);
});
```

### 29.6 race — First Wins

Only takes events from the FIRST stream to emit.

```dart
Rx.race([
  fetchFromServer1(), // Whichever responds first
  fetchFromServer2(), // wins
  fetchFromServer3(),
]).listen((data) => useData(data));
```

---

## Chapter 30: Flattening Operators

### 30.1 switchMap — Cancel Previous, Use Latest

When a new event arrives, cancel the previous inner stream and switch to a new one.

```dart
// MOST IMPORTANT operator for Flutter
final searchQuery = PublishSubject<String>();

searchQuery
    .debounceTime(const Duration(milliseconds: 300))
    .switchMap((query) {
      // If user types again while this is still loading,
      // the previous API call's results are IGNORED
      return Stream.fromFuture(apiSearch(query));
    })
    .listen((results) => updateSearchResults(results));

// User types "Flu" → API call 1 starts
// User types "Flutter" → API call 1 is CANCELLED, API call 2 starts
// Only results from "Flutter" search are used
```

### 30.2 flatMap (mergeMap) — Process All Concurrently

Subscribes to ALL inner streams simultaneously.

```dart
final userIds = Stream.fromIterable([1, 2, 3, 4, 5]);

userIds
    .flatMap((id) => Stream.fromFuture(fetchUser(id)))
    .listen((user) => print('Got user: ${user.name}'));
// All 5 API calls run concurrently
```

### 30.3 concatMap — Process One at a Time, In Order

```dart
final userIds = Stream.fromIterable([1, 2, 3]);

userIds
    .concatMap((id) => Stream.fromFuture(fetchUser(id)))
    .listen((user) => print('Got user: ${user.name}'));
// Fetches user 1, THEN user 2, THEN user 3 (sequentially)
```

### 30.4 exhaustMap — Ignore New While Processing

```dart
final buttonClicks = PublishSubject<void>();

buttonClicks
    .exhaustMap((_) => Stream.fromFuture(submitForm()))
    .listen((_) => showSuccess());
// If user clicks while form is submitting, click is IGNORED
// No duplicate submissions!
```

### 30.5 Flattening Operators Comparison

```
Events:     --A-----B-----C---
switchMap:  --[a1 a2]X [b1 b2]X [c1 c2 c3]   (cancels previous)
flatMap:    --[a1 a2 a3] [b1 b2 b3] [c1 c2 c3]  (all concurrent)
concatMap:  --[a1 a2 a3] then [b1 b2 b3] then [c1 c2 c3]  (sequential)
exhaustMap: --[a1 a2 a3]  ___B_ignored___  [c1 c2 c3]  (ignores during)
```

---

## Chapter 31: Error Handling in RxDart

### 31.1 onErrorReturn — Replace Error with Value

```dart
source
    .onErrorReturn(-1) // If error occurs, emit -1 and continue
    .listen(print);
```

### 31.2 onErrorReturnWith — Dynamic Error Replacement

```dart
source
    .onErrorReturnWith((error, stackTrace) {
      if (error is NotFoundException) return defaultUser;
      if (error is TimeoutException) return cachedUser;
      return unknownUser;
    })
    .listen(print);
```

### 31.3 onErrorResume — Switch to Another Stream

```dart
// If API fails, switch to local data
apiStream
    .onErrorResumeNext(localDatabaseStream)
    .listen((data) => updateUI(data));

// With dynamic stream based on error
apiStream
    .onErrorResume((error, stackTrace) {
      if (error is NetworkException) {
        return loadFromCache();
      }
      return Stream.error(error); // Re-throw unknown errors
    })
    .listen((data) => updateUI(data));
```

### 31.4 retry — Automatic Retry

```dart
// Retry up to 3 times on error
apiStream
    .retry(3)
    .listen(print);

// Retry with condition
apiStream
    .retryWhen((errors) =>
      errors.delay(const Duration(seconds: 2)) // Wait 2 seconds between retries
    )
    .listen(print);

// Exponential backoff retry
apiStream
    .retryWhen((errors) =>
      errors.switchMap((error) {
        retryCount++;
        if (retryCount > 3) return Stream.error(error);
        final delay = Duration(seconds: pow(2, retryCount).toInt());
        return Rx.timer(null, delay);
      })
    )
    .listen(print);
```

### 31.5 handleError

```dart
source
    .handleError(
      (error) => logError(error),
      test: (error) => error is NetworkException, // Only handle specific errors
    )
    .listen(print);
```

---

## Chapter 32: RxDart with BLoC Pattern

### 32.1 Classic RxDart BLoC

```dart
class LoginBloc {
  // Inputs (Sinks)
  final _emailController = BehaviorSubject<String>.seeded('');
  final _passwordController = BehaviorSubject<String>.seeded('');
  final _submitController = PublishSubject<void>();

  // Input sinks
  Sink<String> get emailChanged => _emailController.sink;
  Sink<String> get passwordChanged => _passwordController.sink;
  Sink<void> get submitPressed => _submitController.sink;

  // Outputs (Streams)
  Stream<String?> get emailError => _emailController.stream
      .map((email) {
        if (email.isEmpty) return null; // No error when empty
        if (!email.contains('@')) return 'Invalid email format';
        return null;
      })
      .distinct();

  Stream<String?> get passwordError => _passwordController.stream
      .map((password) {
        if (password.isEmpty) return null;
        if (password.length < 8) return 'Must be at least 8 characters';
        if (!password.contains(RegExp(r'[A-Z]'))) {
          return 'Must contain an uppercase letter';
        }
        return null;
      })
      .distinct();

  Stream<bool> get isFormValid => Rx.combineLatest2(
        _emailController.stream,
        _passwordController.stream,
        (String email, String password) {
          return email.contains('@') &&
                 password.length >= 8 &&
                 password.contains(RegExp(r'[A-Z]'));
        },
      ).distinct();

  Stream<LoginState> get loginState => _submitController.stream
      .withLatestFrom2(
        _emailController.stream,
        _passwordController.stream,
        (_, String email, String password) => LoginCredentials(email, password),
      )
      .switchMap((credentials) {
        return Stream.fromFuture(_authService.login(
          credentials.email,
          credentials.password,
        ))
        .map<LoginState>((_) => LoginSuccess())
        .startWith(LoginLoading())
        .onErrorReturn(LoginError('Login failed'));
      });

  final AuthService _authService;
  LoginBloc(this._authService);

  void dispose() {
    _emailController.close();
    _passwordController.close();
    _submitController.close();
  }
}
```

### 32.2 Using the BLoC in a Widget

```dart
class LoginPage extends StatefulWidget {
  const LoginPage({super.key});

  @override
  State<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  late final LoginBloc _bloc;

  @override
  void initState() {
    super.initState();
    _bloc = LoginBloc(AuthService());
  }

  @override
  void dispose() {
    _bloc.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Login')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            // Email Field
            TextField(
              onChanged: (value) => _bloc.emailChanged.add(value),
              decoration: const InputDecoration(labelText: 'Email'),
            ),
            StreamBuilder<String?>(
              stream: _bloc.emailError,
              builder: (context, snapshot) {
                if (snapshot.data != null) {
                  return Text(
                    snapshot.data!,
                    style: const TextStyle(color: Colors.red, fontSize: 12),
                  );
                }
                return const SizedBox.shrink();
              },
            ),

            const SizedBox(height: 16),

            // Password Field
            TextField(
              onChanged: (value) => _bloc.passwordChanged.add(value),
              obscureText: true,
              decoration: const InputDecoration(labelText: 'Password'),
            ),
            StreamBuilder<String?>(
              stream: _bloc.passwordError,
              builder: (context, snapshot) {
                if (snapshot.data != null) {
                  return Text(
                    snapshot.data!,
                    style: const TextStyle(color: Colors.red, fontSize: 12),
                  );
                }
                return const SizedBox.shrink();
              },
            ),

            const SizedBox(height: 24),

            // Submit Button
            StreamBuilder<bool>(
              stream: _bloc.isFormValid,
              initialData: false,
              builder: (context, snapshot) {
                return ElevatedButton(
                  onPressed: snapshot.data == true
                      ? () => _bloc.submitPressed.add(null)
                      : null,
                  child: const Text('Login'),
                );
              },
            ),

            // Login State
            StreamBuilder<LoginState>(
              stream: _bloc.loginState,
              builder: (context, snapshot) {
                if (snapshot.data is LoginLoading) {
                  return const CircularProgressIndicator();
                }
                if (snapshot.data is LoginError) {
                  return Text(
                    (snapshot.data as LoginError).message,
                    style: const TextStyle(color: Colors.red),
                  );
                }
                if (snapshot.data is LoginSuccess) {
                  WidgetsBinding.instance.addPostFrameCallback((_) {
                    Navigator.pushReplacementNamed(context, '/home');
                  });
                }
                return const SizedBox.shrink();
              },
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Chapter 33: RxDart Advanced Patterns

### 33.1 Pagination Stream

```dart
class PaginatedListBloc {
  final _nextPageController = PublishSubject<void>();
  final _refreshController = PublishSubject<void>();
  final _items = BehaviorSubject<List<Item>>.seeded([]);
  final _isLoading = BehaviorSubject<bool>.seeded(false);
  final _currentPage = BehaviorSubject<int>.seeded(1);
  final ApiService _api;

  PaginatedListBloc(this._api) {
    // Load next page
    _nextPageController.stream
        .where((_) => !_isLoading.value) // Don't load if already loading
        .switchMap((_) {
          _isLoading.add(true);
          return Stream.fromFuture(_api.getItems(page: _currentPage.value))
              .doOnData((_) {
                _currentPage.add(_currentPage.value + 1);
              })
              .onErrorReturn([]);
        })
        .listen((newItems) {
          _items.add([..._items.value, ...newItems]); // Append
          _isLoading.add(false);
        });

    // Refresh — reset and load first page
    _refreshController.stream
        .switchMap((_) {
          _currentPage.add(1);
          _isLoading.add(true);
          return Stream.fromFuture(_api.getItems(page: 1))
              .onErrorReturn([]);
        })
        .listen((items) {
          _items.add(items); // Replace
          _currentPage.add(2);
          _isLoading.add(false);
        });

    // Initial load
    _nextPageController.add(null);
  }

  // Public API
  Sink<void> get loadNextPage => _nextPageController.sink;
  Sink<void> get refresh => _refreshController.sink;
  Stream<List<Item>> get items => _items.stream;
  Stream<bool> get isLoading => _isLoading.stream;

  void dispose() {
    _nextPageController.close();
    _refreshController.close();
    _items.close();
    _isLoading.close();
    _currentPage.close();
  }
}
```

### 33.2 Real-Time Search with Caching

```dart
class SearchBloc {
  final _searchQuery = BehaviorSubject<String>.seeded('');
  final _cache = <String, List<SearchResult>>{};
  final SearchApi _api;

  SearchBloc(this._api);

  Sink<String> get query => _searchQuery.sink;

  Stream<SearchState> get searchResults => _searchQuery.stream
      .distinct() // Ignore same query
      .debounceTime(const Duration(milliseconds: 400))
      .switchMap((query) {
        if (query.isEmpty) {
          return Stream.value(SearchState.empty());
        }

        // Check cache
        if (_cache.containsKey(query)) {
          return Stream.value(SearchState.success(_cache[query]!));
        }

        // Fetch from API
        return Stream.fromFuture(_api.search(query))
            .map((results) {
              _cache[query] = results; // Cache results
              return SearchState.success(results);
            })
            .startWith(SearchState.loading())
            .onErrorReturn(SearchState.error('Search failed'));
      });

  void dispose() {
    _searchQuery.close();
  }
}

class SearchState {
  final bool isLoading;
  final List<SearchResult>? results;
  final String? error;

  SearchState._({this.isLoading = false, this.results, this.error});

  factory SearchState.empty() => SearchState._(results: []);
  factory SearchState.loading() => SearchState._(isLoading: true);
  factory SearchState.success(List<SearchResult> results) =>
      SearchState._(results: results);
  factory SearchState.error(String msg) => SearchState._(error: msg);
}
```

### 33.3 Combining Multiple API Calls with Loading States

```dart
class DashboardBloc {
  final BehaviorSubject<DashboardState> _state =
      BehaviorSubject.seeded(DashboardState.loading());

  DashboardBloc(ApiService api) {
    // Run 3 API calls in parallel, combine results
    Rx.combineLatest3(
      Stream.fromFuture(api.getUserProfile())
          .map<AsyncResult<UserProfile>>(
            (data) => AsyncResult.success(data),
          )
          .startWith(AsyncResult.loading())
          .onErrorReturn(AsyncResult.error('Profile failed')),

      Stream.fromFuture(api.getRecentOrders())
          .map<AsyncResult<List<Order>>>(
            (data) => AsyncResult.success(data),
          )
          .startWith(AsyncResult.loading())
          .onErrorReturn(AsyncResult.error('Orders failed')),

      Stream.fromFuture(api.getNotifications())
          .map<AsyncResult<List<Notification>>>(
            (data) => AsyncResult.success(data),
          )
          .startWith(AsyncResult.loading())
          .onErrorReturn(AsyncResult.error('Notifications failed')),

      (profileResult, ordersResult, notificationsResult) {
        // Check if all loaded
        if (profileResult.isLoading ||
            ordersResult.isLoading ||
            notificationsResult.isLoading) {
          return DashboardState.loading();
        }

        return DashboardState.loaded(
          profile: profileResult.data,
          orders: ordersResult.data ?? [],
          notifications: notificationsResult.data ?? [],
          errors: [
            if (profileResult.error != null) profileResult.error!,
            if (ordersResult.error != null) ordersResult.error!,
            if (notificationsResult.error != null) notificationsResult.error!,
          ],
        );
      },
    ).listen(_state.add);
  }

  Stream<DashboardState> get state => _state.stream;

  void dispose() {
    _state.close();
  }
}
```

### 33.4 WebSocket with Auto-Reconnect

```dart
class WebSocketBloc {
  final _messages = BehaviorSubject<List<ChatMessage>>.seeded([]);
  final _sendController = PublishSubject<String>();
  final _connectionState = BehaviorSubject<ConnectionState>.seeded(
    ConnectionState.disconnected,
  );

  WebSocketBloc(String url) {
    // Auto-reconnecting WebSocket stream
    _createWebSocketStream(url)
        .retryWhen((errors) => errors.switchMap((error) {
              _connectionState.add(ConnectionState.reconnecting);
              return Rx.timer(null, const Duration(seconds: 3));
            }))
        .listen(
          (message) {
            _connectionState.add(ConnectionState.connected);
            final newMessage = ChatMessage.fromJson(json.decode(message));
            _messages.add([..._messages.value, newMessage]);
          },
          onError: (e) {
            _connectionState.add(ConnectionState.error);
          },
        );
  }

  Stream<String> _createWebSocketStream(String url) {
    return Stream.fromFuture(WebSocket.connect(url))
        .switchMap((ws) {
          // Send messages through the socket
          _sendController.stream.listen((msg) => ws.add(msg));
          return ws.map((data) => data.toString());
        });
  }

  Stream<List<ChatMessage>> get messages => _messages.stream;
  Stream<ConnectionState> get connection => _connectionState.stream;
  Sink<String> get sendMessage => _sendController.sink;

  void dispose() {
    _messages.close();
    _sendController.close();
    _connectionState.close();
  }
}
```

---

## Chapter 34: RxDart Operator Quick Reference

### Creation Operators
| Operator | Description |
|----------|-------------|
| `Rx.timer(value, duration)` | Emit value after delay |
| `Rx.defer(() => stream)` | Create stream lazily per subscriber |
| `Rx.range(start, count)` | Emit range of integers |
| `Rx.repeat(count, (i) => stream)` | Repeat a stream N times |
| `Rx.fromCallable(() => future)` | Convert a function to stream |
| `Stream.value(x)` | Single value stream |
| `Stream.error(e)` | Single error stream |
| `Stream.empty()` | Empty stream (completes immediately) |

### Transformation Operators
| Operator | Description |
|----------|-------------|
| `.map()` | Transform each element |
| `.where()` | Filter elements |
| `.distinct()` | Skip consecutive duplicates |
| `.scan()` | Accumulate values over time |
| `.expand()` | One-to-many transform |
| `.bufferCount()` | Collect N items into lists |
| `.bufferTime()` | Collect items by time window |
| `.cast<T>()` | Cast stream type |
| `.mapTo(value)` | Replace every event with same value |
| `.startWith(value)` | Prepend a value before stream |
| `.endWith(value)` | Append a value after stream completes |
| `.pairwise()` | Emit previous and current as pair |
| `.groupBy()` | Split into sub-streams by key |

### Timing Operators
| Operator | Description |
|----------|-------------|
| `.debounceTime()` | Wait for silence, emit last |
| `.throttleTime()` | Emit first, ignore for duration |
| `.delay()` | Delay all emissions |
| `.sampleTime()` | Sample latest at intervals |
| `.timeout()` | Error after inactivity |
| `.interval()` | Minimum time between emissions |

### Combination Operators
| Operator | Description |
|----------|-------------|
| `Rx.combineLatest` | Combine latest from each stream |
| `Rx.merge` | Interleave multiple streams |
| `Rx.zip` | Pair by index position |
| `Rx.concat` | Sequential streams |
| `Rx.forkJoin` | Wait for all to complete |
| `Rx.race` | Only use first stream to emit |
| `.withLatestFrom` | Combine with latest from another |
| `.startWith(value)` | Emit value before stream starts |

### Flattening Operators
| Operator | Description |
|----------|-------------|
| `.switchMap()` | Cancel previous, use latest inner |
| `.flatMap()` | All inner streams concurrent |
| `.concatMap()` | Inner streams one at a time |
| `.exhaustMap()` | Ignore new while processing |

### Error Handling
| Operator | Description |
|----------|-------------|
| `.onErrorReturn()` | Replace error with value |
| `.onErrorReturnWith()` | Dynamic error replacement |
| `.onErrorResume()` | Switch to fallback stream |
| `.retry()` | Retry N times |
| `.retryWhen()` | Retry with custom logic |
| `.handleError()` | Handle specific errors |

### Utility Operators
| Operator | Description |
|----------|-------------|
| `.doOnData()` | Side effect on each emission |
| `.doOnError()` | Side effect on error |
| `.doOnDone()` | Side effect on completion |
| `.doOnListen()` | Side effect when listener subscribes |
| `.doOnCancel()` | Side effect when listener cancels |
| `.take(n)` | Take only first N items |
| `.takeUntil(stream)` | Take until other stream emits |
| `.takeWhile()` | Take while condition is true |
| `.skip(n)` | Skip first N items |
| `.skipUntil(stream)` | Skip until other stream emits |
| `.skipWhile()` | Skip while condition is true |

---

## Chapter 35: GetIt + GetX + RxDart — Combined Architecture

```dart
// ============================================
// SERVICE LAYER (with GetIt)
// ============================================
abstract class ProductService {
  Stream<List<Product>> watchProducts();
  Future<void> addProduct(Product product);
  Future<void> deleteProduct(String id);
}

class ProductServiceImpl implements ProductService {
  final _productsSubject = BehaviorSubject<List<Product>>.seeded([]);
  final ApiClient _apiClient;

  ProductServiceImpl(this._apiClient);

  @override
  Stream<List<Product>> watchProducts() => _productsSubject.stream;

  @override
  Future<void> addProduct(Product product) async {
    await _apiClient.post('/products', product.toJson());
    final current = _productsSubject.value;
    _productsSubject.add([...current, product]);
  }

  @override
  Future<void> deleteProduct(String id) async {
    await _apiClient.delete('/products/$id');
    final current = _productsSubject.value;
    _productsSubject.add(current.where((p) => p.id != id).toList());
  }
}

// ============================================
// INJECTION (with GetIt)
// ============================================
final sl = GetIt.instance;

void setupDependencies() {
  sl.registerLazySingleton<ApiClient>(() => ApiClient());
  sl.registerLazySingleton<ProductService>(
    () => ProductServiceImpl(sl<ApiClient>()),
  );
}

// ============================================
// CONTROLLER (with GetX + RxDart)
// ============================================
class ProductController extends GetxController {
  final ProductService _productService = sl<ProductService>();

  // RxDart subject for search
  final _searchQuery = BehaviorSubject<String>.seeded('');

  var products = <Product>[].obs;
  var filteredProducts = <Product>[].obs;
  var isLoading = false.obs;

  late final StreamSubscription _productsSub;
  late final StreamSubscription _searchSub;

  @override
  void onInit() {
    super.onInit();

    // Listen to product stream (RxDart BehaviorSubject)
    _productsSub = _productService.watchProducts().listen((items) {
      products.assignAll(items);
    });

    // Reactive search with debounce (RxDart operator)
    _searchSub = _searchQuery.stream
        .debounceTime(const Duration(milliseconds: 300))
        .switchMap((query) {
          if (query.isEmpty) {
            return _productService.watchProducts();
          }
          return _productService.watchProducts().map(
            (items) => items
                .where((p) =>
                    p.name.toLowerCase().contains(query.toLowerCase()))
                .toList(),
          );
        })
        .listen((items) {
          filteredProducts.assignAll(items);
        });
  }

  void search(String query) {
    _searchQuery.add(query);
  }

  Future<void> addProduct(Product product) async {
    isLoading.value = true;
    try {
      await _productService.addProduct(product);
      Get.snackbar('Success', 'Product added!');
    } catch (e) {
      Get.snackbar('Error', e.toString());
    } finally {
      isLoading.value = false;
    }
  }

  @override
  void onClose() {
    _productsSub.cancel();
    _searchSub.cancel();
    _searchQuery.close();
    super.onClose();
  }
}

// ============================================
// UI (with GetX)
// ============================================
class ProductsPage extends GetView<ProductController> {
  const ProductsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Products'),
        bottom: PreferredSize(
          preferredSize: const Size.fromHeight(50),
          child: Padding(
            padding: const EdgeInsets.all(8.0),
            child: TextField(
              onChanged: controller.search,
              decoration: const InputDecoration(
                hintText: 'Search products...',
                prefixIcon: Icon(Icons.search),
                filled: true,
                fillColor: Colors.white,
                border: OutlineInputBorder(),
              ),
            ),
          ),
        ),
      ),
      body: Obx(() {
        if (controller.isLoading.value) {
          return const Center(child: CircularProgressIndicator());
        }
        return ListView.builder(
          itemCount: controller.filteredProducts.length,
          itemBuilder: (_, index) {
            final product = controller.filteredProducts[index];
            return ListTile(
              title: Text(product.name),
              subtitle: Text('\$${product.price}'),
              trailing: IconButton(
                icon: const Icon(Icons.delete),
                onPressed: () =>
                    controller._productService.deleteProduct(product.id),
              ),
            );
          },
        );
      }),
    );
  }
}
```

---

## Quick Decision Guide

| Need | Use |
|------|-----|
| Dependency Injection in clean architecture | **GetIt** |
| Quick state management + navigation | **GetX** |
| Complex async data flows | **RxDart** |
| Form validation with multiple fields | **RxDart** `combineLatest` |
| Search-as-you-type | **RxDart** `debounceTime` + `switchMap` |
| Simple counter / toggle state | **GetX** `Obx` + `.obs` |
| Test-friendly architecture | **GetIt** with interfaces |
| Combining all three | GetIt for DI → GetX for UI → RxDart for streams |

---

*End of Guide — Happy Coding!*
