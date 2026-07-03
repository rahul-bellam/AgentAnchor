# ANDROID_RULES.md — Jetpack Compose / Kotlin / Material 3

## Purpose
Android code has unique pitfalls around lifecycle, recomposition, and state. AI agents often produce Compose code that looks correct but recomposes excessively, leaks memory, or loses state on rotation. [30](https://pankajjangid.medium.com/jetpack-compose-state-management-what-android-developers-get-wrong-ca3a22c2a2a9) This document prevents those failures.

## Core Rule
**Composables are pure functions of state. Business logic, side effects, and lifecycle-aware state belong outside the composable.**

## Architecture
- Use MVVM or MVI with Clean Architecture boundaries.
- ViewModel owns screen-level state and business logic.
- Composables receive state and emit events.
- State flows DOWN: ViewModel → Screen → Components.
- Events flow UP: Components → Screen → ViewModel.

## State Rules

### MUST
- Hoist state to the lowest appropriate owner.
- Use `ViewModel` + `StateFlow` for state that survives configuration changes.
- Use `rememberSaveable` for simple UI state that must survive config changes.
- Use `remember` only for ephemeral UI state (scroll position, animation state).
- Collect flows with `collectAsStateWithLifecycle()` to respect lifecycle. [31](https://pankajjangid.medium.com/jetpack-compose-state-management-what-android-developers-get-wrong-ca3a22c2a2a9)

### MUST NOT
- Put business logic inside composables.
- Pass ViewModels to child composables.
- Use `mutableStateOf` directly in ViewModel (use `MutableStateFlow`).
- Keep state that should survive rotation in `remember` only.

## Stability Rules
### MUST
- Use immutable collections (`kotlinx.collections.immutable`) for lists passed to composables.
- Mark domain classes `@Stable` or `@Immutable` when appropriate.
- Run Compose compiler metrics and fix unstable classes.

### MUST NOT
- Pass `List`, `Map`, or callback lambdas that capture unstable objects without stabilization.
- Create objects inside composables without `remember`.

## Recomposition Rules
### MUST
- Minimize recomposition scope by passing only needed state.
- Use `derivedStateOf` for derived values.
- Use keys in `LazyColumn` / `LazyRow`.
- Defer heavy work to ViewModel or background coroutines.

### MUST NOT
- Read state high in the tree that causes broad recompositions.
- Perform I/O or heavy computation directly in composables.
- Use `LazyColumn { items(list) { ... } }` without keys.

## Material 3 Rules
### MUST
- Use Material 3 components and tokens.
- Define a Material theme with custom color scheme, typography, and shapes.
- Apply theme tokens; no hardcoded values.
- Support dynamic color only if it aligns with brand.

### MUST NOT
- Mix Material 2 and Material 3 components.
- Hardcode colors, typography, or shapes in composables.

## Compose-Specific Anti-Patterns
- **God composable:** one function doing everything. Split into screen, stateless components, and event handlers.
- **ViewModel per child:** every composable does not need a ViewModel.
- **Imperative thinking:** calling functions to "update the UI."
- **Unscoped side effects:** `LaunchedEffect` without a proper key.

## Testing
- Use `createComposeRule()` for composable tests.
- Test composables with test tags and semantic roles.
- Test ViewModels with coroutine test dispatchers.
- Avoid mocking the framework; test behavior.

## Performance
- Profile with Android Studio Layout Inspector and recomposition highlighter.
- Target smooth scrolling (60/120 fps).
- Optimize startup: defer non-critical initialization.
- Use baseline profiles for critical user journeys.

## Agent Rules
### MUST
- Follow unidirectional data flow.
- Run Compose compiler metrics and fix issues.
- Add `@Preview` for significant composables.
- Handle configuration changes correctly.

### MUST NOT
- Generate imperative UI update patterns.
- Mix UI logic with business logic.
- Ignore recomposition warnings.
