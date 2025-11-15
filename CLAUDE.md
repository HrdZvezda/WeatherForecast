# CLAUDE.md - Weather Forecast App

## Project Overview

This is a comprehensive weather forecast web application built with React and Vite. It provides real-time weather data, 5-day forecasts, hourly predictions, and air quality information using the OpenWeatherMap API. The app features bilingual support (English/Chinese), location-based weather detection, and favorite city management.

**Live Demo**: [https://hrdzvezda.github.io/WeatherForecast/](https://hrdzvezda.github.io/WeatherForecast/)

---

## Tech Stack

### Core Technologies
- **React 19.1.0** - UI framework with latest features
- **Vite 7.0.4** - Fast build tool and dev server
- **JavaScript (ES6+)** - Modern JavaScript with modules

### UI & Styling
- **Tailwind CSS 4.1.12** - Utility-first CSS framework
- **CSS3** - Custom styles with backdrop-filter, media queries
- **lucide-react 0.540.0** - Icon library for weather icons
- **Font Awesome 6.7.2** - Additional icon support

### Data & Charts
- **Recharts 3.1.0** - Chart library for temperature and rainfall visualization
- **OpenWeatherMap API** - Weather data provider (current, forecast, air quality)

### Other Libraries
- **@react-spring/web 10.0.1** - Animation library
- **ESLint 9.30.1** - Code quality and linting
- **gh-pages 6.3.0** - GitHub Pages deployment

---

## Repository Structure

```
WeatherForecast/
├── src/
│   ├── components/
│   │   ├── Bg-Icon/           # Weather background and icons
│   │   │   └── WeatherIcon.jsx
│   │   ├── Data/              # Data management and utilities
│   │   │   ├── Constant.jsx       # App configuration constants
│   │   │   ├── WeatherAPI.jsx     # API service class
│   │   │   ├── WeatherData.jsx    # Weather data custom hooks
│   │   │   ├── AutoRefresh.jsx    # Auto-refresh functionality
│   │   │   ├── GetLocation.jsx    # Geolocation hook
│   │   │   ├── LocalStorage.jsx   # LocalStorage utilities
│   │   │   ├── CurrentTime.jsx    # Time display utilities
│   │   │   └── Helpers.jsx        # Helper functions
│   │   ├── Forecast/          # Forecast display components
│   │   │   ├── UIHourlyForecast.jsx
│   │   │   └── ForecastFiveDay.jsx
│   │   ├── Navbar/            # Navigation components
│   │   │   ├── NAV.jsx
│   │   │   └── Search.jsx
│   │   ├── WeatherCard/       # Weather display components
│   │   │   ├── MainWeather.jsx
│   │   │   ├── WeatherHighlights.jsx
│   │   │   ├── WeatherTempChart.jsx
│   │   │   └── Collection.jsx     # Favorites management
│   │   └── i18n/              # Internationalization
│   │       ├── I18nContext.jsx    # Custom i18n context
│   │       ├── Translation.jsx    # Translation strings
│   │       └── LanguageSwitcher.jsx
│   ├── App.jsx                # Main application component
│   ├── App.css                # App-level styles
│   ├── main.jsx               # Application entry point
│   └── index.css              # Global styles
├── index.html                 # HTML entry point
├── package.json               # Dependencies and scripts
├── vite.config.js             # Vite configuration
├── eslint.config.js           # ESLint configuration
└── README.md                  # Project documentation (Chinese)
```

---

## Architecture & Design Patterns

### Component Organization

The app follows a **feature-based component structure**:

1. **Data Management** (`components/Data/`)
   - Centralized data fetching, state management, and utilities
   - Custom hooks for reusable logic
   - API service layer pattern

2. **UI Components** (Forecast, Navbar, WeatherCard, Bg-Icon)
   - Presentational components focused on display
   - Receive data via props from parent components
   - Minimal internal state

3. **Cross-cutting Concerns** (`components/i18n/`)
   - Shared functionality via React Context
   - Provider pattern for global state

### State Management

The app uses **React Hooks** and **Context API** instead of external state management libraries:

- **useState/useEffect** - Local component state
- **Custom Hooks** - Reusable stateful logic (see Custom Hooks section)
- **Context API** - Global state for i18n
- **LocalStorage** - Persistent storage for favorites and preferences

### Data Flow

```
User Action → App.jsx (state) → Custom Hooks → API Calls → State Update → UI Re-render
                ↓
            Context Providers (i18n)
                ↓
            Child Components
```

---

## Key Files & Their Roles

### Core Application Files

#### `src/main.jsx`
- Application entry point
- Sets up React root with StrictMode
- Wraps app with I18nProvider for internationalization

#### `src/App.jsx`
- Main orchestrator component
- Manages global state (city, query, favorites, etc.)
- Coordinates data fetching and updates
- Handles auto-location on initialization
- Contains comprehensive useEffect hooks for state synchronization

**Key State Variables**:
- `city` - Current search input
- `query` - Active search query (can be city name or {lat, lon} object)
- `weather` - Current weather data
- `forecast` - 5-day forecast data
- `hourlyForecast` - Hourly predictions
- `favorites` - User's saved cities
- `airQuality` - Air quality index data
- `isAutoRefresh` - Auto-refresh toggle
- `showCollection` - Favorites panel visibility

### Configuration & Constants

#### `src/components/Data/Constant.jsx`
Centralized configuration file containing:
- `API_KEY` - OpenWeatherMap API key (from environment)
- `AUTO_REFRESH_INTERVAL` - 180000ms (3 minutes)
- `DEFAULT_CITY` - 'banqiao'
- `WEATHER_BASE_URL` - API base URL
- `STORAGE_KEYS` - LocalStorage key names
- `ERROR_MESSAGES` - User-facing error messages (in Chinese)

### API Service Layer

#### `src/components/Data/WeatherAPI.jsx`
API service class with static methods:
- `fetchWeatherByCity(city, lang)` - Get weather by city name
- `fetchWeatherByCoords(lat, lon, lang)` - Get weather by coordinates
- `fetchAirQualityByCoords(lat, lon)` - Get air quality data
- `fetchForecastByCity(city, lang)` - Get forecast by city
- `fetchForecastByCoords(lat, lon, lang)` - Get forecast by coordinates
- `makeRequest(url)` - Generic fetch wrapper with error handling

**Response Format**: `{ success: boolean, data?: any, error?: string }`

### Custom Hooks

The app extensively uses custom hooks for reusable logic:

#### Weather Data Hooks (`src/components/Data/WeatherData.jsx`)
- `useWeatherData()` - Fetches current weather data
- `useCurrentTemp(query, apiKey)` - Gets current temperature
- `useForecast(query, apiKey)` - Fetches 5-day forecast
- `useHourlyForecast(query, apiKey)` - Fetches hourly predictions

#### Utility Hooks
- `useGetlocation()` (`src/components/Data/GetLocation.jsx`) - Geolocation API wrapper
- `useFavorites()` (`src/components/WeatherCard/Collection.jsx`) - Favorites management
- `useAutoRefresh(callback, deps, enabled)` (`src/components/Data/AutoRefresh.jsx`) - Auto-refresh timer

### Internationalization (i18n)

#### `src/components/i18n/I18nContext.jsx`
Custom i18n implementation (not using i18next):

**Features**:
- Automatic browser language detection
- Persistent language preference (LocalStorage)
- Template string interpolation support (`{{key}}`)
- Weather description translation
- Date/time formatting per locale
- Weekday localization

**API**:
```javascript
const {
  currentLanguage,      // 'en' | 'zh'
  switchLanguage,       // (lang) => void
  t,                    // (key, params, default) => string
  translateWeather,     // (englishDesc) => string
  formatDateTime,       // (date, options) => string
  getWeekday,          // (dayIndex, format) => string
  getApiLanguage,      // () => 'en' (API always uses English)
  availableLanguages   // ['en', 'zh']
} = useI18n()
```

**Translation Keys**: Nested object structure in `Translation.jsx`
Example: `t('forecast.title')` → "Weather Forecast" or "天氣預報"

---

## Development Workflows

### Environment Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/HrdZvezda/WeatherForecast.git
   cd WeatherForecast
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root:
   ```env
   VITE_WEATHER_API_KEY=your_openweathermap_api_key
   ```

   Get your API key from [OpenWeatherMap](https://openweathermap.org/api)

4. **Start development server**
   ```bash
   npm run dev
   ```
   App runs at `http://localhost:5173`

### Available Scripts

```json
{
  "dev": "vite",                    // Start dev server
  "build": "vite build",            // Build for production
  "lint": "eslint .",               // Run ESLint
  "preview": "vite preview",        // Preview production build
  "predeploy": "npm run build",     // Pre-deploy hook
  "deploy": "gh-pages -d dist"      // Deploy to GitHub Pages
}
```

### Build Configuration

#### `vite.config.js`
```javascript
{
  base: '/WeatherForecast/',  // GitHub Pages subdirectory
  plugins: [react()]
}
```

**Important**: The `base` path is set for GitHub Pages deployment. For local development or different hosting, this may need adjustment.

### Code Quality

#### `eslint.config.js`
- Uses modern flat config format
- React Hooks rules enabled
- React Refresh for HMR
- Custom rule: `no-unused-vars` ignores uppercase/underscore variables
- ECMAScript 2020+ syntax support

### Deployment

The app is configured for **GitHub Pages** deployment:

1. **Build the app**
   ```bash
   npm run build
   ```

2. **Deploy to GitHub Pages**
   ```bash
   npm run deploy
   ```

3. **Verify deployment**
   Visit: `https://<username>.github.io/WeatherForecast/`

---

## Code Conventions & Best Practices

### Naming Conventions

1. **Components**: PascalCase with descriptive names
   - `MainWeather.jsx`, `ForecastFiveDay.jsx`

2. **Custom Hooks**: `use` prefix + camelCase
   - `useWeatherData()`, `useGetlocation()`, `useFavorites()`

3. **Files**: Match component/hook name
   - Component: `WeatherIcon.jsx` exports `WeatherIcon`
   - Hook file: `GetLocation.jsx` exports `useGetlocation`

4. **Constants**: SCREAMING_SNAKE_CASE
   - `APP_CONFIG`, `API_KEY`, `STORAGE_KEYS`

5. **Variables**: camelCase
   - `currentLanguage`, `isAutoRefresh`, `weatherData`

### File Organization

- **One component per file** (except small related components)
- **Group by feature**, not by type (components/Data/, not components/hooks/)
- **Co-locate related code** (hooks with components that use them)
- **Separate concerns**: API logic in `WeatherAPI.jsx`, config in `Constant.jsx`

### React Patterns

1. **Hooks Usage**
   ```javascript
   // Custom hook pattern
   export function useWeatherData() {
     const [weather, setWeather] = useState(null)
     const [loading, setLoading] = useState(false)
     const [error, setError] = useState(null)

     const fetchWeather = async (query) => { /* ... */ }

     return { weather, loading, error, fetchWeather }
   }
   ```

2. **Component Structure**
   ```javascript
   function ComponentName() {
     // 1. State declarations
     // 2. Custom hooks
     // 3. Event handlers
     // 4. useEffect hooks
     // 5. Render logic
   }
   ```

3. **Props Destructuring**
   - Prefer destructuring in function parameters
   - Use default values when applicable

4. **Context Usage**
   - Use custom hook (`useI18n()`) instead of direct `useContext()`
   - Throw error if used outside provider

### API Integration

1. **Query Flexibility**
   - `query` can be a string (city name) or object `{lat, lon}`
   - Check type before making API calls:
     ```javascript
     if (typeof query === 'object') {
       // Use coords API
     } else {
       // Use city name API
     }
     ```

2. **Error Handling**
   - Always use try-catch in API calls
   - Return consistent format: `{ success, data?, error? }`
   - Display user-friendly error messages

3. **API Key Management**
   - Never commit API keys
   - Use environment variables: `import.meta.env.VITE_*`
   - Document required env vars in README

### State Management

1. **Lifting State Up**
   - Global state in `App.jsx`
   - Pass down via props or context
   - Callbacks for state updates

2. **Effect Dependencies**
   - Always declare all dependencies
   - Use callback functions to avoid stale closures
   - Clean up timers and subscriptions

3. **LocalStorage Sync**
   - Save on state change (useEffect)
   - Load on initialization
   - Handle JSON parse errors

### Styling

1. **Tailwind CSS First**
   - Use utility classes for most styling
   - Custom CSS for complex layouts

2. **CSS Organization**
   - Global styles in `index.css`
   - Component styles in `App.css` or component-specific CSS
   - Use BEM-like class names for custom CSS

3. **Responsive Design**
   - Mobile-first approach
   - Use Tailwind breakpoints
   - Test on multiple screen sizes

### Comments & Documentation

1. **Language**: Comments are in **Traditional Chinese (繁體中文)**
   - This is the project convention
   - AI assistants should maintain this when adding comments

2. **Comment Style**
   ```javascript
   // Section comments (Chinese)
   // ===== State Management =====

   // Inline explanations (Chinese)
   // 檢查是否有地理位置 API

   // Code explanations (Chinese)
   // 先清空，避免上一筆殘留
   ```

3. **When to Comment**
   - Complex logic or algorithms
   - Non-obvious design decisions
   - Section separators in large files
   - TODOs and FIXMEs

### Error Handling

1. **User-Facing Errors**
   - Display in UI with clear messages
   - Use error states in components
   - Provide recovery actions (retry, fallback)

2. **Development Errors**
   - Log to console in development
   - Use console.warn for missing translations
   - Use console.error for critical issues

3. **Fallback Strategies**
   - Default city on location error
   - Original text if translation missing
   - Graceful degradation for missing data

---

## Common Tasks & How-To

### Adding a New Component

1. **Create component file** in appropriate directory
   ```javascript
   // src/components/Feature/NewComponent.jsx
   import React from 'react'

   export default function NewComponent({ prop1, prop2 }) {
     return (
       <div className="new-component">
         {/* JSX */}
       </div>
     )
   }
   ```

2. **Import and use** in parent component
   ```javascript
   import NewComponent from './components/Feature/NewComponent.jsx'
   ```

3. **Add styles** (Tailwind or CSS)

### Adding a New Custom Hook

1. **Create hook file** in `src/components/Data/`
   ```javascript
   // src/components/Data/UseNewFeature.jsx
   import { useState, useEffect } from 'react'

   export function useNewFeature() {
     const [state, setState] = useState(null)

     // Hook logic

     return { state, otherValues }
   }
   ```

2. **Use in component**
   ```javascript
   import { useNewFeature } from './components/Data/UseNewFeature.jsx'

   function Component() {
     const { state } = useNewFeature()
   }
   ```

### Adding a New Translation

1. **Open** `src/components/i18n/Translation.jsx`

2. **Add keys to both languages**
   ```javascript
   export const translations = {
     en: {
       newSection: {
         title: 'New Title',
         description: 'Description'
       }
     },
     zh: {
       newSection: {
         title: '新標題',
         description: '描述'
       }
     }
   }
   ```

3. **Use in component**
   ```javascript
   const { t } = useI18n()
   return <h1>{t('newSection.title')}</h1>
   ```

### Adding a New API Endpoint

1. **Add method to** `WeatherAPI` class
   ```javascript
   static async fetchNewData(param) {
     const url = `https://api.openweathermap.org/data/2.5/new?param=${param}&appid=${API_KEY}`
     return this.makeRequest(url)
   }
   ```

2. **Create custom hook** (optional)
   ```javascript
   export function useNewData(param) {
     const [data, setData] = useState(null)

     useEffect(() => {
       const fetchData = async () => {
         const { success, data } = await WeatherAPI.fetchNewData(param)
         if (success) setData(data)
       }
       fetchData()
     }, [param])

     return data
   }
   ```

### Adding to Favorites System

The favorites system uses LocalStorage and a custom hook:

```javascript
// In component
const { favorites, addFavorite, removeFavorite, isFavorite } = useFavorites()

// Add current weather to favorites
const handleAdd = () => {
  if (weather) {
    addFavorite(weather)
  }
}

// Remove by city name
const handleRemove = (cityName) => {
  removeFavorite(cityName)
}

// Check if city is favorited
const isFav = isFavorite(weather?.name)
```

---

## Important Considerations for AI Assistants

### When Making Changes

1. **Preserve Language Conventions**
   - Keep comments in Traditional Chinese
   - Maintain existing code structure
   - Follow established patterns

2. **Test Thoroughly**
   - Run `npm run dev` to test locally
   - Check for console errors
   - Test API calls with valid/invalid inputs
   - Verify responsive design

3. **Environment Variables**
   - Never expose API keys
   - Update `.env.example` if adding new vars
   - Document env requirements

4. **Dependencies**
   - Check compatibility before adding new packages
   - Update `package.json` and run `npm install`
   - Document breaking changes

5. **Git Workflow**
   - Work on feature branch: `claude/claude-md-*`
   - Commit with descriptive messages (can be in English)
   - Push to designated branch only

### Common Pitfalls to Avoid

1. **Query Type Confusion**
   - `query` can be string OR object `{lat, lon}`
   - Always check type before using
   - Handle both cases in API calls

2. **State Update Timing**
   - Don't assume immediate state updates
   - Use callback form for state updates based on previous state
   - Be careful with useEffect dependencies

3. **LocalStorage Limitations**
   - Data is stored as strings (JSON.stringify/parse)
   - Has size limits (~5-10MB)
   - Handle parse errors gracefully

4. **API Rate Limits**
   - OpenWeatherMap has rate limits
   - Implement debouncing for search
   - Use auto-refresh wisely (3 min interval)

5. **Timezone Handling**
   - Weather data includes timezone offset (`weather.timezone`)
   - Use for displaying local time in different cities
   - Don't confuse with browser timezone

### Testing Checklist

Before committing changes:

- [ ] Code runs without errors (`npm run dev`)
- [ ] ESLint passes (`npm run lint`)
- [ ] Builds successfully (`npm run build`)
- [ ] API calls work (test with valid API key)
- [ ] Geolocation works (allow browser permission)
- [ ] Favorites add/remove functionality
- [ ] Language switching (EN/ZH)
- [ ] Responsive on mobile and desktop
- [ ] Error states display correctly
- [ ] No console errors or warnings
- [ ] Comments added in Chinese where needed

---

## API Reference

### OpenWeatherMap API Endpoints Used

1. **Current Weather**
   - By city: `GET /weather?q={city}&appid={key}&units=metric`
   - By coords: `GET /weather?lat={lat}&lon={lon}&appid={key}&units=metric`

2. **5-Day Forecast**
   - By city: `GET /forecast?q={city}&appid={key}&units=metric`
   - By coords: `GET /forecast?lat={lat}&lon={lon}&appid={key}&units=metric`

3. **Air Quality**
   - By coords: `GET /air_pollution?lat={lat}&lon={lon}&appid={key}`

### Response Structures

**Weather Response**:
```javascript
{
  name: string,           // City name
  main: {
    temp: number,         // Temperature in Celsius
    feels_like: number,   // Feels like temperature
    humidity: number,     // Humidity percentage
    pressure: number      // Atmospheric pressure
  },
  weather: [{
    description: string,  // Weather description
    icon: string         // Icon code
  }],
  wind: {
    speed: number,       // Wind speed
    deg: number         // Wind direction
  },
  sys: {
    sunrise: number,    // Sunrise timestamp
    sunset: number      // Sunset timestamp
  },
  coord: {
    lat: number,
    lon: number
  },
  timezone: number      // Timezone offset in seconds
}
```

**Forecast Response**:
```javascript
{
  list: [{
    dt: number,          // Forecast timestamp
    main: { temp, ... },
    weather: [{ ... }],
    pop: number,         // Probability of precipitation
    rain?: { '3h': number }
  }]
}
```

**Air Quality Response**:
```javascript
{
  list: [{
    main: {
      aqi: number        // Air Quality Index (1-5)
    },
    components: {
      co: number,
      no2: number,
      o3: number,
      pm2_5: number,
      pm10: number
    }
  }]
}
```

---

## Troubleshooting

### Common Issues

**1. API Key Error**
```
❗ 無法獲取天氣資料，請稍後再試
```
- Check `.env` file exists
- Verify `VITE_WEATHER_API_KEY` is set
- Confirm API key is valid on OpenWeatherMap

**2. Build Fails**
- Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version compatibility
- Review build errors in console

**3. Geolocation Not Working**
- Ensure HTTPS (HTTP doesn't support geolocation)
- Check browser permissions
- Fallback to default city should trigger

**4. LocalStorage Full**
- Clear browser data
- Reduce favorites count
- Check for data leaks

**5. Deployment Issues**
- Verify `base` path in `vite.config.js`
- Check GitHub Pages settings
- Ensure `gh-pages` branch exists

---

## Resources

### Documentation
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Recharts](https://recharts.org/)
- [OpenWeatherMap API](https://openweathermap.org/api)

### Project Links
- **Repository**: https://github.com/HrdZvezda/WeatherForecast
- **Live App**: https://hrdzvezda.github.io/WeatherForecast/
- **Issues**: https://github.com/HrdZvezda/WeatherForecast/issues

---

## Change Log

### Latest Updates (Based on Recent Analysis)
- Custom i18n implementation with browser detection
- Auto-refresh functionality (3-minute interval)
- Geolocation on app initialization
- Air quality integration
- Favorites management with LocalStorage
- Responsive design improvements
- React 19 migration
- Tailwind CSS 4 upgrade

---

## Contact & Contribution

For questions, issues, or contributions:
1. Open an issue on GitHub
2. Fork and submit pull requests
3. Follow the code conventions outlined in this document

**Remember**: This project uses Traditional Chinese (繁體中文) for comments and user-facing messages. Please maintain this convention when contributing.
