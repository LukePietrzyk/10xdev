# Instrukcja logowania do GitHub

## Metoda 1: HTTPS z Personal Access Token (Zalecane)

### Krok 1: Zainstaluj Git
Pobierz i zainstaluj Git z: https://git-scm.com/download/win

### Krok 2: Skonfiguruj użytkownika Git
```bash
git config --global user.name "Twoje Imię"
git config --global user.email "twoj@email.com"
```

### Krok 3: Utwórz Personal Access Token na GitHub
1. Przejdź na GitHub.com i zaloguj się
2. Kliknij na swoje zdjęcie profilowe (prawy górny róg) → **Settings**
3. W lewym menu wybierz **Developer settings**
4. Wybierz **Personal access tokens** → **Tokens (classic)**
5. Kliknij **Generate new token** → **Generate new token (classic)**
6. Nadaj nazwę tokenowi (np. "Mój komputer")
7. Wybierz zakresy uprawnień (minimum: `repo` dla dostępu do repozytoriów)
8. Kliknij **Generate token**
9. **WAŻNE**: Skopiuj token natychmiast - nie będzie już widoczny!

### Krok 4: Użyj tokenu przy pierwszym push/pull
- Gdy Git poprosi o hasło, użyj tokenu zamiast hasła
- Możesz też zapisać token w menedżerze haseł systemu Windows

---

## Metoda 2: SSH Keys (Dla zaawansowanych)

### Krok 1: Wygeneruj klucz SSH
```bash
ssh-keygen -t ed25519 -C "twoj@email.com"
```
Naciśnij Enter, aby użyć domyślnej lokalizacji i opcjonalnie ustaw hasło.

### Krok 2: Skopiuj klucz publiczny
**Windows (PowerShell):**
```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

**Windows (Git Bash):**
```bash
cat ~/.ssh/id_ed25519.pub
```

### Krok 3: Dodaj klucz na GitHub
1. Przejdź na GitHub.com → **Settings** → **SSH and GPG keys**
2. Kliknij **New SSH key**
3. Nadaj tytuł (np. "Mój komputer")
4. Wklej zawartość pliku `id_ed25519.pub`
5. Kliknij **Add SSH key**

### Krok 4: Zmień URL repozytorium na SSH
```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## Metoda 3: GitHub CLI (Najłatwiejsza)

### Krok 1: Zainstaluj GitHub CLI
Pobierz z: https://cli.github.com/

### Krok 2: Zaloguj się
```bash
gh auth login
```
Postępuj zgodnie z instrukcjami w terminalu.

---

## Weryfikacja

Sprawdź czy autentykacja działa:
```bash
git config --global --list
ssh -T git@github.com  # Dla SSH
gh auth status         # Dla GitHub CLI
```

---

## Rozwiązywanie problemów

### Problem: "Permission denied" przy push
- Sprawdź czy token ma odpowiednie uprawnienia (`repo`)
- Upewnij się, że używasz tokenu, a nie hasła

### Problem: "Host key verification failed" (SSH)
- Uruchom: `ssh-keyscan github.com >> ~/.ssh/known_hosts`

### Problem: Token nie działa
- Tokeny wygasają - utwórz nowy token
- Sprawdź czy token nie został odwołany w ustawieniach GitHub

