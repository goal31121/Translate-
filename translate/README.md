
Node.js module for Next.js with localization and Zustand state management.

- ✅ Simple localization for React/Next.js apps
- ✅ Translation management with Zustand
- ✅ Support for nested translation keys
- ✅ Argument replacement in translation strings
- ✅ `useLocale` and `useTranslations` hooks
- ✅ `TranslateProvider` component for initialization

## Installation

```bash
$ npm install @makstashkevich/translate
# or
$ yarn add @makstashkevich/translate
```

## Usage

### Initialization with `TranslateProvider`

To use the plugin, wrap your application in `TranslateProvider` and pass it `defaultLocale` (default language) and `translations` (object with translations).

```jsx
import { TranslateProvider } from '@makstashkevich/translate'

const translations = {
  en: {
    common: {
      hello: 'Hello, {name}!',
      welcome: 'Welcome!'
    }
  },
  ru: {
    common: {
      hello: 'Hello, {name}!',
      welcome: 'Welcome!'
    }
  }
}
// import enLocale from '@/locales/en.json';
// import ruLocale from '@/locales/ru.json';
// const translations = {
//   en: enLocale,
//   ru: ruLocale,
// };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <TranslateProvider defaultLocale="en" translations={translations}>
          {children}
        </TranslateProvider>
      </body>
    </html>
  )
}
```

### `useLocale` Hook

Use the `useLocale` hook to get the current language and the `setLocale` function to change it.

```jsx
import { useLocale, setLocale } from '@makstashkevich/translate'

const LanguageSwitcher = () => {
  const locale = useLocale()

  const handleChangeLanguage = newLocale => {
    setLocale(newLocale)
  }

  return (
    <div>
      Current language: {locale}
      <button onClick={() => handleChangeLanguage('en')}>English</button>
      <button onClick={() => handleChangeLanguage('ru')}>Russian</button>
    </div>
  )
}
```

### `translate` function (or `t`)

```jsx
import { translate, t } from '@makstashkevich/translate'

const MyComponent = () => {
  const userName = 'World'

  return (
    <div>
      <p>{translate('common.hello', { name: userName })}</p>
      <p>{t('common.welcome')}</p>
    </div>
  )
}
```


```jsx
import { useTranslations } from '@makstashkevich/translate'

const DebugTranslations = () => {
  const allTranslations = useTranslations()

  return <pre>{JSON.stringify(allTranslations, null, 2)}</pre>
}
```

## API

### `TranslateProvider` Props

- `children`: `React.ReactNode` - Child elements that will have access to the localization context.
- `defaultLocale`: `LocaleType` - Default language for the application.
- `translations`: `AllTranslations` - Object containing translations for all supported languages.

### Functions and Hooks

- `setLocale(locale: LocaleType)`: Sets the current language.
- `getLocale(): LocaleType`: Returns the current language.
- `setDefaultLocale(defaultLocale: LocaleType)`: Sets the default language.
- `getDefaultLocale(): LocaleType`: Returns the default language.
- `setTranslations(translations: AllTranslations)`: Sets all translations.
- `translate(key: string, args?: Args): string`: Returns the translated string by key, with the ability to replace arguments. Alias: `t`.
- `useLocale(): LocaleType`: Hook for getting the current language.
- `useTranslations(): AllTranslations`: Hook for getting all loaded translations.

### Types

- `LocaleType = 'ru' | 'en' | string`: Type for denoting the language.
- `Translations = Record<string, any>`: Translation object for a specific language.
- `AllTranslations = Record<LocaleType, Translations>`: Object containing translations for all languages.
- `Args = Record<string, string | number> | (string | number)[]`: Type for arguments used in translation strings.

## Discussion

### How does it work?

The library uses [Zustand](https://zustand-bear.github.io/zustand/) for localization state management. `TranslateProvider` initializes this state, and hooks and functions provide a convenient interface for interacting with it. Translations are stored in the global Zustand store, ensuring their availability anywhere in the application without the need to pass props.

## FAQ

---

**Why am I getting a server/client mismatch error (hydration mismatch)?**

Since the localization state is managed on the client side using Zustand, when using the `useLocale` or `useTranslations` hooks on the server (SSR/SSG), you may encounter hydration mismatch errors. To avoid this, ensure that components using these hooks are rendered only on the client, for example, using `useEffect` or `next/dynamic` with `ssr: false`.

```jsx
import { useState, useEffect } from 'react'
import { useLocale } from '@makstashkevich/translate'

const ClientSideComponent = () => {
  const [mounted, setMounted] = useState(false)
  const locale = useLocale()

  useEffect(() => {
    setMounted(true)
  }, [])

  if (!mounted) {
    return null
  }

  return <p>Current language on client: {locale}</p>
}
```

---

**Can I use this package with Gatsby or CRA?**

Yes, since this is a standard React component and hooks, it can be used in any React application, including Gatsby and Create React App.

---

**How to add new languages?**

Simply add new languages to the `translations` object that you pass to `TranslateProvider`. The `LocaleType` type supports `string`, so you can use any string identifier for your language.

```jsx
const translations = {
  en: {
    /* ... */
  },
  ru: {
    /* ... */
  },
  fr: {
    /* ... */
  } // New language
}

;<TranslateProvider defaultLocale="en" translations={translations}>
  {children}
</TranslateProvider>
```

---

**Important note for Next.js users: React Compiler**

Under no circumstances enable `reactCompiler` in your `next.config.js` (or `next.config.ts`) file if you are using this library. Enabling `reactCompiler` may interfere with dynamic translation updates on the page, leading to incorrect localization behavior.

Example of incorrect configuration:

```typescript
// examples/example/next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  reactCompiler: false // This line MUST NOT be set to true
}

export default nextConfig
```

Make sure that `reactCompiler` is either absent or explicitly set to `false` in your Next.js configuration file.
