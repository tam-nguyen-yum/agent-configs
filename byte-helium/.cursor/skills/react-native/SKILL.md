---
name: react-native
description: Guides development of React Native / Expo screens, components, modules, navigation, and tests in this byte-helium monorepo. Use whenever working in byte-storefronts/core-native*, byte-storefronts/dsc-native, byte-storefronts/shared-native, apps/*-native-app*, or when the user mentions React Native, Expo, mobile screens, or native modules.
---

# React Native — byte-helium

## Package scope (read first)

Every internal import uses the **`@byte-storefronts/*`** scope — there is no `@phdv/*`. These are real pnpm workspace packages under `byte-storefronts/` (with granular `package.json` exports for subpaths), not tsconfig path aliases. The ones you'll use most:

| Package | Lives in | Holds |
|-------|---------|-------|
| `@byte-storefronts/types` | `byte-storefronts/types/src` | All prop & domain types |
| `@byte-storefronts/core` (+ subpaths `/menu`, `/cart`, `/globalState`, …) | `byte-storefronts/core/src` | Cross-platform state, selectors, domain hooks |
| `@byte-storefronts/core-native` (+ `/shared`, `/modules`, `/routing`, `/blueprint`, `/globalState`, `/tracking`) | `byte-storefronts/core-native/src` | Screens, navigation, hooks, framework bootstrap |
| `@byte-storefronts/core-native-modules` | `byte-storefronts/core-native-modules/src` | Default modules + `getModule()` |
| `@byte-storefronts/dsc-native` | `byte-storefronts/dsc-native/src` | Design-system components, `useTheme`, theme types |
| `@byte-storefronts/brand-kfc` / `brand-tb` | `byte-storefronts/brand-[kfc\|tb]/src` | Brand assets, theme, routes, module overrides (`nativeModules`) |
| `@byte-storefronts/markets` | `byte-storefronts/markets-au` | Market services (e.g. `createAddressProviderService` from `/au`) |

## Key paths

| What | Where |
|------|-------|
| Core modules (default UI) | `byte-storefronts/core-native-modules/src/modules/` |
| Framework (screens, nav, hooks) | `byte-storefronts/core-native/src/` |
| Design system components | `@byte-storefronts/dsc-native` |
| Brand overrides | `byte-storefronts/brand-[kfc\|tb]/src/modules/` (native entry `index.native.ts`, exported as `nativeModules`) |
| Module prop types | `byte-storefronts/types/src/modules/` |

Native apps under `apps/`: `kfc-au-native-app`, `kfc-ca-native-app`, `tb-au-native-app`, `tb-ca-native-app`, `tb-uk-native-app`. Each has a matching `*-e2e` project. App package names use the `@byte-helium/*` scope (e.g. `@byte-helium/tb-uk-native-app`). Start Metro: `pnpm --filter @byte-helium/<app> start`.

## Where new code goes

`core*` packages ship to every brand — a change there reaches KFC and TB at once. So a feature asked for by one brand starts in that brand's package, not in core.

| Asked for by | Put it in |
|---|---|
| One brand (KFC only, TB only) | `byte-storefronts/brand-[kfc\|tb]/src/` |
| One app / market | `apps/<brand>-<market>-native-app/src/` |
| Every brand, same behaviour | `core-native*` / `core` — say so before you start |

Editing `core-native*`, `core`, or `dsc-native` for a brand feature is a last resort. It is only right when the brand package genuinely cannot hold the change — a bug every brand hits, or the core module needs a new prop or extension point for the brand to hook into. When that happens:

- Tell the user first, in one sentence, and say why the brand package can't hold it.
- Keep the core change additive: a new optional prop or hook point, with every other brand rendering exactly what it renders today.
- Repeat the reason in the MR description — reviewers flag a brand MR that touches core as `[CRITICAL]` (see the `review-mr` skill).

## Non-negotiables

- **A brand feature goes in the brand package** — only touch `core*` when every brand needs the change (see "Where new code goes").
- **Use DSC for UI components** (`@byte-storefronts/dsc-native`) — `Text`, `Button`, `Surface`, `Card`, `TextInput`, etc. must come from DSC, not raw RN. Layout/interaction primitives (`View`, `TouchableOpacity`, `ScrollView`, `StyleSheet`) are fine from `react-native` directly.
- **Unit tests mandatory** for all logic; view-only components only need tests if they contain logic
- Must work on both **iOS and Android**
- Module types must live in `@byte-storefronts/types` before implementing the module
- Never import from web libraries — no `@byte-storefronts/dsc-web`, `@byte-storefronts/core-web`, etc.

## Creating a native module

### 1. Define the type in `byte-storefronts/types`

```typescript
// byte-storefronts/types/src/modules/MyModuleProps.ts
export type MyModuleProps = {
  title: string
  onPress: () => void
}
```

### 2. Implement the default in `byte-storefronts/core-native-modules`

Only when every brand should get this UI. If one brand asked for it, skip to step 4 and build the component in the brand package instead — leave the core default alone.

```typescript
// byte-storefronts/core-native-modules/src/modules/MyModule.tsx
import React from 'react'
import { TouchableOpacity } from 'react-native'
import { Surface, Text } from '@byte-storefronts/dsc-native'
import type { MyModuleProps } from '@byte-storefronts/types'

const MyModule: React.FC<MyModuleProps> = ({ title, onPress }) => (
  <TouchableOpacity
    onPress={onPress}
    testID="my-module"
    accessible
    accessibilityLabel={title}
    accessibilityRole="button"
  >
    <Surface>
      <Text variant="bodyLarge">{title}</Text>
    </Surface>
  </TouchableOpacity>
)

export default MyModule
```

### 3. Register it in the module definition

The default module set lives in `byte-storefronts/core-native-modules/src/index.ts` (an internal `const`, not an exported `defaultModuleDefinition`). Add your module there so `getModule()` can resolve it. Don't import that const directly — go through `getModule()`.

### 4. Brand implementation or override

Place the brand's version in the brand package and export it via the brand's native module set (`byte-storefronts/brand-[kfc|tb]/src/modules/index.native.ts`, exported as `nativeModules`), which the app registers with `loadModules()` (see step 6). The override keeps the same `MyModuleProps` type:

```typescript
// byte-storefronts/brand-kfc/src/modules/MyModule/index.native.tsx
import type { MyModuleProps } from '@byte-storefronts/types'

const MyModuleKFC: React.FC<MyModuleProps> = ({ title, onPress }) => (
  // KFC-specific implementation
)

export default MyModuleKFC
```

### 5. Consume via orchestration

Resolve the active implementation (core or market override) with `getModule()`:

```typescript
import { getModule } from '@byte-storefronts/core-native-modules'
import { useStoreSelector } from '@byte-storefronts/core/globalState'

const MyOrchestrator: React.FC = () => {
  const data = useStoreSelector(selectMyData)
  const { MyModule } = getModule()

  return <MyModule title={data.title} onPress={() => {}} />
}
```

### 6. Wire overrides at app startup

Apps register the brand's overrides in `loadDependencies.ts` (not `App.tsx` — that file only mounts the brand root). `loadModules()` shallow-merges over the defaults:

```typescript
// apps/kfc-au-native-app/src/loadDependencies.ts
import { loadModules } from '@byte-storefronts/core-native/modules'
import { nativeModules, Navigation } from '@byte-storefronts/brand-kfc/native'

loadModules({ ...nativeModules, Navigation })
```

`App.tsx` only mounts the brand app (`<KFCNativeApp />` / TB equivalent) with the store created in `loadDependencies.ts`. Same pattern in `kfc-ca-native-app`.

## Screens

```typescript
// byte-storefronts/core-native/src/screens/MyScreen.tsx
import Screen from '../shared/components/Screen'
import { useAppNavigation } from '../shared/hooks/useAppNavigation'
import { useTranslation } from 'react-i18next'

export const MyScreen = () => {
  const { t } = useTranslation()
  const navigation = useAppNavigation()

  return (
    <Screen testID="my-screen">
      {/* content */}
    </Screen>
  )
}
```

Always use `useAppNavigation()` (typed) — not the raw `useNavigation()` hook. Inside the framework, import it from `../shared/hooks/useAppNavigation`; from a market app it is re-exported via `@byte-storefronts/core-native/shared`.

## Navigation

```typescript
import { createNativeStackNavigator } from '@react-navigation/native-stack'

const Stack = createNativeStackNavigator<MyStackParamList>()

export const MyStackNavigator = () => {
  const screenOptions = useStandardScreenOptions()
  return (
    <Stack.Navigator screenOptions={screenOptions}>
      <Stack.Screen name="MyScreen" component={MyScreen} />
    </Stack.Navigator>
  )
}
```

## DSC components & theming

`useTheme` and the theme types come from the package **root**, not a `/theme` subpath:

```typescript
import { Button, Text, Surface, TextInput, Card, useTheme } from '@byte-storefronts/dsc-native'
import type { DSCNativeTheme } from '@byte-storefronts/dsc-native'

const MyComponent = () => {
  const { themeTokens } = useTheme()
  return (
    <Surface style={{ padding: themeTokens.spacing200 }}>
      <Text variant="headlineMedium">Title</Text>
      <Button mode="contained" onPress={() => {}}>Continue</Button>
    </Surface>
  )
}
```

`useTheme()` returns a `DSCNativeTheme` (react-native-paper based) — `themeTokens` is one field alongside `themeName`, `themeVariant`, `themeAssets`, `componentsConfig`, `isRtlLayout`, and the Paper theme props. Always use `themeTokens.*` for spacing (`spacing200`), colors (`colorBackgroundFoundation`, `colorBackgroundPaper`, …), and typography — never hardcode values.

## Styling: platform differences & safe areas

```typescript
import { Platform, StyleSheet } from 'react-native'
import { useSafeAreaInsets } from 'react-native-safe-area-context'

const styles = StyleSheet.create({
  shadow: Platform.select({
    ios: { shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.1, shadowRadius: 4 },
    android: { elevation: 4 },
  }),
})

const MyScreen = () => {
  const insets = useSafeAreaInsets()
  return <View style={{ paddingTop: insets.top }}>{/* ... */}</View>
}
```

## Images

Always use `expo-image`, not the RN `Image` component:

```typescript
import { Image } from 'expo-image'

<Image source={{ uri }} style={styles.img} contentFit="cover" transition={200} placeholder={blurhash} />
```

## Lottie animations

`lottie-react-native` is a `catalog:` dependency of `brand-kfc`,
`dsc-native`, `core-native` and the native apps (not `brand-tb`). Compositions are plain JSON
`require`d as `AnimationObject` — either registered in the brand asset registry
(`brand-*/src/assets.native.ts` + `types/src/brand-assets/image.ts`) when shared,
or imported locally beside the component when it owns them.

```typescript
/* eslint-disable global-require, @typescript-eslint/no-require-imports */
import LottieView from 'lottie-react-native'
import type { AnimationObject } from 'lottie-react-native'

const animation = require('../../assets/images/thing.json') as AnimationObject
```

### `renderMode` is a correctness setting, not a performance dial

`renderMode` maps straight to a lottie-ios engine
(`lottie-react-native/ios/LottieReactNative/ContainerView.swift`):

| Prop | iOS engine | Use when |
|---|---|---|
| `"SOFTWARE"` | `.mainThread` | **Any composition containing text layers** — CPU-rendered, renders everything |
| `"HARDWARE"` | `.coreAnimation` | Shapes/paths only, and you have verified it on device |
| omitted | `.automatic` | Detects incompatibility and falls back to main thread |

**`"HARDWARE"` puts lottie-ios's `CompatibilityTracker` into abort mode.** On any
feature the Core Animation engine cannot render — text layers being the common
one — it fires `LottieLogger.assert`, which is a hard `SIGTRAP` on debug builds.
The app dies the moment the animation first displays. Unit tests pass, lint
passes, typecheck passes.

Before choosing `renderMode`, grep the composition for `"ty":5` (text layers). If
present, it is `SOFTWARE`. Assert the value in a test so nobody "optimises" it
back.

### Never use `autoPlay`

Play imperatively via ref. On Android `autoPlay` is started twice — by the JS
wrapper on ref capture and by the native prop manager on every prop commit — and
the second start cancels the first animator, killing playback and emitting a fake
`isCancelled: false` completion. `brand-kfc/src/native/components/SplashScreen/`
documents the full failure mode and the failsafe pattern.

```typescript
const ref = useRef<LottieView>(null)
useEffect(() => {
  if (active) ref.current?.play(startFrame, endFrame)
  else ref.current?.reset()
}, [active])
```

### Driving progress from a gesture

Wrap with `Animated.createAnimatedComponent(LottieView)` and feed
`animatedProps`. Verify on device — this is the least-proven part of the stack:

```typescript
const AnimatedLottieView = Animated.createAnimatedComponent(LottieView)
const animatedProps = useAnimatedProps(() => ({ progress: someShared.value }))
```

### Reading a composition before writing code

`fr` (frame rate), `ip`/`op` (in/out points), and per-layer `ip`/`op` tell you the
authored timing; align JS timers to it rather than duplicating it. Layer `ty:5`
is text, `ty:4` shape, `ty:1` solid, `ty:3` null/parent. Glyphs embedded in
`chars` mean no font file is needed. A composition whose final frame is empty
cannot be looped.

## Lists

Use `FlashList` for long lists (not `FlatList`):

```typescript
import { FlashList } from '@shopify/flash-list'

<FlashList
  data={items}
  renderItem={({ item }) => <ItemCard item={item} />}
  keyExtractor={item => item.id}
/>
```

## Loading & error states

```typescript
import LoadingOverlay from '../shared/components/LoadingOverlay'
import { ErrorBoundary } from 'react-error-boundary'
import ErrorFallback from '../shared/components/ErrorFallback'

const MyScreen = () => {
  const { data, isLoading } = useMyData()
  if (isLoading) return <LoadingOverlay />
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <Content data={data} />
    </ErrorBoundary>
  )
}
```

## Bottom sheets

`BottomDrawer` (in `byte-storefronts/core-native/src/shared/components/`) is a framework wrapper around the DSC `BottomSheet` — prefer it over wiring the raw DSC component yourself:

```typescript
import BottomDrawer from '../shared/components/BottomDrawer'

<BottomDrawer visible={isOpen} onDismiss={() => setOpen(false)} testID="my-sheet">
  <SheetContent />
</BottomDrawer>
```

## Performance

```typescript
// Memoize expensive components
export default React.memo(MyModule, (prev, next) => prev.id === next.id)

// Memoize derived data and callbacks
const processed = useMemo(() => items.map(transform), [items])
const handlePress = useCallback((id: string) => onPress(id), [onPress])
```

## Before you write new code

Before you write a new function, hook, component or saga, search for the event, API
call, field or base component it will use. Don't search only by name: a copy usually
has a different name from the original. Open the closest match.

- **It fits:** use it.
- **It needs a small option:** add the option if only this brand uses it. If other
  brands use it too, stop and ask the user.
- **It does not fit:** write the new one. Say in the MR description which original you
  checked and why it doesn't fit.

A few similar lines are fine. A repeated price calculation, tracking event or API call
is not.

## Testing

### Components

```typescript
import { render, fireEvent, waitFor } from '@testing-library/react-native'

describe('MyModule', () => {
  it('renders content', () => {
    const { getByText } = render(<MyModule title="Hello" onPress={jest.fn()} />)
    expect(getByText('Hello')).toBeTruthy()
  })

  it('calls onPress', () => {
    const onPress = jest.fn()
    const { getByTestId } = render(<MyModule title="Hello" onPress={onPress} />)
    fireEvent.press(getByTestId('my-module'))
    expect(onPress).toHaveBeenCalled()
  })

  it('shows content after load', async () => {
    const { getByTestId } = render(<MyScreen />)
    await waitFor(() => expect(getByTestId('content')).toBeTruthy())
  })
})
```

### Hooks

```typescript
import { renderHook, act } from '@testing-library/react-native'

describe('useMyFeature', () => {
  it('returns initial state', () => {
    const { result } = renderHook(() => useMyFeature())
    expect(result.current.isLoading).toBe(false)
  })

  it('updates state on action', async () => {
    const { result } = renderHook(() => useMyFeature())
    await act(async () => { await result.current.doSomething() })
    expect(result.current.data).toBeDefined()
  })
})
```

### Check that a new test can fail

After you write a test for a change, undo the change for a moment and run that spec.
The new test must fail. Then put the change back and run it again.

A test that only checks something is absent (`not.toHaveBeenCalled`,
`not.toHaveProperty`) must first show the case where it is present.

### Run tests

Scope jest to the spec files you changed — never to a whole package:

```bash
cd byte-storefronts/core-native && pnpm exec jest --coverage=false --maxWorkers=2 \
  src/path/to/MyModule.spec.tsx

# Fuzzy match on the file path instead of naming it:
cd byte-storefronts/core-native-modules && pnpm exec jest --coverage=false --maxWorkers=2 \
  --testPathPattern="MyModule"
```

Never run `pnpm --filter <pkg> test` or `turbo run test` locally. A bare package
run loads every spec in the package (core-native and brand-kfc each have
hundreds), and `turbo run test` parallelises that across packages — enough to
take the machine down. Native packages are the worst case: every worker pulls
in the full React Native dependency graph.

`--testPathPattern` is safe because it filters at file-discovery time. `-t` /
`--testNamePattern` is **not**: it filters tests *within* suites, so jest still
loads every spec file to enumerate test names. Always pass `--maxWorkers`
explicitly for scoped local runs (repo default is `JEST_MAX_WORKERS` or `50%`).

### What jest cannot catch

Green tests are not evidence a native change works. Jest renders against mocks,
so a prop value the native library rejects at runtime looks identical to a
correct one — the `renderMode` crash above passed tests, lint and typecheck, and
killed the app on first display.

Assume unverified whenever a change touches: a native module's props, animation
engines, gesture recognizers, or platform-specific rendering. Either run it (see
the `run-native-app` skill) or state plainly what remains unverified. Do not
present "tests pass" as confidence the feature works.

### E2E (Maestro)

Maestro smoke flows live under `apps/<app>-native-app-e2e/maestro/` (`kfc-au`, `kfc-ca`, `tb-au`, `tb-ca`, `tb-uk`). After native app or shared native changes, run the relevant smoke flow locally when practical (E2E can otherwise be left to CI).

Maestro handles taps and scrolls. It **cannot** drag-and-hold, and its
synthesised swipes may not activate custom RNGH `Pan` recognizers — check the
`native-e2e-maestro` skill before planning around it.

## Accessibility checklist

Every interactive element needs:

```typescript
<TouchableOpacity
  accessible
  accessibilityRole="button"
  accessibilityLabel="Select delivery location"
  accessibilityHint="Double tap to change your delivery address"
  testID="location-btn"
>
```

## Deep linking

`useBranch` (`byte-storefronts/core-native/src/linking/hooks/useBranch.ts`) is the Branch.io integration handler — it manages link state, permissions, and routing:

```typescript
import { useBranch } from '../linking/hooks/useBranch'

const MyComponent = () => {
  useBranch((params) => {
    if (params.productId) {
      navigation.navigate('ProductPage', { productId: params.productId })
    }
  })
}
```

## Common pitfalls

- Using the `@phdv/*` scope — it doesn't exist; everything is `@byte-storefronts/*`
- Importing `useTheme` from a `/theme` subpath — it's exported from `@byte-storefronts/dsc-native` root
- Creating a module without a type in `@byte-storefronts/types` first
- Using DSC-available components (`Text`, `Button`, `Card`, `Surface`) from `react-native` instead of `@byte-storefronts/dsc-native`
- Importing the internal module definition directly instead of resolving via `getModule()` / registering with `loadModules()`
- Forgetting safe area insets on screens with custom headers
- Using `useNavigation()` instead of typed `useAppNavigation()`
- Hardcoding pixel dimensions instead of using flex or theme tokens
- Ignoring Android back button / keyboard avoidance
- Using `FlatList` for long lists (use `FlashList` instead)
- Using the RN `Image` component (use `expo-image` instead)
- Setting Lottie `renderMode="HARDWARE"` on a composition with text layers (hard crash on iOS debug)
- Using Lottie `autoPlay` instead of an imperative `play()` (double-start on Android)
- Treating passing jest tests as verification of a native-side change
- Building a one-brand feature inside `core-native*` instead of `brand-kfc`/`brand-tb`
