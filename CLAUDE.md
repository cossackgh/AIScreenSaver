# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Screensaver is a React Native (Expo) cross-platform application that displays a fullscreen screensaver with a digital clock, weather widget, and rotating background images with smooth transition effects. Supports iOS, Android, and Web platforms with full localization (English/Russian).

## Essential Commands

### Development
```bash
# Start Expo development server
npm start
# or
expo start

# Start with dev client
npm run dev

# Platform-specific development
npm run android     # Run on Android
npm run ios         # Run on iOS
npm run web         # Run on web browser
```

### Linting
```bash
npm run lint        # Run ESLint
```

### Building
```bash
# Export builds (no native compilation)
npm run build:web         # Export web bundle to dist/
npm run build:android     # Export Android bundle to dist/
npm run build:all         # Build both platforms

# Create native APK (requires Android SDK and Java)
npm run build:android:apk # Build APK in android/app/build/outputs/
```

### Project Reset
```bash
npm run reset-project     # Move starter code to app-example/, create blank app/
```

## Architecture

### Application Structure

**Expo Router (File-Based Routing)**
- [app/_layout.tsx](app/_layout.tsx) - Root stack navigator, theme provider setup
- [app/index.tsx](app/index.tsx) - Main entry point with toggle between ScreensaverScreen and SettingsScreen
- [app/(tabs)/](app/(tabs)/) - Tab navigation (currently unused, future expansion)

**Navigation Pattern**: Single toggle state (`showSettings`) switches between two screens. No tab navigation actively used.

### Core Components

**Screensaver Components** ([components/screensaver/](components/screensaver/))

1. **ScreensaverScreen.tsx** - Main container component
   - Loads settings from AsyncStorage on mount
   - Composes DigitalClock, WeatherWidget, BackgroundSlider
   - Handles screen dimensions and orientation (landscape vs portrait layout)
   - Manages keep-awake functionality
   - Layout switches: landscape uses flex-direction row, portrait uses column

2. **DigitalClock.tsx** - Time display
   - Updates every 1 second via setInterval
   - Formats: 12h/24h with optional seconds and AM/PM
   - Shows localized date below time
   - Configurable: font size (100-400px), color, opacity

3. **WeatherWidget.tsx** - Weather display
   - Fetches from OpenWeatherMap API (or mock data fallback)
   - Supports multiple cities (up to 5), cycles through them
   - Auto-location when city set to 'auto'
   - Updates every 30 minutes
   - Shows current weather + 5-day forecast
   - Fully localized weather descriptions

4. **BackgroundSlider.tsx** - Background image rotation
   - Supports transitions: fade, slide, zoom, flip
   - Preloads images before display
   - Configurable interval (1-30 minutes)
   - Sequential or random order
   - Multi-source support (Picsum, GitHub, custom APIs)

**Settings Components** ([components/settings/](components/settings/))

1. **SettingsScreen.tsx** - Comprehensive configuration UI
   - Organized into collapsible sections
   - Time & Date: format, language, display options
   - Appearance: font sizes, colors, opacity
   - Weather: API key, cities, units, forecast settings
   - Background: repository URL, transitions, intervals
   - General: keep screen on toggle
   - Add/remove cities with modal dialog
   - Real-time updates via `updateSetting()`

### Service Layer

**[services/settingsService.ts](services/settingsService.ts)**
- Persistence layer for AsyncStorage
- Key: `'screensaver_settings'`
- Methods: `getSettings()`, `saveSettings()`, `resetToDefaults()`
- Auto-merges defaults with user settings for backward compatibility

**[services/weatherService.ts](services/weatherService.ts)**
- OpenWeatherMap API integration
- API key from app.json extras: `Constants.expoConfig?.extra?.OPENWEATHERMAP_API_KEY`
- Methods:
  - `getCurrentLocation()` - Get GPS coordinates
  - `getWeatherByCity(city)` - Fetch by city name
  - `getWeatherByLocation(lat, lon)` - Fetch by coordinates
  - `getWeatherIconUrl(iconCode)` - Icon URL constructor
- **Fallback**: Returns realistic mock data when API unavailable

**[services/imageService.ts](services/imageService.ts)**
- Multi-source image loading
- Repository types: Picsum, GitHub, Local, Custom API
- Methods:
  - `getImagesFromRepository(repoUrl)` - Auto-detect type and load
  - `detectRepositoryType(url)` - URL → repository type
  - `preloadImage()` / `preloadImages()` - Async image loading
- Platform-aware: handles CORS for web, different fetch behavior
- **Fallback**: Returns Picsum images on any error

### State Management

**Context Pattern** ([contexts/SettingsContext.tsx](contexts/SettingsContext.tsx))
- Provides: `settings`, `updateSettings()`, `resetSettings()`, `loading`
- Settings loaded eagerly on app mount
- All updates automatically persisted to AsyncStorage
- Hook: `useSettings()` for consuming components

**Persistence Strategy**
- Single JSON blob in AsyncStorage
- No versioning or migration system
- Defaults merged on load for missing keys
- Auto-detect system language and temperature unit on first load

### Type Definitions

**[types/index.ts](types/index.ts)** - All TypeScript interfaces:
- `Settings` - Complete settings schema (60+ properties)
- `WeatherData` - Current weather + forecast array
- `ForecastDay` - Single forecast entry
- `BackgroundImage` - Image metadata with load state
- `TransitionEffect` - Union type for transitions
- `TemperatureUnit` - 'celsius' | 'fahrenheit'
- `TimeFormat` - '12h' | '24h'
- `DateFormat` - 'DD/MM/YYYY' | 'MM/DD/YYYY' | 'YYYY-MM-DD'

### Utilities

**[utils/localization.ts](utils/localization.ts)**
- Bilingual translations (English/Russian)
- Functions:
  - `getTranslation(lang, key)` - Get translated string
  - `formatDate(date, format, language)` - Locale-aware formatting
  - `formatDayOfWeek(dayIndex, language)` - Day names
  - `convertTemperature(temp, targetUnit)` - C ↔ F conversion
  - `formatTemperature(temp, unit, language)` - Add unit symbol
  - `getSystemLanguage()` - Detect device locale
  - `getSystemTemperatureUnit()` - Detect region preference

**[utils/keepAwakeUtils.ts](utils/keepAwakeUtils.ts)**
- Platform-safe wrapper for expo-keep-awake
- Methods: `activate()`, `deactivate()`, `isSupported()`
- Web platform: returns false, no-ops

**[constants/config.ts](constants/config.ts)**
- App-wide constants
- Configurations: `WEATHER_CONFIG`, `IMAGE_CONFIG`, `THEME_CONFIG`, `ANIMATION_CONFIG`
- Storage keys, default values

### Configuration Files

**[tsconfig.json](tsconfig.json)**
- Extends `expo/tsconfig.base`
- Strict mode enabled
- Path alias: `@/*` → project root
- Includes `.expo/types` for Expo SDK types

**[app.json](app.json)**
- Expo configuration
- Package: `com.anonymous.aiscreensaver`
- New Architecture enabled
- Plugins: expo-router, expo-splash-screen, expo-localization
- **Important**: OpenWeatherMap API key stored in `extra.OPENWEATHERMAP_API_KEY`
- Web output: static build with Metro bundler

**[package.json](package.json)**
- Module system: ES modules (`"type": "module"`)
- Key dependencies: React 19.0.0, React Native 0.79.5, Expo ~53.0.20
- Locked versions for stability

## Development Patterns

### Component Patterns
- **Functional components with hooks only** (no class components)
- `useState` for local UI state
- `useEffect` for side effects (API calls, timers)
- `useCallback` for memoized callbacks
- Cleanup functions in useEffect for intervals/listeners

### Error Handling
- Try/catch blocks with console logging
- Console logs prefixed with emojis for visibility (🌤️, 💾, ✅, ❌)
- Graceful degradation: fallback to mock data (weather) or Picsum (images)
- No error boundaries currently implemented

### Platform-Specific Code
- Use `Platform.OS` checks for conditional behavior
- Web platform: different fetch headers, CORS handling, disabled keep-awake
- Test on all platforms when making core changes

### Styling Conventions
- StyleSheet.create() for all component styles
- Theme colors from [constants/Colors.ts](constants/Colors.ts)
- Text shadows for readability over images
- Responsive design with dimension calculations

### API Integration
- API keys from `Constants.expoConfig?.extra?.[KEY_NAME]`
- Never hardcode API keys in components
- Always provide fallback/mock data
- Network error handling with user-friendly messages

## Key Development Notes

### When Working With Settings
1. Settings are typed in [types/index.ts](types/index.ts)
2. Defaults defined in [services/settingsService.ts](services/settingsService.ts)
3. Update both SettingsScreen UI and type definition when adding new settings
4. All settings auto-persist on update via SettingsContext
5. No need to manually call save, context handles it

### When Adding New Features
1. Keep features optional via settings toggles
2. Ensure graceful degradation if feature unavailable
3. Add localized strings to [utils/localization.ts](utils/localization.ts)
4. Test on web, iOS, and Android platforms
5. Consider screen orientation (portrait/landscape layouts)

### When Working With Images
1. Image sources defined by repository URL in settings
2. Service auto-detects type: Picsum, GitHub, Custom API
3. Always preload images before displaying
4. Handle CORS for web platform (mode: 'cors')
5. Fallback to Picsum on any error

### When Working With Weather
1. Real API requires key in app.json extras
2. Mock data provides realistic fallback
3. Updates every 30 minutes automatically
4. Supports auto-location ('auto') or manual city names
5. Multiple cities cycle through on interval

### Localization Requirements
- All user-facing text must support English and Russian
- Add translation keys to [utils/localization.ts](utils/localization.ts)
- Use `getTranslation(settings.language, 'key')` for strings
- Date/temperature formatting uses locale-aware functions
- Weather descriptions auto-translate via OpenWeatherMap

## Testing Workflow

Since there are no automated tests, manual testing checklist:

1. **Settings Persistence**: Change settings → close app → reopen → verify persistence
2. **Weather Updates**: Test with real API key and 'auto' location, then manual city
3. **Image Transitions**: Test all transition effects (fade, slide, zoom, flip)
4. **Orientation**: Rotate device/resize window, verify layout adapts
5. **Platform Testing**: Test on iOS, Android, and web for each feature
6. **Error Cases**: Test with invalid API key, offline mode, invalid image URLs
7. **Localization**: Toggle language, verify all UI elements translate

## Common Development Tasks

### Add a New Setting
1. Add property to `Settings` interface in [types/index.ts](types/index.ts)
2. Add default value in `getDefaultSettings()` in [services/settingsService.ts](services/settingsService.ts)
3. Add UI control in [components/settings/SettingsScreen.tsx](components/settings/SettingsScreen.tsx)
4. Add translation keys if user-facing in [utils/localization.ts](utils/localization.ts)
5. Use setting in relevant component via `useSettings()` hook

### Add a New Image Source Type
1. Add type detection logic in `detectRepositoryType()` in [services/imageService.ts](services/imageService.ts)
2. Implement loading logic in `getImagesFromRepository()`
3. Ensure CORS handling for web platform
4. Test with sample URLs
5. Document URL format in settings help text

### Add a New Transition Effect
1. Add type to `TransitionEffect` union in [types/index.ts](types/index.ts)
2. Implement animation in [components/screensaver/BackgroundSlider.tsx](components/screensaver/BackgroundSlider.tsx)
3. Add option to transition picker in [components/settings/SettingsScreen.tsx](components/settings/SettingsScreen.tsx)
4. Add translation key for effect name
5. Test smooth performance on all platforms

### Debug Layout Issues
1. Check orientation handling in [components/screensaver/ScreensaverScreen.tsx](components/screensaver/ScreensaverScreen.tsx) (lines ~170-200)
2. Verify flex-direction changes: landscape (row) vs portrait (column)
3. Test on actual devices, not just simulators
4. Check text shadow visibility over images
5. Verify responsive font sizes scale correctly

## Important Gotchas

1. **API Key Exposure**: OpenWeatherMap key in app.json is visible in builds. For production, use environment variables and build secrets.

2. **AsyncStorage Limits**: Settings stored as single JSON blob. May hit size limits if adding large data (images, etc). Consider splitting or using separate keys.

3. **No Migration System**: When changing settings schema, old installations may break. Add migration logic in settingsService if breaking changes needed.

4. **Image Preloading**: Always preload before displaying to avoid flicker. BackgroundSlider handles this but custom implementations must do same.

5. **Platform.OS Checks**: Web platform has different capabilities. Always check platform before using native-only features (keep-awake, haptics, etc).

6. **Interval Cleanup**: Components using setInterval must cleanup in useEffect return function. Missing cleanup causes memory leaks.

7. **CORS on Web**: External image sources may block loading on web. Use `mode: 'cors'` in fetch and ensure source allows cross-origin.

8. **Weather Mock Data**: If API key missing/invalid, service silently falls back to mock data. May confuse during debugging. Check console logs.

9. **Expo Router Caching**: Hot reload may not reflect routing changes. Fully restart dev server if routing seems broken.

10. **Language Detection**: First launch auto-detects language. Manual change required to override. No language switcher in app UI (only in settings).
