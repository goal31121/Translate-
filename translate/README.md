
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
      hello: 'Привет, {name}!',
      welcome: 'Добро пожаловать!'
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

- `children`: `React.ReactNode` - Дочерние элементы, которые будут иметь доступ к контексту локализации.
- `defaultLocale`: `LocaleType` - Язык по умолчанию для приложения.
- `translations`: `AllTranslations` - Объект, содержащий переводы для всех поддерживаемых языков.

### Функции и Хуки

- `setLocale(locale: LocaleType)`: Устанавливает текущий язык.
- `getLocale(): LocaleType`: Возвращает текущий язык.
- `setDefaultLocale(defaultLocale: LocaleType)`: Устанавливает язык по умолчанию.
- `getDefaultLocale(): LocaleType`: Возвращает язык по умолчанию.
- `setTranslations(translations: AllTranslations)`: Устанавливает все переводы.
- `translate(key: string, args?: Args): string`: Возвращает переведенную строку по ключу, с возможностью замены аргументов. Псевдоним: `t`.
- `useLocale(): LocaleType`: Хук для получения текущего языка.
- `useTranslations(): AllTranslations`: Хук для получения всех загруженных переводов.

### Типы

- `LocaleType = 'ru' | 'en' | string`: Тип для обозначения языка.
- `Translations = Record<string, any>`: Объект переводов для конкретного языка.
- `AllTranslations = Record<LocaleType, Translations>`: Объект, содержащий переводы для всех языков.
- `Args = Record<string, string | number> | (string | number)[]`: Тип для аргументов, используемых в строках перевода.

## Обсуждение

### Как это работает?

Библиотека использует [Zustand](https://zustand-bear.github.io/zustand/) для управления состоянием локализации. `TranslateProvider` инициализирует это состояние, а хуки и функции предоставляют удобный интерфейс для взаимодействия с ним. Переводы хранятся в глобальном хранилище Zustand, что обеспечивает их доступность в любом месте приложения без необходимости пробрасывать пропсы.

## FAQ

---

**Почему я получаю ошибку несоответствия сервера/клиента (hydration mismatch)?**

Поскольку состояние локализации управляется на стороне клиента с помощью Zustand, при использовании хуков `useLocale` или `useTranslations` на сервере (SSR/SSG) вы можете столкнуться с ошибками несоответствия гидратации. Чтобы избежать этого, убедитесь, что компоненты, использующие эти хуки, рендерятся только на клиенте, например, с помощью `useEffect` или `next/dynamic` с `ssr: false`.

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

  return <p>Текущий язык на клиенте: {locale}</p>
}
```

---

**Могу ли я использовать этот пакет с Gatsby или CRA?**

Да, поскольку это стандартный React-компонент и хуки, его можно использовать в любом React-приложении, включая Gatsby и Create React App.

---

**Как добавить новые языки?**

Просто добавьте новые языки в объект `translations`, который вы передаете в `TranslateProvider`. Тип `LocaleType` поддерживает `string`, поэтому вы можете использовать любой строковый идентификатор для вашего языка.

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
  } // Новый язык
}

;<TranslateProvider defaultLocale="en" translations={translations}>
  {children}
</TranslateProvider>
```

---

**Важное примечание для пользователей Next.js: React Compiler**

Ни в коем случае не включайте `reactCompiler` в вашем файле `next.config.js` (или `next.config.ts`), если вы используете эту библиотеку. Включение `reactCompiler` может помешать динамическому обновлению переводов на странице, что приведет к некорректному поведению локализации.

Пример некорректной конфигурации:

```typescript
// examples/example/next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  reactCompiler: false // Эту строку НЕЛЬЗЯ устанавливать в true
}

export default nextConfig
```

Убедитесь, что `reactCompiler` либо отсутствует, либо явно установлен в `false` в вашем конфигурационном файле Next.js.
