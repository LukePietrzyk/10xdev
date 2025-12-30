# Wymagane rozszerzenia i narzędzia

## 🔧 Narzędzia systemowe

### 1. Node.js (WYMAGANE)
- **Wersja:** v22.14.0 (zgodnie z `.nvmrc`)
- **Pobierz:** https://nodejs.org/
- **Lub użyj nvm:** https://github.com/coreybutler/nvm-windows

### 2. npm (zawarte w Node.js)
- Zainstaluje się automatycznie z Node.js

---

## 📦 Rozszerzenia VS Code / Cursor (REKOMENDOWANE)

Po otwarciu projektu w Cursor/VS Code, powinieneś zobaczyć powiadomienie o rekomendowanych rozszerzeniach. Możesz je zainstalować wszystkie jednym kliknięciem.

### Wymagane rozszerzenia:

1. **Astro** (`astro-build.astro-vscode`)
   - Obsługa składni Astro, IntelliSense, podświetlanie składni
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode)

2. **ESLint** (`dbaeumer.vscode-eslint`)
   - Linting JavaScript/TypeScript
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

3. **Prettier** (`esbenp.prettier-vscode`)
   - Formatowanie kodu
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

4. **Tailwind CSS IntelliSense** (`bradlc.vscode-tailwindcss`)
   - Autouzupełnianie klas Tailwind, podgląd kolorów
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

### Opcjonalne (ale przydatne):

5. **ES7+ React/Redux/React-Native snippets** (`dsznajder.es7-react-js-snippets`)
   - Snippety dla React
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets)

6. **GitLens** (`eamodio.gitlens`)
   - Rozszerzone funkcje Git
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

7. **EditorConfig** (`editorconfig.editorconfig`)
   - Spójne formatowanie między edytorami
   - [Zainstaluj](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

---

## 🚀 Szybka instalacja

### Krok 1: Zainstaluj Node.js
```bash
# Pobierz i zainstaluj z: https://nodejs.org/
# Lub użyj nvm (Windows):
nvm install 22.14.0
nvm use 22.14.0
```

### Krok 2: Zainstaluj zależności projektu
```bash
npm install
```

### Krok 3: Zainstaluj rozszerzenia w Cursor/VS Code
1. Otwórz projekt w Cursor
2. Naciśnij `Ctrl+Shift+X` (lub `Cmd+Shift+X` na Mac)
3. Wyszukaj i zainstaluj rozszerzenia z listy powyżej
4. **LUB** kliknij na powiadomienie o rekomendowanych rozszerzeniach (pojawi się automatycznie)

---

## ✅ Weryfikacja instalacji

Po zainstalowaniu wszystkiego, sprawdź:

```bash
# Sprawdź wersję Node.js
node --version
# Powinno pokazać: v22.14.0 (lub wyższą)

# Sprawdź wersję npm
npm --version

# Zainstaluj zależności
npm install

# Uruchom projekt
npm run dev
```

---

## 📝 Uwagi

- Wszystkie rozszerzenia są zapisane w `.vscode/extensions.json` - Cursor/VS Code automatycznie zaproponuje ich instalację
- Ustawienia edytora są w `.vscode/settings.json` - automatycznie skonfigurują formatowanie i linting
- Jeśli używasz nvm, upewnij się że używasz odpowiedniej wersji Node.js (22.14.0)

