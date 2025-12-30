# Rozwiązanie problemu z npm w PowerShell

## Problem
PowerShell blokuje uruchamianie skryptów npm.ps1 z powodu polityki wykonywania.

## Rozwiązanie 1: Użyj pełnej ścieżki do npm.cmd (ZALECANE)

Zamiast `npm install`, użyj:
```powershell
& "C:\Program Files\nodejs\npm.cmd" install
```

## Rozwiązanie 2: Zmień execution policy (tymczasowo)

Uruchom PowerShell jako Administrator i wykonaj:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Rozwiązanie 3: Użyj aliasu w PowerShell

Dodaj do profilu PowerShell (`$PROFILE`):
```powershell
Set-Alias npm "C:\Program Files\nodejs\npm.cmd"
Set-Alias npx "C:\Program Files\nodejs\npx.cmd"
```

## Rozwiązanie 4: Użyj Git Bash lub CMD

Zamiast PowerShell, użyj:
- **Git Bash** (jeśli masz Git)
- **CMD** (Command Prompt)

## Szybkie komendy

```powershell
# Instalacja zależności
& "C:\Program Files\nodejs\npm.cmd" install

# Uruchomienie serwera deweloperskiego
& "C:\Program Files\nodejs\npm.cmd" run dev

# Build projektu
& "C:\Program Files\nodejs\npm.cmd" run build
```

## Alias w PowerShell (dla wygody)

Możesz dodać do profilu PowerShell:
```powershell
if (Test-Path "C:\Program Files\nodejs\npm.cmd") {
    function npm { & "C:\Program Files\nodejs\npm.cmd" $args }
    function npx { & "C:\Program Files\nodejs\npx.cmd" $args }
}
```

Aby edytować profil:
```powershell
notepad $PROFILE
```

