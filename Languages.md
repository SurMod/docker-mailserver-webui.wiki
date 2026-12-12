# Languages

DMS WebUI supports **14 languages** with full translations across all pages.

## Supported Languages

| Flag | Code | Language |
|------|------|----------|
| 🇬🇧 | `en` | English |
| 🇩🇪 | `de` | Deutsch (German) |
| 🇪🇸 | `es` | Espanol (Spanish) |
| 🇫🇷 | `fr` | Francais (French) |
| 🇮🇹 | `it` | Italiano (Italian) |
| 🇵🇹 | `pt` | Portugues (Portuguese) |
| 🇳🇱 | `nl` | Nederlands (Dutch) |
| 🇵🇱 | `pl` | Polski (Polish) |
| 🇷🇺 | `ru` | Russkiy (Russian) |
| 🇨🇳 | `zh` | Zhongwen (Chinese) |
| 🇯🇵 | `ja` | Nihongo (Japanese) |
| 🇰🇷 | `ko` | Hangugeo (Korean) |
| 🇸🇦 | `ar` | Al-Arabiyyah (Arabic) |
| 🇹🇷 | `tr` | Turkce (Turkish) |

## Language Detection

The language is selected in this order:

1. **User preference** — Stored in localStorage when manually selected
2. **Browser language** — Auto-detected from `navigator.language`
3. **Fallback** — English (`en`)

## Language Selector

The language can be changed in two places:

- **Login page** — Dropdown in the top-right corner
- **Sidebar** — Flag dropdown in the navigation sidebar (when logged in)

Each language displays its native flag as an SVG icon.

## Adding a New Language

To add a new language to DMS WebUI:

### 1. Create the translation file

Copy `frontend/src/i18n/en.ts` to a new file (e.g., `sv.ts` for Swedish):

```bash
cp frontend/src/i18n/en.ts frontend/src/i18n/sv.ts
```

### 2. Translate all strings

Edit `sv.ts` and translate every string value. The file exports a `Translations` type, so TypeScript will catch any missing keys.

```typescript
import type { Translations } from './translations';

const sv: Translations = {
  common: {
    save: 'Spara',
    cancel: 'Avbryt',
    // ... translate all keys
  },
  // ... all sections
};

export default sv;
```

### 3. Register the language

In `frontend/src/i18n/index.tsx`, add:

```typescript
import sv from './sv';

const translations: Record<string, Translations> = {
  en, de, es, fr, it, pt, nl, pl, ru, zh, ja, ko, ar, tr,
  sv,  // Add here
};
```

### 4. Add the flag icon

In `frontend/src/components/Icons.tsx`, add an SVG flag component for the new language:

```typescript
export const FlagSV = (p: IconProps) => (
  <svg {...s(p)} viewBox="0 0 640 480">
    {/* Swedish flag SVG paths */}
  </svg>
);
```

### 5. Map the flag

In the language selector component, map the new locale code to its flag component.

## Translation Architecture

```
frontend/src/i18n/
├── translations.ts    # Type definitions (Translations interface)
├── index.tsx          # Locale context provider & hook
├── en.ts              # English (base language)
├── de.ts              # German
├── es.ts              # Spanish
├── fr.ts              # French
├── it.ts              # Italian
├── pt.ts              # Portuguese
├── nl.ts              # Dutch
├── pl.ts              # Polish
├── ru.ts              # Russian
├── zh.ts              # Chinese
├── ja.ts              # Japanese
├── ko.ts              # Korean
├── ar.ts              # Arabic
└── tr.ts              # Turkish
```

The `Translations` type in `translations.ts` defines every key. All translation files must satisfy this type, ensuring no keys are missing. The TypeScript compiler will error if a translation file is incomplete.

## Right-to-Left (RTL) Support

Arabic (`ar`) uses right-to-left text direction. The UI adapts layout direction based on the selected language.
