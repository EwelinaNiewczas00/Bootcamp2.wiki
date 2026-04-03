# 🚀 Project Setup: Git, GitHub & uv

Moja ściąga do szybkiego startu z nowym projektem.

## 🐙 1. Inicjalizacja Gita i połączenie z GitHubem

Jeśli masz folder na Macu i chcesz go zamienić w repozytorium:

1. **Inicjalizacja lokalna:**
   Otwórz terminal w folderze projektu i wpisz:
   ```bash
   git init
   git add .
   git commit -m "initial commit"
git remote add origin [https://github.com/TWOJ-NICK/NAZWA-REPO.git](https://github.com/TWOJ-NICK/NAZWA-REPO.git)
git branch -M main
git push -u origin main


curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
uv init              # Tworzy strukturę projektu
uv venv              # Tworzy wirtualne środowisko (.venv)
source .venv/bin/activate  # Aktywacja środowiska na Macu

uv add pandas numpy matplotlib seaborn scipy  # Instaluje i zapisuje w pyproject.toml
uv add --dev ipykernel  # Dodaje wsparcie dla Jupyter Notebooks (Jako dev-dependency)


uv run moją_analiza.py

# 🛠️ Jak stworzyć i co dodać do .gitignore?

Plik `.gitignore` mówi Gitowi, których plików ma "nie widzieć". To kluczowe, żeby nie wysyłać śmieci konfiguracyjnych na GitHub.

## 📝 1. Jak stworzyć plik na Macu?

Najszybciej zrobisz to przez Terminal w folderze projektu:
```bash
touch .gitignore
### --- PyCharm (JetBrains) ---
.idea/
*.iws
*.iml
*.ipr
out/

### --- Visual Studio Code ---
.vscode/
.history/
*.code-workspace
.ionide/

### --- Python & Data Science ---
__pycache__/
*.py[cod]
*$py.class
.env
.venv/
env/
venv/
ENV/
build/
dist/
.ipynb_checkpoints/
.pytest_cache/
.mypy_cache/

### --- macOS Specyficzne ---
.DS_Store
.AppleDouble
.LSOverride
Icon
._*


A. Sprawdź status (Terminal)
Wpisz git status. Jeśli na liście "Untracked files" wciąż widzisz folder .idea lub .venv, to znaczy, że zrobiłaś literówkę w nazwie pliku .gitignore.

B. Wyczyść "pamięć" Gita (Jeśli już coś wysłałaś)
Jeśli folder .idea lub .DS_Store już wiszą na GitHubie, samo dopisanie ich do .gitignore ich nie usunie. Musisz wpisać:
git rm -r --cached .idea/
git rm --cached .DS_Store
git commit -m "chore: remove untracked IDE and system files"
git push

Treść wiadomości Gemini
Skoro masz Maca i używasz zarówno PyCharma, jak i VS Code, Twój .gitignore musi być "pancerny". Jeśli go dobrze skonfigurujesz, Twoje repozytorium na GitHubie będzie wyglądać czysto, a Ty unikniesz konfliktów, gdy będziesz przełączać się między tymi dwoma edytorami.

Oto gotowiec do wklejenia na Wiki (lub bezpośrednio do pliku .gitignore).

Markdown

# 🛠️ Jak stworzyć i co dodać do .gitignore?

Plik `.gitignore` mówi Gitowi, których plików ma "nie widzieć". To kluczowe, żeby nie wysyłać śmieci konfiguracyjnych na GitHub.

## 📝 1. Jak stworzyć plik na Macu?

Najszybciej zrobisz to przez Terminal w folderze projektu:
```bash
touch .gitignore
(Jeśli plik jest niewidoczny w Finderze, użyj skrótu Cmd + Shift + .)

📂 2. Zawartość .gitignore (PyCharm + VS Code + Python)
Skopiuj i wklej poniższą treść do swojego pliku .gitignore. To zestaw "Best Practice" dla Data Science:

Plaintext

### --- PyCharm (JetBrains) ---
.idea/
*.iws
*.iml
*.ipr
out/

### --- Visual Studio Code ---
.vscode/
.history/
*.code-workspace
.ionide/

### --- Python & Data Science ---
__pycache__/
*.py[cod]
*$py.class
.env
.venv/
env/
venv/
ENV/
build/
dist/
.ipynb_checkpoints/
.pytest_cache/
.mypy_cache/

### --- macOS Specyficzne ---
.DS_Store
.AppleDouble
.LSOverride
Icon
._*
🚀 3. Co jeszcze powinieneś zrobić po stworzeniu .gitignore?
Samo stworzenie pliku to połowa sukcesu. Oto 3 kroki, które sprawią, że Twoje repo będzie profesjonalne:

A. Sprawdź status (Terminal)
Wpisz git status. Jeśli na liście "Untracked files" wciąż widzisz folder .idea lub .venv, to znaczy, że zrobiłaś literówkę w nazwie pliku .gitignore.

B. Wyczyść "pamięć" Gita (Jeśli już coś wysłałaś)
Jeśli folder .idea lub .DS_Store już wiszą na GitHubie, samo dopisanie ich do .gitignore ich nie usunie. Musisz wpisać:

Bash

git rm -r --cached .idea/
git rm --cached .DS_Store
git commit -m "chore: remove untracked IDE and system files"
git push
C. Dodaj README.md (Twoja wizytówka)
Każdy profesjonalny projekt musi mieć plik README.md. Stwórz go i napisz tam:

Co to za projekt?

Jakie biblioteki zainstalować (uv sync)?

Jak uruchomić kod?

