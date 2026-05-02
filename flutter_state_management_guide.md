# Flutter State Management — The Complete Study Guide

> **Goal:** Master every major state management approach in Flutter, from built-in solutions to the most popular packages. Each section explains the **concept → architecture → full code → when to use it**.

---

## Table of Contents

1. [What Is State Management?](#1-what-is-state-management)
2. [setState (Built-in)](#2-setstate-built-in)
3. [InheritedWidget & InheritedModel (Built-in)](#3-inheritedwidget--inheritedmodel-built-in)
4. [ValueNotifier & ChangeNotifier (Built-in)](#4-valuenotifier--changenotifier-built-in)
5. [Provider](#5-provider)
6. [Riverpod](#6-riverpod)
7. [BLoC / Cubit (flutter_bloc)](#7-bloc--cubit-flutter_bloc)
8. [GetX](#8-getx)
9. [MobX](#9-mobx)
10. [Redux](#10-redux)
11. [Signals (signals_flutter)](#11-signals-signals_flutter)
12. [GetIt + Injectable (Service Locator)](#12-getit--injectable-service-locator)
13. [Comparison Matrix](#13-comparison-matrix)
14. [Practice Projects](#14-practice-projects)

---

## 1. What Is State Management?

State is **any data that can change over time** and affects what the UI displays. There are two categories:

- **Ephemeral (Local) State** — lives in a single widget (e.g., a tab index, a text field value, an animation progress). Use `setState`.
- **App (Shared) State** — shared across multiple widgets or screens (e.g., user authentication, cart items, theme). Use a state management solution.

### Why do we need it?

In Flutter, widgets are **immutable**. When state changes, Flutter **rebuilds** the widget tree. Without proper management:

- Data gets lost on rebuilds.
- Passing data through constructors ("prop drilling") becomes unmanageable.
- Business logic mixes with UI code.
- Testing becomes difficult.

### The Core Problems Every Solution Solves

| Problem | Description |
|---|---|
| **Data flow** | How does data travel from source to widget? |
| **Reactivity** | How does the UI know when to rebuild? |
| **Separation of concerns** | How do we keep business logic out of widgets? |
| **Testability** | Can we test logic without running the app? |
| **Scalability** | Does it still work in a 100-screen app? |

---

## 2. setState (Built-in)

### Concept

`setState` is the simplest mechanism. It tells a `StatefulWidget` to rebuild. You change a variable, then call `setState(() {})`, and Flutter redraws that widget.

### Architecture

```
┌─────────────────────────┐
│   StatefulWidget         │
│  ┌───────────────────┐  │
│  │   State Object     │  │
│  │  - variables       │  │
│  │  - setState()      │  │
│  │  - build()         │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

### Full Code Example — Counter App

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: CounterPage(),
    );
  }
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _counter = 0;

  void _increment() {
    setState(() {
      _counter++;
    });
  }

  void _decrement() {
    setState(() {
      if (_counter > 0) _counter--;
    });
  }

  void _reset() {
    setState(() {
      _counter = 0;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('setState Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text('Current Count:', style: TextStyle(fontSize: 20)),
            Text(
              '$_counter',
              style: const TextStyle(fontSize: 60, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(onPressed: _decrement, child: const Icon(Icons.remove)),
                const SizedBox(width: 16),
                ElevatedButton(onPressed: _reset, child: const Text('Reset')),
                const SizedBox(width: 16),
                ElevatedButton(onPressed: _increment, child: const Icon(Icons.add)),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

### Full Code Example — Todo List with setState

```dart
class Todo {
  String title;
  bool isDone;
  Todo({required this.title, this.isDone = false});
}

class TodoPage extends StatefulWidget {
  const TodoPage({super.key});

  @override
  State<TodoPage> createState() => _TodoPageState();
}

class _TodoPageState extends State<TodoPage> {
  final List<Todo> _todos = [];
  final TextEditingController _controller = TextEditingController();

  void _addTodo() {
    if (_controller.text.trim().isEmpty) return;
    setState(() {
      _todos.add(Todo(title: _controller.text.trim()));
      _controller.clear();
    });
  }

  void _toggleTodo(int index) {
    setState(() {
      _todos[index].isDone = !_todos[index].isDone;
    });
  }

  void _removeTodo(int index) {
    setState(() {
      _todos.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    final pending = _todos.where((t) => !t.isDone).length;
    return Scaffold(
      appBar: AppBar(title: Text('Todos ($pending pending)')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _controller,
                    decoration: const InputDecoration(hintText: 'Add a todo...'),
                    onSubmitted: (_) => _addTodo(),
                  ),
                ),
                IconButton(onPressed: _addTodo, icon: const Icon(Icons.add)),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: _todos.length,
              itemBuilder: (context, index) {
                final todo = _todos[index];
                return ListTile(
                  leading: Checkbox(
                    value: todo.isDone,
                    onChanged: (_) => _toggleTodo(index),
                  ),
                  title: Text(
                    todo.title,
                    style: TextStyle(
                      decoration: todo.isDone ? TextDecoration.lineThrough : null,
                    ),
                  ),
                  trailing: IconButton(
                    icon: const Icon(Icons.delete),
                    onPressed: () => _removeTodo(index),
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

### When to Use setState

- ✅ Simple, local state in a single widget
- ✅ Form inputs, animations, tab selection
- ❌ State shared across multiple widgets
- ❌ Complex apps with many screens

### Key Rules

1. Never call `setState` after `dispose()` — check `mounted` first.
2. Keep the mutation **inside** the callback.
3. Don't use it for app-level state — it causes prop drilling.

---

## 3. InheritedWidget & InheritedModel (Built-in)

### Concept

`InheritedWidget` is Flutter's built-in mechanism for passing data **down** the widget tree without constructor chains. Every state management package (Provider, Riverpod, BLoC) is built on top of this concept.

### Architecture

```
       InheritedWidget (holds data)
            │
    ┌───────┼───────┐
    │       │       │
  Child   Child   Child  ← all can access data via context
```

### Full Code Example

```dart
// Step 1: Create the InheritedWidget
class CounterInherited extends InheritedWidget {
  final int counter;
  final VoidCallback increment;
  final VoidCallback decrement;

  const CounterInherited({
    super.key,
    required this.counter,
    required this.increment,
    required this.decrement,
    required super.child,
  });

  // Convenience method to access from any descendant
  static CounterInherited of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<CounterInherited>()!;
  }

  @override
  bool updateShouldNotify(CounterInherited oldWidget) {
    return counter != oldWidget.counter; // Only rebuild if counter changed
  }
}

// Step 2: Wrap the tree with a StatefulWidget that manages state
class CounterProvider extends StatefulWidget {
  final Widget child;
  const CounterProvider({super.key, required this.child});

  @override
  State<CounterProvider> createState() => _CounterProviderState();
}

class _CounterProviderState extends State<CounterProvider> {
  int _counter = 0;

  void _increment() => setState(() => _counter++);
  void _decrement() => setState(() => _counter--);

  @override
  Widget build(BuildContext context) {
    return CounterInherited(
      counter: _counter,
      increment: _increment,
      decrement: _decrement,
      child: widget.child,
    );
  }
}

// Step 3: Use it anywhere in the tree
class DisplayWidget extends StatelessWidget {
  const DisplayWidget({super.key});

  @override
  Widget build(BuildContext context) {
    final state = CounterInherited.of(context);
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text('Count: ${state.counter}', style: const TextStyle(fontSize: 40)),
        Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(onPressed: state.decrement, child: const Text('-')),
            const SizedBox(width: 16),
            ElevatedButton(onPressed: state.increment, child: const Text('+')),
          ],
        ),
      ],
    );
  }
}

// Step 4: Wire it up
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: CounterProvider(
        child: const Scaffold(
          body: Center(child: DisplayWidget()),
        ),
      ),
    );
  }
}
```

### InheritedModel — Granular Rebuilds

`InheritedModel` extends `InheritedWidget` by letting you specify **which aspect** of the data you depend on:

```dart
class UserModel extends InheritedModel<String> {
  final String name;
  final int age;
  final String email;

  const UserModel({
    super.key,
    required this.name,
    required this.age,
    required this.email,
    required super.child,
  });

  static UserModel of(BuildContext context, {String? aspect}) {
    return InheritedModel.inheritFrom<UserModel>(context, aspect: aspect)!;
  }

  @override
  bool updateShouldNotify(UserModel oldWidget) {
    return name != oldWidget.name || age != oldWidget.age || email != oldWidget.email;
  }

  @override
  bool updateShouldNotifyDependent(UserModel oldWidget, Set<String> dependencies) {
    if (dependencies.contains('name') && name != oldWidget.name) return true;
    if (dependencies.contains('age') && age != oldWidget.age) return true;
    if (dependencies.contains('email') && email != oldWidget.email) return true;
    return false;
  }
}

// This widget ONLY rebuilds when 'name' changes
class NameDisplay extends StatelessWidget {
  const NameDisplay({super.key});

  @override
  Widget build(BuildContext context) {
    final user = UserModel.of(context, aspect: 'name');
    return Text('Name: ${user.name}');
  }
}
```

### When to Use

- ✅ Understanding how Flutter state management works under the hood
- ✅ Building your own state management solution
- ❌ Day-to-day app development (too much boilerplate — use Provider instead)

---

## 4. ValueNotifier & ChangeNotifier (Built-in)

### Concept

These are Flutter's built-in **observable** classes. They notify listeners when values change. `ValueListenableBuilder` and `AnimatedBuilder`/`ListenableBuilder` rebuild only the widgets that listen.

### ValueNotifier — Single Value

```dart
class ValueNotifierExample extends StatefulWidget {
  const ValueNotifierExample({super.key});

  @override
  State<ValueNotifierExample> createState() => _ValueNotifierExampleState();
}

class _ValueNotifierExampleState extends State<ValueNotifierExample> {
  // Holds a single value and notifies listeners on change
  final ValueNotifier<int> _counter = ValueNotifier<int>(0);
  final ValueNotifier<bool> _isDarkMode = ValueNotifier<bool>(false);

  @override
  void dispose() {
    _counter.dispose();
    _isDarkMode.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          // ONLY this builder rebuilds when _counter changes
          ValueListenableBuilder<int>(
            valueListenable: _counter,
            builder: (context, value, child) {
              return Text('Count: $value', style: const TextStyle(fontSize: 40));
            },
          ),
          const SizedBox(height: 20),
          // ONLY this builder rebuilds when _isDarkMode changes
          ValueListenableBuilder<bool>(
            valueListenable: _isDarkMode,
            builder: (context, isDark, child) {
              return Switch(
                value: isDark,
                onChanged: (val) => _isDarkMode.value = val,
              );
            },
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _counter.value++,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### ChangeNotifier — Complex Objects

```dart
// Step 1: Create a ChangeNotifier class
class CartNotifier extends ChangeNotifier {
  final List<String> _items = [];

  List<String> get items => List.unmodifiable(_items);
  int get count => _items.length;
  bool get isEmpty => _items.isEmpty;

  void addItem(String item) {
    _items.add(item);
    notifyListeners(); // This triggers rebuilds
  }

  void removeItem(String item) {
    _items.remove(item);
    notifyListeners();
  }

  void clear() {
    _items.clear();
    notifyListeners();
  }
}

// Step 2: Use with ListenableBuilder (Flutter 3.10+)
class CartPage extends StatefulWidget {
  const CartPage({super.key});

  @override
  State<CartPage> createState() => _CartPageState();
}

class _CartPageState extends State<CartPage> {
  final CartNotifier _cart = CartNotifier();

  @override
  void dispose() {
    _cart.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Cart'),
        actions: [
          ListenableBuilder(
            listenable: _cart,
            builder: (context, child) {
              return Badge(
                label: Text('${_cart.count}'),
                child: const Icon(Icons.shopping_cart),
              );
            },
          ),
        ],
      ),
      body: Column(
        children: [
          // Buttons to add items
          Wrap(
            spacing: 8,
            children: ['Apple', 'Banana', 'Orange', 'Mango'].map((fruit) {
              return ElevatedButton(
                onPressed: () => _cart.addItem(fruit),
                child: Text('Add $fruit'),
              );
            }).toList(),
          ),
          const Divider(),
          // Cart list — only this rebuilds
          Expanded(
            child: ListenableBuilder(
              listenable: _cart,
              builder: (context, child) {
                if (_cart.isEmpty) {
                  return const Center(child: Text('Cart is empty'));
                }
                return ListView.builder(
                  itemCount: _cart.count,
                  itemBuilder: (context, index) {
                    return ListTile(
                      title: Text(_cart.items[index]),
                      trailing: IconButton(
                        icon: const Icon(Icons.delete),
                        onPressed: () => _cart.removeItem(_cart.items[index]),
                      ),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

### When to Use

- ✅ Simple reactivity without external packages
- ✅ `ValueNotifier` for single-value streams (counters, toggles, form fields)
- ✅ `ChangeNotifier` for complex objects (carts, user profiles)
- ❌ Dependency injection or scoped state across the tree

---

## 5. Provider

### Concept

Provider is a **wrapper around InheritedWidget** created by Remi Rousselet (who also created Riverpod). It makes InheritedWidget easy to use and is officially recommended by the Flutter team.

### Setup

```yaml
# pubspec.yaml
dependencies:
  provider: ^6.1.2
```

### Architecture

```
MultiProvider
  ├── ChangeNotifierProvider<AuthNotifier>
  ├── ChangeNotifierProvider<CartNotifier>
  └── Provider<ApiService>
       │
       └── MaterialApp
            └── Widget Tree
                 ├── context.watch<AuthNotifier>()   ← rebuilds on change
                 ├── context.read<AuthNotifier>()    ← reads once, no rebuild
                 └── context.select<CartNotifier, int>((c) => c.count)  ← granular
```

### Core Provider Types

| Type | Purpose |
|---|---|
| `Provider<T>` | Exposes a read-only value |
| `ChangeNotifierProvider<T>` | Exposes a ChangeNotifier and auto-disposes it |
| `FutureProvider<T>` | Exposes a value from a Future |
| `StreamProvider<T>` | Exposes a value from a Stream |
| `ProxyProvider<T, R>` | Creates a value that depends on another provider |
| `MultiProvider` | Nests multiple providers cleanly |

### Full Code Example — Authentication Flow

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

// ─── Models ───
class User {
  final String id;
  final String name;
  final String email;
  User({required this.id, required this.name, required this.email});
}

// ─── Auth Notifier ───
class AuthNotifier extends ChangeNotifier {
  User? _user;
  bool _isLoading = false;
  String? _error;

  User? get user => _user;
  bool get isLoading => _isLoading;
  bool get isLoggedIn => _user != null;
  String? get error => _error;

  Future<void> login(String email, String password) async {
    _isLoading = true;
    _error = null;
    notifyListeners();

    try {
      // Simulate API call
      await Future.delayed(const Duration(seconds: 2));

      if (email == 'test@test.com' && password == '123456') {
        _user = User(id: '1', name: 'John Doe', email: email);
      } else {
        _error = 'Invalid credentials';
      }
    } catch (e) {
      _error = e.toString();
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }

  void logout() {
    _user = null;
    notifyListeners();
  }
}

// ─── Theme Notifier ───
class ThemeNotifier extends ChangeNotifier {
  ThemeMode _mode = ThemeMode.light;

  ThemeMode get mode => _mode;
  bool get isDark => _mode == ThemeMode.dark;

  void toggle() {
    _mode = _mode == ThemeMode.light ? ThemeMode.dark : ThemeMode.light;
    notifyListeners();
  }
}

// ─── App Setup ───
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthNotifier()),
        ChangeNotifierProvider(create: (_) => ThemeNotifier()),
        // ProxyProvider depends on AuthNotifier
        ProxyProvider<AuthNotifier, String>(
          update: (_, auth, __) =>
              auth.isLoggedIn ? 'Welcome, ${auth.user!.name}' : 'Please log in',
        ),
      ],
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      themeMode: context.watch<ThemeNotifier>().mode,
      theme: ThemeData.light(useMaterial3: true),
      darkTheme: ThemeData.dark(useMaterial3: true),
      home: context.watch<AuthNotifier>().isLoggedIn
          ? const HomePage()
          : const LoginPage(),
    );
  }
}

// ─── Login Page ───
class LoginPage extends StatefulWidget {
  const LoginPage({super.key});

  @override
  State<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final _emailController = TextEditingController(text: 'test@test.com');
  final _passwordController = TextEditingController(text: '123456');

  @override
  Widget build(BuildContext context) {
    final auth = context.watch<AuthNotifier>();

    return Scaffold(
      appBar: AppBar(title: const Text('Login')),
      body: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: _emailController,
              decoration: const InputDecoration(labelText: 'Email'),
            ),
            const SizedBox(height: 16),
            TextField(
              controller: _passwordController,
              obscureText: true,
              decoration: const InputDecoration(labelText: 'Password'),
            ),
            const SizedBox(height: 16),
            if (auth.error != null)
              Text(auth.error!, style: const TextStyle(color: Colors.red)),
            const SizedBox(height: 16),
            SizedBox(
              width: double.infinity,
              child: ElevatedButton(
                onPressed: auth.isLoading
                    ? null
                    : () => auth.login(
                          _emailController.text,
                          _passwordController.text,
                        ),
                child: auth.isLoading
                    ? const CircularProgressIndicator()
                    : const Text('Login'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// ─── Home Page ───
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    // context.read → does NOT rebuild when AuthNotifier changes (for callbacks)
    // context.watch → DOES rebuild when AuthNotifier changes (for display)
    // context.select → ONLY rebuilds when the selected value changes

    final welcomeMessage = context.watch<String>(); // From ProxyProvider
    final userName = context.select<AuthNotifier, String>(
      (auth) => auth.user?.name ?? '',
    );

    return Scaffold(
      appBar: AppBar(
        title: Text('Hello, $userName'),
        actions: [
          IconButton(
            icon: Icon(context.watch<ThemeNotifier>().isDark
                ? Icons.light_mode
                : Icons.dark_mode),
            onPressed: () => context.read<ThemeNotifier>().toggle(),
          ),
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () => context.read<AuthNotifier>().logout(),
          ),
        ],
      ),
      body: Center(child: Text(welcomeMessage, style: const TextStyle(fontSize: 24))),
    );
  }
}
```

### Key Methods Cheat Sheet

```dart
// IN build() — rebuilds when value changes
final auth = context.watch<AuthNotifier>();

// IN callbacks (onPressed, etc.) — reads once, no rebuild
context.read<AuthNotifier>().logout();

// Granular — only rebuilds when THIS specific value changes
final count = context.select<CartNotifier, int>((cart) => cart.count);

// Consumer widget — alternative to context.watch
Consumer<AuthNotifier>(
  builder: (context, auth, child) {
    return Text(auth.user?.name ?? 'Guest');
  },
)

// Selector widget — alternative to context.select
Selector<CartNotifier, int>(
  selector: (_, cart) => cart.count,
  builder: (context, count, child) {
    return Text('Items: $count');
  },
)
```

### When to Use Provider

- ✅ Small to medium apps
- ✅ Teams familiar with ChangeNotifier
- ✅ Quick prototypes
- ❌ Very large apps with complex dependency graphs (use Riverpod)
- ❌ Need compile-time safety for providers (use Riverpod)

---

## 6. Riverpod

### Concept

Riverpod is the **evolution of Provider** by the same author. It fixes Provider's limitations: no `BuildContext` needed, compile-time safety, better testing, auto-dispose, and truly independent providers.

### Setup

```yaml
# pubspec.yaml
dependencies:
  flutter_riverpod: ^2.5.1
  riverpod_annotation: ^2.3.5

dev_dependencies:
  riverpod_generator: ^2.4.0
  build_runner: ^2.4.8
```

### Architecture

```
ProviderScope  (root — holds all provider state)
  │
  └── MaterialApp
       └── ConsumerWidget / Consumer / ref.watch
            │
            ├── ref.watch(provider)   ← rebuilds on change
            ├── ref.read(provider)    ← reads once
            └── ref.listen(provider)  ← side effects
```

### All Provider Types in Riverpod

| Provider Type | Returns | Use Case |
|---|---|---|
| `Provider` | Constant value | Config, services, computed values |
| `StateProvider` | Simple mutable value | Counters, toggles, dropdowns |
| `StateNotifierProvider` | StateNotifier | Complex logic with immutable state |
| `NotifierProvider` (v2) | Notifier | Modern replacement for StateNotifier |
| `AsyncNotifierProvider` (v2) | AsyncNotifier | Async operations with Notifier |
| `FutureProvider` | Future result | One-shot async data (API call) |
| `StreamProvider` | Stream result | Real-time data (WebSocket, Firestore) |
| `ChangeNotifierProvider` | ChangeNotifier | Migration from Provider package |

### Full Code Example — Complete App with Multiple Providers

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// ═══════════════════════════════════════════════
// MODELS
// ═══════════════════════════════════════════════
class Product {
  final String id;
  final String name;
  final double price;
  final String category;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.category,
  });
}

class CartItem {
  final Product product;
  final int quantity;

  const CartItem({required this.product, this.quantity = 1});

  CartItem copyWith({int? quantity}) {
    return CartItem(product: product, quantity: quantity ?? this.quantity);
  }
}

// ═══════════════════════════════════════════════
// PROVIDERS
// ═══════════════════════════════════════════════

// 1. Simple Provider — constant/computed value
final appTitleProvider = Provider<String>((ref) {
  return 'Riverpod Shop';
});

// 2. StateProvider — simple mutable state
final selectedCategoryProvider = StateProvider<String>((ref) => 'All');
final searchQueryProvider = StateProvider<String>((ref) => '');

// 3. FutureProvider — async data fetch
final productsProvider = FutureProvider<List<Product>>((ref) async {
  // Simulate API call
  await Future.delayed(const Duration(seconds: 1));
  return const [
    Product(id: '1', name: 'Flutter Book', price: 29.99, category: 'Books'),
    Product(id: '2', name: 'Dart T-Shirt', price: 19.99, category: 'Clothing'),
    Product(id: '3', name: 'Widget Mug', price: 12.99, category: 'Accessories'),
    Product(id: '4', name: 'State Sticker', price: 4.99, category: 'Accessories'),
    Product(id: '5', name: 'Provider Hat', price: 24.99, category: 'Clothing'),
    Product(id: '6', name: 'BLoC Notebook', price: 14.99, category: 'Books'),
  ];
});

// 4. Derived/Computed Provider — depends on other providers
final filteredProductsProvider = Provider<AsyncValue<List<Product>>>((ref) {
  final productsAsync = ref.watch(productsProvider);
  final category = ref.watch(selectedCategoryProvider);
  final query = ref.watch(searchQueryProvider).toLowerCase();

  return productsAsync.whenData((products) {
    return products.where((p) {
      final matchesCategory = category == 'All' || p.category == category;
      final matchesSearch = p.name.toLowerCase().contains(query);
      return matchesCategory && matchesSearch;
    }).toList();
  });
});

final categoriesProvider = Provider<AsyncValue<List<String>>>((ref) {
  return ref.watch(productsProvider).whenData((products) {
    final cats = products.map((p) => p.category).toSet().toList()..sort();
    return ['All', ...cats];
  });
});

// 5. StateNotifierProvider — complex mutable state
class CartNotifier extends StateNotifier<List<CartItem>> {
  CartNotifier() : super([]);

  void addProduct(Product product) {
    final index = state.indexWhere((item) => item.product.id == product.id);
    if (index >= 0) {
      // Already in cart — increase quantity
      state = [
        for (int i = 0; i < state.length; i++)
          if (i == index)
            state[i].copyWith(quantity: state[i].quantity + 1)
          else
            state[i],
      ];
    } else {
      state = [...state, CartItem(product: product)];
    }
  }

  void removeProduct(String productId) {
    state = state.where((item) => item.product.id != productId).toList();
  }

  void updateQuantity(String productId, int quantity) {
    if (quantity <= 0) {
      removeProduct(productId);
      return;
    }
    state = [
      for (final item in state)
        if (item.product.id == productId)
          item.copyWith(quantity: quantity)
        else
          item,
    ];
  }

  void clear() => state = [];
}

final cartProvider = StateNotifierProvider<CartNotifier, List<CartItem>>((ref) {
  return CartNotifier();
});

// Derived providers from cart
final cartTotalProvider = Provider<double>((ref) {
  final cart = ref.watch(cartProvider);
  return cart.fold(0, (sum, item) => sum + (item.product.price * item.quantity));
});

final cartCountProvider = Provider<int>((ref) {
  final cart = ref.watch(cartProvider);
  return cart.fold(0, (sum, item) => sum + item.quantity);
});

// ═══════════════════════════════════════════════
// APP
// ═══════════════════════════════════════════════
void main() {
  runApp(
    const ProviderScope( // Required: wraps the entire app
      child: MyApp(),
    ),
  );
}

class MyApp extends ConsumerWidget { // ConsumerWidget instead of StatelessWidget
  const MyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final title = ref.watch(appTitleProvider);

    return MaterialApp(
      title: title,
      theme: ThemeData(useMaterial3: true, colorSchemeSeed: Colors.indigo),
      home: const ShopPage(),
    );
  }
}

// ═══════════════════════════════════════════════
// SHOP PAGE
// ═══════════════════════════════════════════════
class ShopPage extends ConsumerWidget {
  const ShopPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final filteredProducts = ref.watch(filteredProductsProvider);
    final cartCount = ref.watch(cartCountProvider);
    final categories = ref.watch(categoriesProvider);
    final selectedCategory = ref.watch(selectedCategoryProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Shop'),
        actions: [
          Badge(
            label: Text('$cartCount'),
            isLabelVisible: cartCount > 0,
            child: IconButton(
              icon: const Icon(Icons.shopping_cart),
              onPressed: () => Navigator.push(
                context,
                MaterialPageRoute(builder: (_) => const CartPage()),
              ),
            ),
          ),
        ],
      ),
      body: Column(
        children: [
          // Search bar
          Padding(
            padding: const EdgeInsets.all(16),
            child: TextField(
              decoration: const InputDecoration(
                hintText: 'Search products...',
                prefixIcon: Icon(Icons.search),
                border: OutlineInputBorder(),
              ),
              onChanged: (value) {
                ref.read(searchQueryProvider.notifier).state = value;
              },
            ),
          ),
          // Category chips
          categories.when(
            data: (cats) => SizedBox(
              height: 50,
              child: ListView.separated(
                scrollDirection: Axis.horizontal,
                padding: const EdgeInsets.symmetric(horizontal: 16),
                itemCount: cats.length,
                separatorBuilder: (_, __) => const SizedBox(width: 8),
                itemBuilder: (_, index) {
                  final cat = cats[index];
                  return ChoiceChip(
                    label: Text(cat),
                    selected: cat == selectedCategory,
                    onSelected: (_) {
                      ref.read(selectedCategoryProvider.notifier).state = cat;
                    },
                  );
                },
              ),
            ),
            loading: () => const SizedBox.shrink(),
            error: (e, _) => Text('Error: $e'),
          ),
          const SizedBox(height: 8),
          // Product list
          Expanded(
            child: filteredProducts.when(
              data: (products) => products.isEmpty
                  ? const Center(child: Text('No products found'))
                  : ListView.builder(
                      itemCount: products.length,
                      itemBuilder: (_, index) {
                        final product = products[index];
                        return ListTile(
                          title: Text(product.name),
                          subtitle: Text(product.category),
                          trailing: Row(
                            mainAxisSize: MainAxisSize.min,
                            children: [
                              Text('\$${product.price.toStringAsFixed(2)}'),
                              const SizedBox(width: 8),
                              IconButton(
                                icon: const Icon(Icons.add_shopping_cart),
                                onPressed: () {
                                  ref.read(cartProvider.notifier).addProduct(product);
                                  ScaffoldMessenger.of(context).showSnackBar(
                                    SnackBar(content: Text('${product.name} added!')),
                                  );
                                },
                              ),
                            ],
                          ),
                        );
                      },
                    ),
              loading: () => const Center(child: CircularProgressIndicator()),
              error: (error, stack) => Center(child: Text('Error: $error')),
            ),
          ),
        ],
      ),
    );
  }
}

// ═══════════════════════════════════════════════
// CART PAGE
// ═══════════════════════════════════════════════
class CartPage extends ConsumerWidget {
  const CartPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final cart = ref.watch(cartProvider);
    final total = ref.watch(cartTotalProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Cart'),
        actions: [
          if (cart.isNotEmpty)
            IconButton(
              icon: const Icon(Icons.delete_sweep),
              onPressed: () => ref.read(cartProvider.notifier).clear(),
            ),
        ],
      ),
      body: cart.isEmpty
          ? const Center(child: Text('Your cart is empty'))
          : Column(
              children: [
                Expanded(
                  child: ListView.builder(
                    itemCount: cart.length,
                    itemBuilder: (_, index) {
                      final item = cart[index];
                      return ListTile(
                        title: Text(item.product.name),
                        subtitle: Text(
                          '\$${item.product.price.toStringAsFixed(2)} × ${item.quantity}',
                        ),
                        trailing: Row(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            IconButton(
                              icon: const Icon(Icons.remove),
                              onPressed: () => ref
                                  .read(cartProvider.notifier)
                                  .updateQuantity(item.product.id, item.quantity - 1),
                            ),
                            Text('${item.quantity}'),
                            IconButton(
                              icon: const Icon(Icons.add),
                              onPressed: () => ref
                                  .read(cartProvider.notifier)
                                  .updateQuantity(item.product.id, item.quantity + 1),
                            ),
                          ],
                        ),
                      );
                    },
                  ),
                ),
                Container(
                  padding: const EdgeInsets.all(24),
                  child: Row(
                    mainAxisAlignment: MainAxisAlignment.spaceBetween,
                    children: [
                      Text(
                        'Total: \$${total.toStringAsFixed(2)}',
                        style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                      ),
                      ElevatedButton(
                        onPressed: () {},
                        child: const Text('Checkout'),
                      ),
                    ],
                  ),
                ),
              ],
            ),
    );
  }
}
```

### Riverpod v2 Notifier Syntax (Modern Way)

```dart
// Modern Notifier (replaces StateNotifier)
class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0; // initial state

  void increment() => state++;
  void decrement() => state--;
  void reset() => state = 0;
}

final counterProvider = NotifierProvider<CounterNotifier, int>(() {
  return CounterNotifier();
});

// Modern AsyncNotifier (for async state)
class UsersNotifier extends AsyncNotifier<List<User>> {
  @override
  Future<List<User>> build() async {
    // Fetch initial data
    return await fetchUsers();
  }

  Future<void> addUser(User user) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await api.createUser(user);
      return await fetchUsers();
    });
  }
}

final usersProvider = AsyncNotifierProvider<UsersNotifier, List<User>>(() {
  return UsersNotifier();
});
```

### Family and AutoDispose Modifiers

```dart
// Family — parameterized providers
final userProvider = FutureProvider.family<User, String>((ref, userId) async {
  return await api.getUser(userId);
});

// Usage
ref.watch(userProvider('user_123'));

// AutoDispose — automatically disposes when no longer listened to
final searchProvider = FutureProvider.autoDispose.family<List<Product>, String>(
  (ref, query) async {
    // Cancel if disposed before completing
    final cancelToken = CancelToken();
    ref.onDispose(() => cancelToken.cancel());

    // Debounce
    await Future.delayed(const Duration(milliseconds: 300));
    if (ref.isDisposed) throw Exception('Cancelled');

    return await api.search(query, cancelToken: cancelToken);
  },
);
```

### ref Methods Cheat Sheet

```dart
ref.watch(provider)          // Rebuilds widget when value changes
ref.read(provider)           // Reads value once (use in callbacks)
ref.listen(provider, (prev, next) {})  // Side effects (show snackbar, navigate)
ref.invalidate(provider)     // Forces provider to recompute
ref.refresh(provider)        // Invalidate + immediately read new value
ref.exists(provider)         // Check if provider has been initialized
```

### When to Use Riverpod

- ✅ Medium to large apps
- ✅ Apps needing compile-time safety
- ✅ Complex dependency graphs
- ✅ Easy testing (override any provider)
- ✅ Auto-dispose of unused state
- ❌ Very simple apps (overkill)

---

## 7. BLoC / Cubit (flutter_bloc)

### Concept

BLoC (Business Logic Component) enforces a strict **unidirectional data flow**: Events go in, States come out. It separates business logic from UI completely using Streams.

**Cubit** is a simplified version — you call methods instead of adding events.

### Setup

```yaml
dependencies:
  flutter_bloc: ^8.1.5
  equatable: ^2.0.5  # For value equality in states
```

### Architecture

```
┌─── BLoC Architecture ──────────────────────────┐
│                                                  │
│  UI ──Event──→ BLoC ──State──→ UI               │
│                 │                                │
│                 ├── on<Event>((event, emit) {})  │
│                 └── Transforms events to states  │
│                                                  │
└──────────────────────────────────────────────────┘

┌─── Cubit Architecture ─────────────────────────┐
│                                                  │
│  UI ──method()──→ Cubit ──State──→ UI           │
│                    │                             │
│                    └── emit(newState)            │
│                                                  │
└──────────────────────────────────────────────────┘
```

### Full Code Example — Cubit (Simple)

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

// ─── Cubit ───
class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0); // initial state = 0

  void increment() => emit(state + 1);
  void decrement() => emit(state - 1);
  void reset() => emit(0);
}

// ─── UI ───
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => CounterCubit(),
      child: const CounterView(),
    );
  }
}

class CounterView extends StatelessWidget {
  const CounterView({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Cubit Counter')),
      body: Center(
        child: BlocBuilder<CounterCubit, int>(
          builder: (context, count) {
            return Text('$count', style: const TextStyle(fontSize: 60));
          },
        ),
      ),
      floatingActionButton: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            onPressed: () => context.read<CounterCubit>().increment(),
            child: const Icon(Icons.add),
          ),
          const SizedBox(height: 8),
          FloatingActionButton(
            onPressed: () => context.read<CounterCubit>().decrement(),
            child: const Icon(Icons.remove),
          ),
          const SizedBox(height: 8),
          FloatingActionButton(
            onPressed: () => context.read<CounterCubit>().reset(),
            child: const Icon(Icons.refresh),
          ),
        ],
      ),
    );
  }
}
```

### Full Code Example — BLoC (Full Pattern with Events)

```dart
import 'package:equatable/equatable.dart';
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

// ═══════════════════════════════════════════════
// MODELS
// ═══════════════════════════════════════════════
class Todo extends Equatable {
  final String id;
  final String title;
  final bool isCompleted;

  const Todo({required this.id, required this.title, this.isCompleted = false});

  Todo copyWith({String? title, bool? isCompleted}) {
    return Todo(
      id: id,
      title: title ?? this.title,
      isCompleted: isCompleted ?? this.isCompleted,
    );
  }

  @override
  List<Object?> get props => [id, title, isCompleted];
}

// ═══════════════════════════════════════════════
// EVENTS — What can happen
// ═══════════════════════════════════════════════
sealed class TodoEvent extends Equatable {
  const TodoEvent();
  @override
  List<Object?> get props => [];
}

class TodosLoaded extends TodoEvent {}

class TodoAdded extends TodoEvent {
  final String title;
  const TodoAdded(this.title);
  @override
  List<Object?> get props => [title];
}

class TodoToggled extends TodoEvent {
  final String id;
  const TodoToggled(this.id);
  @override
  List<Object?> get props => [id];
}

class TodoDeleted extends TodoEvent {
  final String id;
  const TodoDeleted(this.id);
  @override
  List<Object?> get props => [id];
}

class TodoFilterChanged extends TodoEvent {
  final TodoFilter filter;
  const TodoFilterChanged(this.filter);
  @override
  List<Object?> get props => [filter];
}

enum TodoFilter { all, active, completed }

// ═══════════════════════════════════════════════
// STATES — What the UI can show
// ═══════════════════════════════════════════════
class TodoState extends Equatable {
  final List<Todo> todos;
  final TodoFilter filter;
  final bool isLoading;
  final String? error;

  const TodoState({
    this.todos = const [],
    this.filter = TodoFilter.all,
    this.isLoading = false,
    this.error,
  });

  // Computed property
  List<Todo> get filteredTodos {
    switch (filter) {
      case TodoFilter.active:
        return todos.where((t) => !t.isCompleted).toList();
      case TodoFilter.completed:
        return todos.where((t) => t.isCompleted).toList();
      case TodoFilter.all:
        return todos;
    }
  }

  int get activeCount => todos.where((t) => !t.isCompleted).length;

  TodoState copyWith({
    List<Todo>? todos,
    TodoFilter? filter,
    bool? isLoading,
    String? error,
  }) {
    return TodoState(
      todos: todos ?? this.todos,
      filter: filter ?? this.filter,
      isLoading: isLoading ?? this.isLoading,
      error: error,
    );
  }

  @override
  List<Object?> get props => [todos, filter, isLoading, error];
}

// ═══════════════════════════════════════════════
// BLOC — The logic
// ═══════════════════════════════════════════════
class TodoBloc extends Bloc<TodoEvent, TodoState> {
  TodoBloc() : super(const TodoState()) {
    on<TodosLoaded>(_onLoaded);
    on<TodoAdded>(_onAdded);
    on<TodoToggled>(_onToggled);
    on<TodoDeleted>(_onDeleted);
    on<TodoFilterChanged>(_onFilterChanged);
  }

  int _nextId = 0;

  Future<void> _onLoaded(TodosLoaded event, Emitter<TodoState> emit) async {
    emit(state.copyWith(isLoading: true));
    try {
      // Simulate API fetch
      await Future.delayed(const Duration(seconds: 1));
      final todos = [
        Todo(id: '${_nextId++}', title: 'Learn BLoC pattern'),
        Todo(id: '${_nextId++}', title: 'Build a real app'),
        Todo(id: '${_nextId++}', title: 'Write tests', isCompleted: true),
      ];
      emit(state.copyWith(todos: todos, isLoading: false));
    } catch (e) {
      emit(state.copyWith(error: e.toString(), isLoading: false));
    }
  }

  void _onAdded(TodoAdded event, Emitter<TodoState> emit) {
    final newTodo = Todo(id: '${_nextId++}', title: event.title);
    emit(state.copyWith(todos: [...state.todos, newTodo]));
  }

  void _onToggled(TodoToggled event, Emitter<TodoState> emit) {
    final updatedTodos = state.todos.map((todo) {
      return todo.id == event.id
          ? todo.copyWith(isCompleted: !todo.isCompleted)
          : todo;
    }).toList();
    emit(state.copyWith(todos: updatedTodos));
  }

  void _onDeleted(TodoDeleted event, Emitter<TodoState> emit) {
    final updatedTodos = state.todos.where((t) => t.id != event.id).toList();
    emit(state.copyWith(todos: updatedTodos));
  }

  void _onFilterChanged(TodoFilterChanged event, Emitter<TodoState> emit) {
    emit(state.copyWith(filter: event.filter));
  }
}

// ═══════════════════════════════════════════════
// UI
// ═══════════════════════════════════════════════
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: BlocProvider(
        create: (_) => TodoBloc()..add(TodosLoaded()), // trigger initial load
        child: const TodoPage(),
      ),
    );
  }
}

class TodoPage extends StatelessWidget {
  const TodoPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: BlocBuilder<TodoBloc, TodoState>(
          buildWhen: (prev, curr) => prev.activeCount != curr.activeCount,
          builder: (_, state) => Text('Todos (${state.activeCount} active)'),
        ),
      ),
      body: Column(
        children: [
          // Filter chips
          BlocBuilder<TodoBloc, TodoState>(
            buildWhen: (prev, curr) => prev.filter != curr.filter,
            builder: (context, state) {
              return Padding(
                padding: const EdgeInsets.all(8),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: TodoFilter.values.map((filter) {
                    return Padding(
                      padding: const EdgeInsets.symmetric(horizontal: 4),
                      child: ChoiceChip(
                        label: Text(filter.name),
                        selected: state.filter == filter,
                        onSelected: (_) {
                          context.read<TodoBloc>().add(TodoFilterChanged(filter));
                        },
                      ),
                    );
                  }).toList(),
                ),
              );
            },
          ),
          // Todo list
          Expanded(
            child: BlocBuilder<TodoBloc, TodoState>(
              builder: (context, state) {
                if (state.isLoading) {
                  return const Center(child: CircularProgressIndicator());
                }
                if (state.error != null) {
                  return Center(child: Text('Error: ${state.error}'));
                }
                final todos = state.filteredTodos;
                if (todos.isEmpty) {
                  return const Center(child: Text('No todos'));
                }
                return ListView.builder(
                  itemCount: todos.length,
                  itemBuilder: (_, index) {
                    final todo = todos[index];
                    return Dismissible(
                      key: ValueKey(todo.id),
                      onDismissed: (_) {
                        context.read<TodoBloc>().add(TodoDeleted(todo.id));
                      },
                      child: CheckboxListTile(
                        value: todo.isCompleted,
                        onChanged: (_) {
                          context.read<TodoBloc>().add(TodoToggled(todo.id));
                        },
                        title: Text(
                          todo.title,
                          style: TextStyle(
                            decoration: todo.isCompleted
                                ? TextDecoration.lineThrough
                                : null,
                          ),
                        ),
                      ),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
      // Add todo FAB
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showAddDialog(context),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _showAddDialog(BuildContext context) {
    final controller = TextEditingController();
    showDialog(
      context: context,
      builder: (dialogContext) {
        return AlertDialog(
          title: const Text('New Todo'),
          content: TextField(
            controller: controller,
            autofocus: true,
            decoration: const InputDecoration(hintText: 'Enter todo title'),
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(dialogContext),
              child: const Text('Cancel'),
            ),
            TextButton(
              onPressed: () {
                if (controller.text.isNotEmpty) {
                  context.read<TodoBloc>().add(TodoAdded(controller.text));
                  Navigator.pop(dialogContext);
                }
              },
              child: const Text('Add'),
            ),
          ],
        );
      },
    );
  }
}
```

### BLoC Widgets Cheat Sheet

```dart
// Provide a BLoC
BlocProvider(
  create: (_) => MyBloc(),
  child: MyWidget(),
)

// Provide multiple BLoCs
MultiBlocProvider(
  providers: [
    BlocProvider(create: (_) => AuthBloc()),
    BlocProvider(create: (_) => CartBloc()),
  ],
  child: MyApp(),
)

// Rebuild UI on state changes
BlocBuilder<MyBloc, MyState>(
  buildWhen: (previous, current) => previous.x != current.x, // optional optimization
  builder: (context, state) => Text('${state.x}'),
)

// Side effects (navigate, show snackbar) — does NOT rebuild UI
BlocListener<MyBloc, MyState>(
  listenWhen: (previous, current) => current.status == Status.error,
  listener: (context, state) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(state.errorMessage!)),
    );
  },
  child: MyWidget(),
)

// Both builder + listener in one
BlocConsumer<MyBloc, MyState>(
  listener: (context, state) { /* side effects */ },
  builder: (context, state) { /* return widget */ },
)

// Read BLoC and dispatch event
context.read<MyBloc>().add(MyEvent());

// Watch BLoC state (rebuilds)
final state = context.watch<MyBloc>().state;

// Select specific field (granular rebuilds)
final name = context.select<MyBloc, String>((bloc) => bloc.state.name);
```

### When to Use BLoC

- ✅ Large enterprise apps with strict architecture
- ✅ Teams that want enforced patterns
- ✅ Complex async workflows (event transformers)
- ✅ Excellent DevTools (time-travel debugging)
- ❌ Simple apps (too much boilerplate)
- ❌ Solo developers who want flexibility

---

## 8. GetX

### Concept

GetX is an all-in-one package: state management + routing + dependency injection + utilities. It prioritizes minimal boilerplate and maximum productivity.

### Setup

```yaml
dependencies:
  get: ^4.6.6
```

### Architecture

GetX has three approaches to reactive state:

```
1. Simple State (.obs)        →  Obx(() => widget)
2. GetxController + GetBuilder → Manual update()
3. GetxController + Obx        → Reactive with controller
```

### Full Code Example

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

// ═══════════════════════════════════════════════
// CONTROLLERS
// ═══════════════════════════════════════════════

// Simple reactive variables with .obs
class CounterController extends GetxController {
  final count = 0.obs;           // RxInt
  final name = 'World'.obs;      // RxString
  final items = <String>[].obs;  // RxList

  void increment() => count.value++;
  void decrement() => count.value--;
  void reset() => count.value = 0;
}

// Full controller with lifecycle
class UserController extends GetxController {
  final isLoading = false.obs;
  final user = Rxn<Map<String, String>>(); // nullable Rx
  final error = ''.obs;

  @override
  void onInit() {
    super.onInit();
    fetchUser();
    // You can also set up workers here
    ever(user, (value) => print('User changed: $value'));
    debounce(error, (value) => print('Error settled: $value'),
        time: const Duration(seconds: 1));
  }

  Future<void> fetchUser() async {
    isLoading.value = true;
    error.value = '';
    try {
      await Future.delayed(const Duration(seconds: 2));
      user.value = {'name': 'Ahmed', 'email': 'ahmed@example.com'};
    } catch (e) {
      error.value = e.toString();
    } finally {
      isLoading.value = false;
    }
  }

  void logout() {
    user.value = null;
  }

  @override
  void onClose() {
    // Clean up resources
    super.onClose();
  }
}

// Non-reactive (manual update) approach
class TodoController extends GetxController {
  final List<String> todos = [];
  final TextEditingController textController = TextEditingController();

  void addTodo() {
    if (textController.text.isNotEmpty) {
      todos.add(textController.text);
      textController.clear();
      update(); // Manually triggers GetBuilder rebuild
    }
  }

  void removeTodo(int index) {
    todos.removeAt(index);
    update(['todo-list']); // Only updates GetBuilder with id 'todo-list'
  }

  @override
  void onClose() {
    textController.dispose();
    super.onClose();
  }
}

// ═══════════════════════════════════════════════
// APP with GetX routing
// ═══════════════════════════════════════════════
void main() {
  runApp(
    GetMaterialApp( // Instead of MaterialApp
      title: 'GetX Demo',
      theme: ThemeData(useMaterial3: true),
      initialRoute: '/',
      getPages: [
        GetPage(name: '/', page: () => const HomePage()),
        GetPage(name: '/counter', page: () => const CounterPage()),
        GetPage(name: '/todos', page: () => const TodoPage()),
        GetPage(name: '/user', page: () => const UserPage()),
      ],
    ),
  );
}

// ═══════════════════════════════════════════════
// PAGES
// ═══════════════════════════════════════════════
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('GetX Examples')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: () => Get.toNamed('/counter'),
              child: const Text('Counter (Reactive)'),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () => Get.toNamed('/todos'),
              child: const Text('Todos (GetBuilder)'),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () => Get.toNamed('/user'),
              child: const Text('User (Async)'),
            ),
            const SizedBox(height: 32),
            // GetX Snackbar, Dialog, BottomSheet — no context needed!
            ElevatedButton(
              onPressed: () {
                Get.snackbar('Hello!', 'This is a GetX snackbar',
                    snackPosition: SnackPosition.BOTTOM);
              },
              child: const Text('Show Snackbar'),
            ),
          ],
        ),
      ),
    );
  }
}

// Reactive Counter Page
class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    // Dependency injection — creates/finds controller
    final controller = Get.put(CounterController());

    return Scaffold(
      appBar: AppBar(title: const Text('Reactive Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Obx — rebuilds when .obs variable changes
            Obx(() => Text(
                  '${controller.count.value}',
                  style: const TextStyle(fontSize: 60),
                )),
            const SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(
                  onPressed: controller.decrement,
                  child: const Icon(Icons.remove),
                ),
                const SizedBox(width: 16),
                ElevatedButton(
                  onPressed: controller.reset,
                  child: const Text('Reset'),
                ),
                const SizedBox(width: 16),
                ElevatedButton(
                  onPressed: controller.increment,
                  child: const Icon(Icons.add),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

// GetBuilder Todo Page
class TodoPage extends StatelessWidget {
  const TodoPage({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = Get.put(TodoController());

    return Scaffold(
      appBar: AppBar(title: const Text('Todos (GetBuilder)')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: controller.textController,
                    decoration: const InputDecoration(hintText: 'Add todo...'),
                  ),
                ),
                IconButton(
                  onPressed: controller.addTodo,
                  icon: const Icon(Icons.add),
                ),
              ],
            ),
          ),
          Expanded(
            // GetBuilder — manual rebuild (non-reactive)
            child: GetBuilder<TodoController>(
              id: 'todo-list', // optional: only rebuilds this specific builder
              builder: (ctrl) {
                return ListView.builder(
                  itemCount: ctrl.todos.length,
                  itemBuilder: (_, index) {
                    return ListTile(
                      title: Text(ctrl.todos[index]),
                      trailing: IconButton(
                        icon: const Icon(Icons.delete),
                        onPressed: () => ctrl.removeTodo(index),
                      ),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}

// Async User Page
class UserPage extends StatelessWidget {
  const UserPage({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = Get.put(UserController());

    return Scaffold(
      appBar: AppBar(title: const Text('User Profile')),
      body: Center(
        child: Obx(() {
          if (controller.isLoading.value) {
            return const CircularProgressIndicator();
          }
          if (controller.error.value.isNotEmpty) {
            return Text('Error: ${controller.error.value}');
          }
          final user = controller.user.value;
          if (user == null) {
            return ElevatedButton(
              onPressed: controller.fetchUser,
              child: const Text('Login'),
            );
          }
          return Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text('Name: ${user['name']}', style: const TextStyle(fontSize: 24)),
              Text('Email: ${user['email']}'),
              const SizedBox(height: 20),
              ElevatedButton(
                onPressed: controller.logout,
                child: const Text('Logout'),
              ),
            ],
          );
        }),
      ),
    );
  }
}
```

### GetX Dependency Injection

```dart
// Put — creates instance (lazy by default)
Get.put(MyController());

// LazyPut — creates only when first accessed
Get.lazyPut(() => MyController());

// Find — retrieves existing instance
final ctrl = Get.find<MyController>();

// Delete — removes instance
Get.delete<MyController>();

// Permanent — never auto-deleted
Get.put(MyController(), permanent: true);

// Bindings — organized DI
class HomeBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut(() => HomeController());
    Get.lazyPut(() => UserController());
  }
}

// Use with routes
GetPage(
  name: '/home',
  page: () => const HomePage(),
  binding: HomeBinding(),
)
```

### When to Use GetX

- ✅ Rapid prototyping
- ✅ Small teams wanting an all-in-one solution
- ✅ Minimal boilerplate preference
- ❌ Large teams (less enforced patterns)
- ❌ Projects needing strict architecture
- ❌ Community consensus has moved toward Riverpod/BLoC for larger projects

---

## 9. MobX

### Concept

MobX uses **observables**, **actions**, and **reactions** — inspired by the JavaScript MobX library. Combined with code generation, it creates very readable reactive code.

### Setup

```yaml
dependencies:
  mobx: ^2.3.3
  flutter_mobx: ^2.2.1

dev_dependencies:
  build_runner: ^2.4.8
  mobx_codegen: ^2.6.1
```

### Architecture

```
┌────────────────────────────────────────┐
│             MobX Triad                  │
│                                         │
│  Observable ──→ Computed ──→ Reaction   │
│  (@observable)  (@computed)  (Observer) │
│       ↑                                 │
│       └──────── Action ────────────────│
│                (@action)                │
└────────────────────────────────────────┘
```

### Full Code Example

```dart
import 'package:flutter/material.dart';
import 'package:flutter_mobx/flutter_mobx.dart';
import 'package:mobx/mobx.dart';

// Required for code generation:
// part 'counter_store.g.dart';

// ═══════════════════════════════════════════════
// STORE (without code generation for clarity)
// ═══════════════════════════════════════════════
class CounterStore {
  CounterStore() {
    // Reactions — side effects when observables change
    autorun((_) {
      print('Counter is now: $count');
    });

    reaction((_) => count, (int newCount) {
      if (newCount == 10) {
        print('You reached 10!');
      }
    });

    when((_) => count >= 20, () {
      print('Counter reached 20, stopping.');
    });
  }

  // Observable — reactive state
  final _count = Observable(0);
  int get count => _count.value;
  set count(int value) => _count.value = value;

  // Computed — derived state (auto-cached)
  late final Computed<bool> _isEven = Computed(() => count % 2 == 0);
  bool get isEven => _isEven.value;

  late final Computed<String> _label = Computed(() => 'Count: $count (${isEven ? "even" : "odd"})');
  String get label => _label.value;

  // Actions — state modifications
  late final Action increment = Action(() => count++);
  late final Action decrement = Action(() => count--);
  late final Action reset = Action(() => count = 0);
}

// ═══════════════════════════════════════════════
// STORE WITH CODE GENERATION (preferred way)
// ═══════════════════════════════════════════════

// This is how you'd normally write it with codegen:
//
// part 'todo_store.g.dart';
//
// class TodoStore = _TodoStore with _$TodoStore;
//
// abstract class _TodoStore with Store {
//   @observable
//   ObservableList<String> todos = ObservableList<String>();
//
//   @observable
//   String filter = '';
//
//   @computed
//   List<String> get filteredTodos {
//     if (filter.isEmpty) return todos;
//     return todos.where((t) => t.toLowerCase().contains(filter.toLowerCase())).toList();
//   }
//
//   @computed
//   int get totalCount => todos.length;
//
//   @action
//   void addTodo(String todo) {
//     todos.add(todo);
//   }
//
//   @action
//   void removeTodo(int index) {
//     todos.removeAt(index);
//   }
//
//   @action
//   void setFilter(String value) {
//     filter = value;
//   }
// }

// Manual equivalent (no codegen):
class TodoStore {
  final ObservableList<String> todos = ObservableList<String>();
  final Observable<String> _filter = Observable('');

  String get filter => _filter.value;
  set filter(String value) => _filter.value = value;

  late final Computed<List<String>> _filteredTodos = Computed(() {
    if (filter.isEmpty) return todos.toList();
    return todos.where((t) => t.toLowerCase().contains(filter.toLowerCase())).toList();
  });
  List<String> get filteredTodos => _filteredTodos.value;

  late final Computed<int> _totalCount = Computed(() => todos.length);
  int get totalCount => _totalCount.value;

  void addTodo(String todo) {
    runInAction(() => todos.add(todo));
  }

  void removeTodo(int index) {
    runInAction(() => todos.removeAt(index));
  }

  void setFilter(String value) {
    runInAction(() => filter = value);
  }
}

// ═══════════════════════════════════════════════
// UI
// ═══════════════════════════════════════════════
final todoStore = TodoStore(); // Can be global or injected

class MobXTodoPage extends StatelessWidget {
  const MobXTodoPage({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = TextEditingController();

    return Scaffold(
      appBar: AppBar(
        title: Observer(
          builder: (_) => Text('MobX Todos (${todoStore.totalCount})'),
        ),
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Column(
              children: [
                // Search / Filter
                Observer(
                  builder: (_) => TextField(
                    decoration: InputDecoration(
                      hintText: 'Filter todos...',
                      suffixText: '${todoStore.filteredTodos.length} results',
                    ),
                    onChanged: todoStore.setFilter,
                  ),
                ),
                const SizedBox(height: 8),
                // Add todo
                Row(
                  children: [
                    Expanded(
                      child: TextField(
                        controller: controller,
                        decoration: const InputDecoration(hintText: 'New todo...'),
                      ),
                    ),
                    IconButton(
                      onPressed: () {
                        if (controller.text.isNotEmpty) {
                          todoStore.addTodo(controller.text);
                          controller.clear();
                        }
                      },
                      icon: const Icon(Icons.add),
                    ),
                  ],
                ),
              ],
            ),
          ),
          Expanded(
            child: Observer(
              builder: (_) {
                final items = todoStore.filteredTodos;
                return ListView.builder(
                  itemCount: items.length,
                  itemBuilder: (_, index) {
                    return ListTile(
                      title: Text(items[index]),
                      trailing: IconButton(
                        icon: const Icon(Icons.delete),
                        onPressed: () {
                          final realIndex = todoStore.todos.indexOf(items[index]);
                          todoStore.removeTodo(realIndex);
                        },
                      ),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

### When to Use MobX

- ✅ Coming from a JavaScript/React MobX background
- ✅ Want minimal boilerplate with codegen
- ✅ Transparent reactive programming
- ❌ Don't want code generation step
- ❌ Smaller Flutter community compared to BLoC/Riverpod

---

## 10. Redux

### Concept

Redux follows a strict **unidirectional flow**: `Action → Reducer → Store → UI`. The entire app state lives in a single immutable store. Originated from React/JavaScript.

### Setup

```yaml
dependencies:
  flutter_redux: ^0.10.0
  redux: ^5.0.0
  redux_thunk: ^0.4.0  # For async actions
```

### Architecture

```
┌────────────────────────────────────────────┐
│                Redux Flow                    │
│                                              │
│   UI ──dispatch(Action)──→ Middleware        │
│                              │               │
│                              ↓               │
│                           Reducer            │
│                              │               │
│                              ↓               │
│   UI ←──rebuild──── Store (single state)     │
└────────────────────────────────────────────┘
```

### Full Code Example

```dart
import 'package:flutter/material.dart';
import 'package:flutter_redux/flutter_redux.dart';
import 'package:redux/redux.dart';
import 'package:redux_thunk/redux_thunk.dart';

// ═══════════════════════════════════════════════
// STATE — Single immutable state tree
// ═══════════════════════════════════════════════
class AppState {
  final int counter;
  final List<String> todos;
  final bool isLoading;
  final String? error;

  const AppState({
    this.counter = 0,
    this.todos = const [],
    this.isLoading = false,
    this.error,
  });

  AppState copyWith({
    int? counter,
    List<String>? todos,
    bool? isLoading,
    String? error,
  }) {
    return AppState(
      counter: counter ?? this.counter,
      todos: todos ?? this.todos,
      isLoading: isLoading ?? this.isLoading,
      error: error,
    );
  }
}

// ═══════════════════════════════════════════════
// ACTIONS — Plain objects describing what happened
// ═══════════════════════════════════════════════
class IncrementAction {}
class DecrementAction {}
class ResetCounterAction {}
class AddTodoAction {
  final String title;
  AddTodoAction(this.title);
}
class RemoveTodoAction {
  final int index;
  RemoveTodoAction(this.index);
}
class SetLoadingAction {
  final bool isLoading;
  SetLoadingAction(this.isLoading);
}
class SetTodosAction {
  final List<String> todos;
  SetTodosAction(this.todos);
}
class SetErrorAction {
  final String error;
  SetErrorAction(this.error);
}

// Thunk action — async
ThunkAction<AppState> fetchTodosAction() {
  return (Store<AppState> store) async {
    store.dispatch(SetLoadingAction(true));
    try {
      await Future.delayed(const Duration(seconds: 1));
      store.dispatch(SetTodosAction(['Learn Redux', 'Build an app', 'Deploy']));
    } catch (e) {
      store.dispatch(SetErrorAction(e.toString()));
    } finally {
      store.dispatch(SetLoadingAction(false));
    }
  };
}

// ═══════════════════════════════════════════════
// REDUCERS — Pure functions that return new state
// ═══════════════════════════════════════════════
int counterReducer(int state, dynamic action) {
  if (action is IncrementAction) return state + 1;
  if (action is DecrementAction) return state - 1;
  if (action is ResetCounterAction) return 0;
  return state;
}

List<String> todosReducer(List<String> state, dynamic action) {
  if (action is AddTodoAction) return [...state, action.title];
  if (action is RemoveTodoAction) {
    return [...state]..removeAt(action.index);
  }
  if (action is SetTodosAction) return action.todos;
  return state;
}

bool loadingReducer(bool state, dynamic action) {
  if (action is SetLoadingAction) return action.isLoading;
  return state;
}

String? errorReducer(String? state, dynamic action) {
  if (action is SetErrorAction) return action.error;
  if (action is SetLoadingAction) return null;
  return state;
}

// Root reducer combines all reducers
AppState appReducer(AppState state, dynamic action) {
  return AppState(
    counter: counterReducer(state.counter, action),
    todos: todosReducer(state.todos, action),
    isLoading: loadingReducer(state.isLoading, action),
    error: errorReducer(state.error, action),
  );
}

// ═══════════════════════════════════════════════
// MIDDLEWARE (logging example)
// ═══════════════════════════════════════════════
void loggingMiddleware(Store<AppState> store, dynamic action, NextDispatcher next) {
  print('Action: ${action.runtimeType}');
  next(action); // Pass to next middleware / reducer
  print('State after: counter=${store.state.counter}, todos=${store.state.todos.length}');
}

// ═══════════════════════════════════════════════
// APP
// ═══════════════════════════════════════════════
void main() {
  final store = Store<AppState>(
    appReducer,
    initialState: const AppState(),
    middleware: [thunkMiddleware, loggingMiddleware],
  );

  // Dispatch initial async load
  store.dispatch(fetchTodosAction());

  runApp(
    StoreProvider<AppState>(
      store: store,
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Redux Demo')),
        body: Column(
          children: [
            // Counter section
            StoreConnector<AppState, int>(
              converter: (store) => store.state.counter,
              builder: (context, count) {
                return Padding(
                  padding: const EdgeInsets.all(24),
                  child: Text('Counter: $count', style: const TextStyle(fontSize: 32)),
                );
              },
            ),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                StoreConnector<AppState, VoidCallback>(
                  converter: (store) => () => store.dispatch(DecrementAction()),
                  builder: (_, callback) => ElevatedButton(
                    onPressed: callback,
                    child: const Icon(Icons.remove),
                  ),
                ),
                const SizedBox(width: 16),
                StoreConnector<AppState, VoidCallback>(
                  converter: (store) => () => store.dispatch(IncrementAction()),
                  builder: (_, callback) => ElevatedButton(
                    onPressed: callback,
                    child: const Icon(Icons.add),
                  ),
                ),
              ],
            ),
            const Divider(height: 32),
            // Todos section
            Expanded(
              child: StoreConnector<AppState, AppState>(
                converter: (store) => store.state,
                builder: (context, state) {
                  if (state.isLoading) {
                    return const Center(child: CircularProgressIndicator());
                  }
                  return ListView.builder(
                    itemCount: state.todos.length,
                    itemBuilder: (_, index) {
                      return ListTile(
                        title: Text(state.todos[index]),
                        trailing: IconButton(
                          icon: const Icon(Icons.delete),
                          onPressed: () {
                            StoreProvider.of<AppState>(context).dispatch(
                              RemoveTodoAction(index),
                            );
                          },
                        ),
                      );
                    },
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### When to Use Redux

- ✅ Teams coming from React/Redux background
- ✅ Need time-travel debugging
- ✅ Want a single source of truth
- ❌ Too much boilerplate for most Flutter apps
- ❌ Less popular in Flutter community now (BLoC/Riverpod preferred)

---

## 11. Signals (signals_flutter)

### Concept

Signals is a **fine-grained reactive** system inspired by SolidJS/Preact signals. It automatically tracks dependencies and only updates the exact widgets that need it — no manual subscriptions.

### Setup

```yaml
dependencies:
  signals_flutter: ^5.0.0
```

### Full Code Example

```dart
import 'package:flutter/material.dart';
import 'package:signals_flutter/signals_flutter.dart';

// ═══════════════════════════════════════════════
// SIGNALS — defined outside widgets
// ═══════════════════════════════════════════════

// Basic signal (reactive variable)
final counter = signal(0);
final name = signal('Flutter');

// Computed signal (derived, auto-cached)
final doubleCount = computed(() => counter.value * 2);
final greeting = computed(() => 'Hello, ${name.value}! Count: ${counter.value}');
final isEven = computed(() => counter.value % 2 == 0);

// Effect — side effect that runs when dependencies change
// (typically called in initState or globally)
void setupEffects() {
  effect(() {
    print('Counter changed to: ${counter.value}');
  });

  effect(() {
    if (counter.value == 10) {
      print('Reached 10!');
    }
  });
}

// ═══════════════════════════════════════════════
// UI
// ═══════════════════════════════════════════════
class SignalsCounterPage extends StatelessWidget {
  const SignalsCounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Signals Demo')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Watch — rebuilds only this widget
            Watch((context) {
              return Text(
                '${counter.value}',
                style: const TextStyle(fontSize: 60),
              );
            }),
            const SizedBox(height: 8),
            Watch((context) {
              return Text(
                'Double: ${doubleCount.value}',
                style: const TextStyle(fontSize: 20),
              );
            }),
            const SizedBox(height: 8),
            Watch((context) {
              return Text(
                isEven.value ? 'Even' : 'Odd',
                style: TextStyle(
                  fontSize: 20,
                  color: isEven.value ? Colors.green : Colors.orange,
                ),
              );
            }),
            const SizedBox(height: 8),
            Watch((context) {
              return Text(greeting.value);
            }),
            const SizedBox(height: 24),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(
                  onPressed: () => counter.value--,
                  child: const Icon(Icons.remove),
                ),
                const SizedBox(width: 16),
                ElevatedButton(
                  onPressed: () => counter.value = 0,
                  child: const Text('Reset'),
                ),
                const SizedBox(width: 16),
                ElevatedButton(
                  onPressed: () => counter.value++,
                  child: const Icon(Icons.add),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

// ═══════════════════════════════════════════════
// ASYNC SIGNALS
// ═══════════════════════════════════════════════
class AsyncSignalsExample extends StatefulWidget {
  const AsyncSignalsExample({super.key});

  @override
  State<AsyncSignalsExample> createState() => _AsyncSignalsExampleState();
}

class _AsyncSignalsExampleState extends State<AsyncSignalsExample> {
  // FutureSignal — async data
  late final users = futureSignal(() async {
    await Future.delayed(const Duration(seconds: 2));
    return ['Alice', 'Bob', 'Charlie'];
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Watch((context) {
        return users.value.map(
          data: (data) => ListView(
            children: data.map((name) => ListTile(title: Text(name))).toList(),
          ),
          error: (error, _) => Center(child: Text('Error: $error')),
          loading: () => const Center(child: CircularProgressIndicator()),
        );
      }),
    );
  }
}
```

### When to Use Signals

- ✅ Fine-grained reactivity without boilerplate
- ✅ Coming from SolidJS/Preact
- ✅ Performance-critical apps (minimal rebuilds)
- ❌ Newer in the Flutter ecosystem, smaller community
- ❌ Different mental model from most Flutter patterns

---

## 12. GetIt + Injectable (Service Locator)

### Concept

GetIt is a **service locator** — not a full state management solution. It's a dependency injection container that lets you register and retrieve objects globally. Often combined with other state management solutions.

### Setup

```yaml
dependencies:
  get_it: ^7.7.0
  injectable: ^2.4.1

dev_dependencies:
  injectable_generator: ^2.6.1
  build_runner: ^2.4.8
```

### Full Code Example

```dart
import 'package:get_it/get_it.dart';

final getIt = GetIt.instance;

// ═══════════════════════════════════════════════
// SERVICES
// ═══════════════════════════════════════════════
abstract class AuthService {
  Future<bool> login(String email, String password);
  Future<void> logout();
  bool get isLoggedIn;
}

class AuthServiceImpl implements AuthService {
  bool _isLoggedIn = false;

  @override
  bool get isLoggedIn => _isLoggedIn;

  @override
  Future<bool> login(String email, String password) async {
    await Future.delayed(const Duration(seconds: 1));
    _isLoggedIn = true;
    return true;
  }

  @override
  Future<void> logout() async {
    _isLoggedIn = false;
  }
}

abstract class ApiService {
  Future<List<String>> fetchItems();
}

class ApiServiceImpl implements ApiService {
  final AuthService _authService;

  ApiServiceImpl(this._authService);

  @override
  Future<List<String>> fetchItems() async {
    if (!_authService.isLoggedIn) throw Exception('Not logged in');
    await Future.delayed(const Duration(seconds: 1));
    return ['Item 1', 'Item 2', 'Item 3'];
  }
}

// ═══════════════════════════════════════════════
// REGISTRATION
// ═══════════════════════════════════════════════
void setupDependencies() {
  // Singleton — one instance for the entire app
  getIt.registerSingleton<AuthService>(AuthServiceImpl());

  // Lazy Singleton — created on first access
  getIt.registerLazySingleton<ApiService>(
    () => ApiServiceImpl(getIt<AuthService>()),
  );

  // Factory — new instance every time
  getIt.registerFactory<SomeViewModel>(
    () => SomeViewModel(getIt<ApiService>()),
  );
}

class SomeViewModel {
  final ApiService _apiService;
  SomeViewModel(this._apiService);
}

// ═══════════════════════════════════════════════
// USAGE ANYWHERE
// ═══════════════════════════════════════════════
void someFunction() async {
  final authService = getIt<AuthService>();
  await authService.login('test@test.com', '123456');

  final apiService = getIt<ApiService>();
  final items = await apiService.fetchItems();
  print(items);
}

// In a Flutter widget:
// final auth = getIt<AuthService>();
// Works anywhere — no BuildContext needed!
```

### When to Use GetIt

- ✅ Dependency injection without InheritedWidget
- ✅ Accessing services in non-widget code
- ✅ Combine with BLoC, MobX, or any other solution
- ❌ Not reactive by itself (pair with a state management solution)

---

## 13. Comparison Matrix

| Feature | setState | Provider | Riverpod | BLoC | GetX | MobX | Redux | Signals |
|---|---|---|---|---|---|---|---|---|
| **Learning Curve** | Very Low | Low | Medium | High | Low | Medium | High | Low |
| **Boilerplate** | None | Low | Low | High | Very Low | Medium* | Very High | Very Low |
| **Testability** | Hard | Good | Excellent | Excellent | Fair | Good | Excellent | Good |
| **Scalability** | Poor | Good | Excellent | Excellent | Fair | Good | Good | Good |
| **DevTools** | No | Yes | Yes | Yes (best) | Yes | No | Yes | No |
| **Code Gen** | No | No | Optional | No | No | Yes | No | No |
| **Separation** | None | Good | Good | Strict | Flexible | Good | Strict | Flexible |
| **Async Support** | Manual | FutureProvider | AsyncNotifier | Built-in | .obs | reactions | Thunks | futureSignal |
| **Community** | Built-in | Very Large | Growing Fast | Very Large | Large | Medium | Small | Small |
| **Maintained** | Flutter | Active | Very Active | Very Active | Active | Active | Less Active | Active |

### Recommended Choices

| Scenario | Recommendation |
|---|---|
| **Learning Flutter** | Start with `setState`, then Provider |
| **Small app, solo dev** | Provider or GetX |
| **Medium app** | Riverpod |
| **Large app, team** | Riverpod or BLoC |
| **Enterprise** | BLoC (strict patterns) |
| **Coming from React** | Redux or Riverpod |
| **Coming from React MobX** | MobX |
| **Maximum performance** | Signals or Riverpod |
| **Just need DI** | GetIt + any of the above |

---

## 14. Practice Projects

### Project 1: Counter App (Beginner)
Build a counter app using **each** state management solution above. This builds muscle memory.

### Project 2: Todo App (Intermediate)
Build a full CRUD todo app with: add, edit, delete, mark complete, filter (all/active/completed), search, and persistent storage. Implement with **BLoC** and **Riverpod** side by side.

### Project 3: E-Commerce App (Advanced)
Build a shopping app with:
- Product listing with categories and search (FutureProvider / BLoC)
- Shopping cart (StateNotifier / CartBloc)
- User authentication (AuthNotifier / AuthBloc)
- Theme toggle (StateProvider / ThemeCubit)
- Order history
- Use **GetIt** for dependency injection of API services

### Project 4: Chat App (Expert)
Build a real-time chat with:
- StreamProvider / StreamBuilder for messages
- BLoC for message sending/receiving
- Riverpod for user presence
- WebSocket integration
- Typing indicators
- Read receipts

### Progression Path

```
Week 1-2: setState + InheritedWidget + ValueNotifier/ChangeNotifier
     ↓
Week 3-4: Provider (master context.watch/read/select)
     ↓
Week 5-7: Riverpod (all provider types + family + autoDispose)
     ↓
Week 8-10: BLoC (Events + States + Cubit + transformers)
     ↓
Week 11: GetX (rapid prototyping)
     ↓
Week 12: MobX + Redux + Signals (broaden horizons)
     ↓
Week 13+: Build real projects combining GetIt + your preferred solution
```

---

## Quick Reference Card

```dart
// ──── setState ────
setState(() => _counter++);

// ──── Provider ────
context.watch<MyNotifier>().value;   // rebuild
context.read<MyNotifier>().doThing(); // no rebuild
context.select<MyNotifier, int>((n) => n.count); // granular

// ──── Riverpod ────
ref.watch(myProvider);               // rebuild
ref.read(myProvider);                // no rebuild
ref.listen(myProvider, (prev, next) {}); // side effect
ref.invalidate(myProvider);          // force refresh

// ──── BLoC ────
context.read<MyBloc>().add(MyEvent()); // dispatch event
BlocBuilder<MyBloc, MyState>(builder: (ctx, state) => ...);
BlocListener<MyBloc, MyState>(listener: (ctx, state) => ...);

// ──── GetX ────
final count = 0.obs;                 // observable
Obx(() => Text('${count.value}'));   // reactive widget
Get.put(MyController());            // inject
Get.find<MyController>();           // retrieve

// ──── MobX ────
final count = Observable(0);         // observable
final doubled = Computed(() => count.value * 2); // computed
Observer(builder: (_) => Text('${count.value}')); // reactive

// ──── Redux ────
store.dispatch(IncrementAction());
StoreConnector<AppState, int>(converter: (s) => s.state.count, ...);

// ──── Signals ────
final count = signal(0);             // signal
final doubled = computed(() => count.value * 2); // computed
Watch((ctx) => Text('${count.value}')); // reactive
```

---

**You now have a complete reference for every major Flutter state management solution. Start building!**
