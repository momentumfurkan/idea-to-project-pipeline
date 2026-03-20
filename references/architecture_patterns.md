# Architecture Patterns Guide

## Table of Contents
1. [Architecture Selection](#architecture-selection)
2. [Flutter Architecture](#flutter-architecture)
3. [React/Next.js Architecture](#reactnextjs-architecture)
4. [Backend Architecture](#backend-architecture)
5. [Microservice Boundaries](#microservice-boundaries)
6. [Multi-Agent Development Patterns](#multi-agent-development-patterns)

---

## Architecture Selection

### Decision Matrix

| Factor | Clean Architecture | MVVM | MVC | Hexagonal |
|--------|-------------------|------|-----|-----------|
| Complexity | High | Medium | Low | High |
| Testability | Excellent | Good | Fair | Excellent |
| Scalability | Excellent | Good | Fair | Excellent |
| Team size | 3+ devs | Any | Small | 3+ devs |
| AI-friendliness | Excellent | Good | Fair | Good |
| Best for | Large apps | Medium apps | Simple apps | Domain-heavy |

**Recommendation by project size:**
- < 10 features → MVVM with simple layers
- 10-30 features → Clean Architecture
- 30+ features → Clean Architecture + micro-modules
- Heavy business logic → Hexagonal Architecture

---

## Flutter Architecture

### Clean Architecture for Flutter

```
lib/
├── app/
│   ├── app.dart                    # MaterialApp setup
│   ├── router/
│   │   ├── app_router.dart         # GoRouter / AutoRoute config
│   │   ├── route_names.dart        # Route name constants
│   │   └── guards/                 # Auth guard, onboarding guard
│   ├── theme/
│   │   ├── app_theme.dart          # ThemeData
│   │   ├── app_colors.dart         # Color palette
│   │   ├── app_text_styles.dart    # Typography
│   │   └── app_spacing.dart        # Spacing tokens
│   └── di/
│       ├── injection.dart          # GetIt/Riverpod setup
│       └── modules/                # DI modules per feature
│
├── core/
│   ├── constants/
│   │   ├── api_constants.dart      # Base URL, endpoints
│   │   ├── app_constants.dart      # App-wide constants
│   │   └── storage_keys.dart       # SharedPrefs/Hive keys
│   ├── error/
│   │   ├── failures.dart           # Failure classes
│   │   ├── exceptions.dart         # Exception classes
│   │   └── error_handler.dart      # Global error handler
│   ├── network/
│   │   ├── api_client.dart         # Dio/http setup
│   │   ├── interceptors/           # Auth, logging, retry
│   │   └── api_response.dart       # Generic response wrapper
│   ├── storage/
│   │   ├── local_storage.dart      # Hive/SharedPrefs wrapper
│   │   └── secure_storage.dart     # FlutterSecureStorage
│   ├── utils/
│   │   ├── extensions/             # String, DateTime, etc.
│   │   ├── formatters/             # Currency, date, phone
│   │   ├── validators/             # Email, phone, form
│   │   └── helpers/                # Misc utilities
│   └── widgets/
│       ├── app_button.dart
│       ├── app_text_field.dart
│       ├── app_card.dart
│       ├── loading_overlay.dart
│       ├── empty_state.dart
│       └── error_widget.dart
│
├── features/
│   └── [module_name]/
│       ├── data/
│       │   ├── models/             # JSON serializable models
│       │   │   └── user_model.dart
│       │   ├── datasources/
│       │   │   ├── user_remote_ds.dart
│       │   │   └── user_local_ds.dart
│       │   └── repositories/
│       │       └── user_repository_impl.dart
│       ├── domain/
│       │   ├── entities/           # Pure domain objects
│       │   │   └── user.dart
│       │   ├── repositories/       # Abstract interfaces
│       │   │   └── user_repository.dart
│       │   └── usecases/           # Business logic
│       │       ├── get_user.dart
│       │       └── update_profile.dart
│       └── presentation/
│           ├── screens/
│           │   └── profile_screen.dart
│           ├── widgets/
│           │   └── profile_card.dart
│           └── providers/          # Riverpod providers
│               └── user_provider.dart
│
├── l10n/
│   ├── app_en.arb
│   └── app_tr.arb
│
└── main.dart
```

### State Management Patterns

**Riverpod (recommended for new Flutter projects):**
```dart
// Provider definition
final userProvider = StateNotifierProvider<UserNotifier, AsyncValue<User>>((ref) {
  return UserNotifier(ref.watch(userRepositoryProvider));
});

// Notifier
class UserNotifier extends StateNotifier<AsyncValue<User>> {
  final UserRepository _repo;
  UserNotifier(this._repo) : super(const AsyncValue.loading());

  Future<void> loadUser() async {
    state = const AsyncValue.loading();
    state = await AsyncValue.guard(() => _repo.getCurrentUser());
  }
}

// Usage in widget
class ProfileScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final user = ref.watch(userProvider);
    return user.when(
      data: (user) => ProfileView(user: user),
      loading: () => const LoadingOverlay(),
      error: (err, stack) => ErrorWidget(error: err),
    );
  }
}
```

**BLoC pattern:**
```dart
// Event
abstract class AuthEvent {}
class LoginRequested extends AuthEvent {
  final String email, password;
  LoginRequested(this.email, this.password);
}

// State
abstract class AuthState {}
class AuthInitial extends AuthState {}
class AuthLoading extends AuthState {}
class AuthSuccess extends AuthState { final User user; ... }
class AuthFailure extends AuthState { final String message; ... }

// BLoC
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final AuthRepository _repo;
  AuthBloc(this._repo) : super(AuthInitial()) {
    on<LoginRequested>(_onLogin);
  }
  Future<void> _onLogin(LoginRequested event, Emitter<AuthState> emit) async {
    emit(AuthLoading());
    try {
      final user = await _repo.login(event.email, event.password);
      emit(AuthSuccess(user));
    } catch (e) {
      emit(AuthFailure(e.toString()));
    }
  }
}
```

---

## React/Next.js Architecture

### App Router Structure (Next.js 14+)
```
src/
├── app/
│   ├── (auth)/                     # Auth route group
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── layout.tsx
│   ├── (dashboard)/                # Dashboard route group
│   │   ├── page.tsx                # Dashboard home
│   │   ├── projects/
│   │   │   ├── page.tsx            # Project list
│   │   │   └── [id]/page.tsx       # Project detail
│   │   └── layout.tsx              # Sidebar + header
│   ├── api/                        # API routes
│   │   └── [module]/route.ts
│   ├── layout.tsx                  # Root layout
│   └── globals.css
│
├── components/
│   ├── ui/                         # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   └── ...
│   ├── layout/
│   │   ├── sidebar.tsx
│   │   ├── header.tsx
│   │   └── footer.tsx
│   └── [module]/                   # Feature-specific components
│       └── project-card.tsx
│
├── lib/
│   ├── supabase/
│   │   ├── client.ts               # Supabase client
│   │   ├── server.ts               # Server-side client
│   │   └── middleware.ts            # Auth middleware
│   ├── utils/
│   │   ├── cn.ts                   # classnames helper
│   │   ├── formatters.ts
│   │   └── validators.ts
│   └── constants.ts
│
├── hooks/                          # Custom hooks
│   ├── use-user.ts
│   ├── use-debounce.ts
│   └── use-[module].ts
│
├── stores/                         # Zustand stores
│   ├── auth-store.ts
│   └── [module]-store.ts
│
├── types/                          # TypeScript types
│   ├── database.types.ts           # Supabase generated
│   └── [module].types.ts
│
└── middleware.ts                    # Next.js middleware (auth)
```

---

## Backend Architecture

### Supabase-First Approach
```
supabase/
├── config.toml                     # Project config
├── migrations/
│   ├── 001_create_profiles.sql
│   ├── 002_create_projects.sql
│   ├── 003_create_tasks.sql
│   └── ...
├── functions/
│   ├── _shared/                    # Shared utilities
│   │   ├── supabase-client.ts
│   │   ├── cors.ts
│   │   └── auth.ts
│   ├── process-payment/
│   │   └── index.ts
│   ├── send-notification/
│   │   └── index.ts
│   └── ai-generate/
│       └── index.ts
├── seed.sql                        # Development seed data
└── tests/
    └── database.test.sql           # pgTAP tests
```

### Custom Backend (Node.js/Express)
```
server/
├── src/
│   ├── config/
│   │   ├── database.ts
│   │   ├── environment.ts
│   │   └── redis.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   ├── validation.ts
│   │   ├── rate-limit.ts
│   │   └── error-handler.ts
│   ├── modules/
│   │   └── [module]/
│   │       ├── [module].controller.ts
│   │       ├── [module].service.ts
│   │       ├── [module].model.ts
│   │       ├── [module].routes.ts
│   │       ├── [module].validation.ts
│   │       └── [module].test.ts
│   ├── shared/
│   │   ├── utils/
│   │   ├── types/
│   │   └── constants/
│   └── app.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── tests/
    ├── unit/
    └── integration/
```

---

## Microservice Boundaries

### How to Split Features into Modules

**Rule 1: Single Responsibility**
Each module owns one business domain. If you can describe the module in one sentence without "and", it's the right size.

**Rule 2: Data Ownership**
Each module owns its database tables. No module directly queries another module's tables — use the module's public API/interface instead.

**Rule 3: Dependency Direction**
Dependencies flow inward: Presentation → Application → Domain. Never the reverse.

**Rule 4: Communication**
Modules communicate through:
- Direct import of domain interfaces (monolith)
- Events/callbacks (loose coupling)
- API calls (true microservice)

### Module Template

```
Module: [name]
├── Owns tables: [list]
├── Exposes: [public interfaces/APIs]
├── Consumes: [other modules' interfaces]
├── Screens: [list of UI screens]
├── Events emitted: [list]
├── Events consumed: [list]
└── External deps: [3rd party APIs]
```

---

## Multi-Agent Development Patterns

### Agent Isolation Rules

1. **File ownership** — Each agent writes ONLY to its module's directory
2. **Interface contracts** — Modules interact through defined interfaces (repository pattern)
3. **No shared state** — Agents don't share mutable state during development
4. **Git discipline** — Feature branches per module, merge to develop

### Agent CLAUDE.md Template

```markdown
# CLAUDE.md — [Module Name]

## Sen Kimsin
Bu modülün geliştiricisi bir AI agentısın. Sadece bu modülün kodunu yazıyorsun.

## Modül Bilgisi
- Sorumluluk: [1 cümle]
- Klasör: features/[module]/
- Tablolar: [list]
- Ekranlar: [list]

## Kurallar
1. SADECE features/[module]/ altına yaz
2. core/ klasöründeki shared code'u kullan ama DEĞİŞTİRME
3. Diğer modüllerin domain/repositories interface'lerini kullan
4. Her public method için test yaz
5. Tüm stringler l10n dosyasında olmalı

## Bağımlılıklar
- core/network → API çağrıları için
- core/storage → Lokal depolama için
- features/auth → Kullanıcı bilgisi için (UserRepository interface'i üzerinden)

## İlk Adımlar
1. domain/entities/ altında entity'leri oluştur
2. domain/repositories/ altında interface'leri tanımla
3. data/models/ altında JSON modelleri yaz
4. data/datasources/ altında API/local data source'ları implemente et
5. data/repositories/ altında repository implementasyonunu yaz
6. domain/usecases/ altında business logic'i yaz
7. presentation/providers/ altında state management'ı kur
8. presentation/screens/ altında ekranları oluştur
```

### Parallel Development Flow

```
Phase 1: Architect Agent
├── Creates: core/, app/, config, base theme, routing shell
├── Duration: ~1 sprint
└── Outputs: Compilable empty app with navigation

Phase 2: Module Agents (parallel)
├── Each agent: implements one feature module
├── Input: modules/[name]/SPEC.md + CLAUDE.md + SCHEMA.md
├── Duration: 1-2 sprints per module
└── Outputs: Feature complete module with tests

Phase 3: Integration Agent
├── Wires: navigation, cross-module data flow, shared state
├── Duration: ~0.5 sprint
└── Outputs: Integrated app

Phase 4: QA Agent
├── Runs: tests, linting, accessibility, performance
├── Duration: ~0.5 sprint
└── Outputs: Bug reports, test coverage report

Phase 5: DevOps Agent
├── Sets up: CI/CD, environments, monitoring
├── Duration: ~0.5 sprint
└── Outputs: Deployable pipeline
```
