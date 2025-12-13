# Руководство по подключению GitHub к VS Code
# Guide for Connecting GitHub to VS Code

## 🇷🇺 Русская версия

### Метод 1: Клонирование репозитория через VS Code

1. **Откройте VS Code**

2. **Откройте палитру команд**:
   - Нажмите `Ctrl+Shift+P` (Windows/Linux) или `Cmd+Shift+P` (Mac)

3. **Клонируйте репозиторий**:
   - Введите: `Git: Clone`
   - Выберите `Clone from GitHub`
   - Если потребуется, авторизуйтесь в GitHub
   - Вставьте URL репозитория: `https://github.com/Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL`
   - Выберите папку для сохранения
   - Откройте склонированный репозиторий

4. **Переключитесь на нужную ветку**:
   - Нажмите на имя текущей ветки в левом нижнем углу VS Code
   - Выберите ветку `copilot/connect-github-to-vs-code` из списка

### Метод 2: Открытие существующей папки

Если вы уже склонировали репозиторий:

1. **Откройте VS Code**

2. **Откройте папку**:
   - `File` → `Open Folder...`
   - Выберите папку с репозиторием

3. **VS Code автоматически обнаружит Git репозиторий**

### Метод 3: Через командную строку

```bash
# Клонируйте репозиторий
git clone https://github.com/Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL.git

# Перейдите в папку репозитория
cd MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL

# Переключитесь на нужную ветку
git checkout copilot/connect-github-to-vs-code

# Откройте в VS Code
code .
```

### Установка расширений для работы с GitHub

Рекомендуемые расширения:

1. **GitHub Pull Requests and Issues** - Работа с PR и Issues прямо из VS Code
2. **GitLens** - Расширенная интеграция с Git
3. **GitHub Copilot** - AI-помощник для программирования

Для установки:
- Нажмите `Ctrl+Shift+X` (или `Cmd+Shift+X` на Mac)
- Введите название расширения
- Нажмите "Install"

### Авторизация в GitHub

1. Откройте палитру команд: `Ctrl+Shift+P`
2. Введите: `GitHub: Sign in`
3. Следуйте инструкциям для авторизации

### Работа с ветками в VS Code

- **Посмотреть все ветки**: Нажмите на имя ветки внизу слева
- **Создать новую ветку**: `Git: Create Branch...` в палитре команд
- **Переключиться на ветку**: Нажмите на имя ветки → выберите нужную
- **Pull (получить изменения)**: `Git: Pull` в палитре команд
- **Push (отправить изменения)**: `Git: Push` в палитре команд

### Коммиты и изменения

1. **Откройте вкладку Source Control** (иконка с ветвлением слева или `Ctrl+Shift+G`)
2. Просмотрите изменения
3. Добавьте файлы в staging (нажмите `+` рядом с файлом)
4. Введите сообщение коммита
5. Нажмите `Commit` (галочка вверху)
6. Нажмите `Push` для отправки на GitHub

### Проблемы и решения

**Проблема**: VS Code не видит Git
- **Решение**: Установите Git с официального сайта: https://git-scm.com/

**Проблема**: Ошибка авторизации
- **Решение**: Используйте Personal Access Token вместо пароля
  - Перейдите: GitHub → Settings → Developer settings → Personal access tokens
  - Создайте новый token с правами `repo`
  - Используйте token вместо пароля

**Проблема**: Не могу переключиться на ветку
- **Решение**: Сначала закоммитьте или отмените локальные изменения

---

## 🇬🇧 English Version

### Method 1: Clone Repository via VS Code

1. **Open VS Code**

2. **Open Command Palette**:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)

3. **Clone the repository**:
   - Type: `Git: Clone`
   - Select `Clone from GitHub`
   - Sign in to GitHub if prompted
   - Paste repository URL: `https://github.com/Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL`
   - Choose a folder to save
   - Open the cloned repository

4. **Switch to the desired branch**:
   - Click on the current branch name in the bottom left corner of VS Code
   - Select the `copilot/connect-github-to-vs-code` branch from the list

### Method 2: Open Existing Folder

If you've already cloned the repository:

1. **Open VS Code**

2. **Open Folder**:
   - `File` → `Open Folder...`
   - Select the repository folder

3. **VS Code will automatically detect the Git repository**

### Method 3: Via Command Line

```bash
# Clone the repository
git clone https://github.com/Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL.git

# Navigate to repository folder
cd MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL

# Switch to the desired branch
git checkout copilot/connect-github-to-vs-code

# Open in VS Code
code .
```

### Installing GitHub Extensions

Recommended extensions:

1. **GitHub Pull Requests and Issues** - Work with PRs and Issues directly from VS Code
2. **GitLens** - Enhanced Git integration
3. **GitHub Copilot** - AI-powered coding assistant

To install:
- Press `Ctrl+Shift+X` (or `Cmd+Shift+X` on Mac)
- Type the extension name
- Click "Install"

### GitHub Authentication

1. Open Command Palette: `Ctrl+Shift+P`
2. Type: `GitHub: Sign in`
3. Follow the instructions to authenticate

### Working with Branches in VS Code

- **View all branches**: Click on branch name in bottom left
- **Create new branch**: `Git: Create Branch...` in Command Palette
- **Switch branch**: Click on branch name → select desired branch
- **Pull (get changes)**: `Git: Pull` in Command Palette
- **Push (send changes)**: `Git: Push` in Command Palette

### Commits and Changes

1. **Open Source Control tab** (branching icon on left or `Ctrl+Shift+G`)
2. Review changes
3. Stage files (click `+` next to file)
4. Enter commit message
5. Click `Commit` (checkmark at top)
6. Click `Push` to send to GitHub

### Troubleshooting

**Issue**: VS Code doesn't detect Git
- **Solution**: Install Git from official website: https://git-scm.com/

**Issue**: Authentication error
- **Solution**: Use Personal Access Token instead of password
  - Go to: GitHub → Settings → Developer settings → Personal access tokens
  - Create new token with `repo` scope
  - Use token instead of password

**Issue**: Cannot switch branches
- **Solution**: Commit or discard local changes first

---

## Полезные ссылки / Useful Links

- [VS Code Git Documentation](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [GitHub with VS Code](https://code.visualstudio.com/docs/sourcecontrol/github)
- [Git Documentation](https://git-scm.com/doc)

## Информация о репозитории / Repository Information

- **Repository**: Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL
- **Current Branch**: copilot/connect-github-to-vs-code
- **Clone URL**: `https://github.com/Lpilkon/MisteriaHouseDennisvalkamanAlligatorPingviniIdutTolkoVperedZSVOBotHarviKlitorBuzzobrokilnaskibomURL.git`
