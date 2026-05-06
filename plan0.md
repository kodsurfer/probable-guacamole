# Настройка DEBEMAIL и Debian Account

## Часть 1: DEBEMAIL и DEBFULLNAME - локальные переменные

### 1.1. Что это такое?

`DEBEMAIL` и `DEBFULLNAME` - это **просто переменные окружения** для вашей локальной системы. Это НЕ требует регистрации в Debian!

```bash
# Это просто ваши личные данные для пакетов
export DEBFULLNAME="Иван Иванов"
export DEBEMAIL="ivan.ivanov@example.com"

# Можно использовать ЛЮБОЙ email, который у вас есть:
# - Gmail: ivan@gmail.com
# - Yandex: ivan@yandex.ru
# - Mail.ru: ivan@mail.ru
# - Рабочий email: ivan@company.com
# - Даже несуществующий: ivan@localhost
```

### 1.2. Зачем они нужны?

Эти данные используются в:
- **debian/changelog** - для указания автора изменений
- **debian/control** - в поле Maintainer
- Подписи пакетов (если вы их подписываете)

### 1.3. Настройка (выберите один вариант)

#### Вариант 1: Только для текущей сессии

```bash
# Просто выполните в терминале
export DEBFULLNAME="Ваше Имя"
export DEBEMAIL="your.email@example.com"

# Проверка
echo $DEBFULLNAME
echo $DEBEMAIL
```

#### Вариант 2: Постоянная настройка в ~/.bashrc

```bash
# Добавляем в конец файла ~/.bashrc
cat >> ~/.bashrc << 'EOF'

# Debian packaging variables
export DEBFULLNAME="Ваше Имя"
export DEBEMAIL="your.email@example.com"
EOF

# Перезагружаем настройки
source ~/.bashrc
```

#### Вариант 3: Через файл ~/.devscripts

```bash
# Создаем или редактируем файл
cat > ~/.devscripts << 'EOF'
DEBFULLNAME="Ваше Имя"
DEBEMAIL="your.email@example.com"
EOF
```

#### Вариант 4: Через git config

```bash
# Используем имя и email из git
git config --global user.name "Ваше Имя"
git config --global user.email "your.email@example.com"

# Теперь используем их для Debian
export DEBFULLNAME="$(git config user.name)"
export DEBEMAIL="$(git config user.email)"
```

### 1.4. Пример реальных настроек

```bash
# Для личного использования
export DEBFULLNAME="Александр Петров"
export DEBEMAIL="a.petrov@gmail.com"

# Для рабочего проекта
export DEBFULLNAME="Alex Petrov"
export DEBEMAIL="apetrov@company.ru"

# Для анонимного/тестового пакета
export DEBFULLNAME="Package Builder"
export DEBEMAIL="builder@localhost"
```

---

## Часть 2: Debian Account - когда он нужен?

### 2.1. Когда НЕ нужен Debian Account

Debian Account **НЕ НУЖЕН** если вы:

✅ Создаете пакеты для личного использования
✅ Создаете пакеты для вашей компании
✅ Создаете пакеты для внутреннего репозитория
✅ Учитесь создавать пакеты
✅ Создаете пакеты для Ubuntu PPA
✅ Создаете пакеты для собственного репозитория

**Вывод**: Для вашего случая (создание пакета go-dyff) аккаунт **НЕ НУЖЕН!**

### 2.2. Когда НУЖЕН Debian Account

Debian Account нужен **ТОЛЬКО** если вы хотите:

❌ Стать официальным Debian Developer (DD)
❌ Стать Debian Maintainer (DM)
❌ Загружать пакеты в официальный репозиторий Debian
❌ Получить доступ к инфраструктуре Debian

### 2.3. Процесс получения Debian Account (справочно)

Если в будущем понадобится:

```bash
# Это ОЧЕНЬ долгий процесс (месяцы/годы):

1. Внести вклад в Debian (минимум 6-12 месяцев)
   - Поддерживать пакеты
   - Исправлять баги
   - Помогать сообществу

2. Найти спонсора (действующего DD)
   - Который будет загружать ваши пакеты
   - И рекомендовать вас

3. Подать заявку на debian.org
   - Заполнить анкету
   - Пройти проверку

4. Процесс New Member (NM)
   - Философия Debian
   - Процедуры и политики
   - Задачи и навыки
   - Идентификация (GPG подпись)

5. Получить аккаунт через 6+ месяцев
```

**Вам это не нужно для создания пакета!**

---

## Часть 3: Практическая настройка для go-dyff

### 3.1. Быстрая настройка (рекомендуется)

```bash
#!/bin/bash

# Проверяем, настроен ли git
if git config user.name >/dev/null 2>&1; then
    # Используем настройки из git
    export DEBFULLNAME="$(git config user.name)"
    export DEBEMAIL="$(git config user.email)"
    echo "Используем настройки из git:"
else
    # Запрашиваем у пользователя
    read -p "Введите ваше имя: " name
    read -p "Введите ваш email: " email
    export DEBFULLNAME="$name"
    export DEBEMAIL="$email"
    
    # Предлагаем сохранить в git
    read -p "Сохранить в git config? (y/n): " save
    if [[ "$save" == "y" ]]; then
        git config --global user.name "$name"
        git config --global user.email "$email"
    fi
fi

echo "DEBFULLNAME: $DEBFULLNAME"
echo "DEBEMAIL: $DEBEMAIL"

# Сохраняем в ~/.bashrc
if ! grep -q "DEBFULLNAME" ~/.bashrc; then
    echo "" >> ~/.bashrc
    echo "# Debian packaging" >> ~/.bashrc
    echo "export DEBFULLNAME=\"$DEBFULLNAME\"" >> ~/.bashrc
    echo "export DEBEMAIL=\"$DEBEMAIL\"" >> ~/.bashrc
    echo "Настройки добавлены в ~/.bashrc"
fi
```

Сохраните как `setup-debian-env.sh` и выполните:

```bash
chmod +x setup-debian-env.sh
./setup-debian-env.sh
```

### 3.2. Проверка настроек

```bash
# Создаем тестовый скрипт проверки
cat > check-debian-env.sh << 'EOF'
#!/bin/bash

echo "=== Проверка окружения Debian ==="
echo ""

# Проверка DEBFULLNAME
if [ -z "$DEBFULLNAME" ]; then
    echo "❌ DEBFULLNAME не установлен"
    echo "   Установите: export DEBFULLNAME=\"Ваше Имя\""
else
    echo "✅ DEBFULLNAME: $DEBFULLNAME"
fi

# Проверка DEBEMAIL
if [ -z "$DEBEMAIL" ]; then
    echo "❌ DEBEMAIL не установлен"
    echo "   Установите: export DEBEMAIL=\"your@email.com\""
else
    echo "✅ DEBEMAIL: $DEBEMAIL"
fi

echo ""

# Проверка git config
echo "=== Git config ==="
GIT_NAME=$(git config --global user.name 2>/dev/null)
GIT_EMAIL=$(git config --global user.email 2>/dev/null)

if [ -n "$GIT_NAME" ]; then
    echo "✅ Git user.name: $GIT_NAME"
else
    echo "⚠️  Git user.name не установлен"
fi

if [ -n "$GIT_EMAIL" ]; then
    echo "✅ Git user.email: $GIT_EMAIL"
else
    echo "⚠️  Git user.email не установлен"
fi

echo ""

# Проверка ~/.bashrc
echo "=== Проверка ~/.bashrc ==="
if grep -q "DEBFULLNAME" ~/.bashrc; then
    echo "✅ DEBFULLNAME найден в ~/.bashrc"
else
    echo "⚠️  DEBFULLNAME не найден в ~/.bashrc"
fi

if grep -q "DEBEMAIL" ~/.bashrc; then
    echo "✅ DEBEMAIL найден в ~/.bashrc"
else
    echo "⚠️  DEBEMAIL не найден в ~/.bashrc"
fi

echo ""

# Проверка devscripts
echo "=== Проверка devscripts ==="
if [ -f ~/.devscripts ]; then
    echo "✅ ~/.devscripts существует"
    grep -E "DEBFULLNAME|DEBEMAIL" ~/.devscripts
else
    echo "ℹ️  ~/.devscripts не найден (это нормально)"
fi

echo ""
echo "=== Рекомендации ==="
if [ -z "$DEBFULLNAME" ] || [ -z "$DEBEMAIL" ]; then
    echo "Добавьте в ~/.bashrc:"
    echo 'export DEBFULLNAME="Ваше Имя"'
    echo 'export DEBEMAIL="your@email.com"'
    echo ""
    echo "Затем выполните: source ~/.bashrc"
fi
EOF

chmod +x check-debian-env.sh
./check-debian-env.sh
```

### 3.3. Готовая настройка "в одну строку"

```bash
# Полная настройка одной командой
(
  read -p "Ваше имя: " name
  read -p "Ваш email: " email
  echo "" >> ~/.bashrc
  echo "export DEBFULLNAME=\"$name\"" >> ~/.bashrc
  echo "export DEBEMAIL=\"$email\"" >> ~/.bashrc
  export DEBFULLNAME="$name"
  export DEBEMAIL="$email"
  echo "✅ Настройка завершена!"
  echo "DEBFULLNAME: $DEBFULLNAME"
  echo "DEBEMAIL: $DEBEMAIL"
)
```

---

## Часть 4: Пример для проекта go-dyff

### 4.1. Полная настройка окружения

```bash
#!/bin/bash
# setup-go-dyff-packaging.sh

set -e

echo "=== Настройка окружения для создания пакета go-dyff ==="
echo ""

# 1. Проверка и установка DEBFULLNAME/DEBEMAIL
if [ -z "$DEBFULLNAME" ]; then
    if git config user.name >/dev/null 2>&1; then
        export DEBFULLNAME="$(git config user.name)"
    else
        read -p "Введите ваше имя: " DEBFULLNAME
        export DEBFULLNAME
    fi
fi

if [ -z "$DEBEMAIL" ]; then
    if git config user.email >/dev/null 2>&1; then
        export DEBEMAIL="$(git config user.email)"
    else
        read -p "Введите ваш email: " DEBEMAIL
        export DEBEMAIL
    fi
fi

echo "Используется:"
echo "  Имя:  $DEBFULLNAME"
echo "  Email: $DEBEMAIL"
echo ""

# 2. Сохранение в ~/.bashrc
if ! grep -q "DEBFULLNAME" ~/.bashrc 2>/dev/null; then
    echo "Добавляем настройки в ~/.bashrc..."
    {
        echo ""
        echo "# Debian packaging environment"
        echo "export DEBFULLNAME=\"$DEBFULLNAME\""
        echo "export DEBEMAIL=\"$DEBEMAIL\""
    } >> ~/.bashrc
    echo "✅ Настройки сохранены в ~/.bashrc"
else
    echo "✅ Настройки уже есть в ~/.bashrc"
fi

# 3. Проверка необходимых пакетов
echo ""
echo "Проверка установленных пакетов..."

PACKAGES="build-essential devscripts debhelper dh-golang golang-go git"
MISSING=""

for pkg in $PACKAGES; do
    if ! dpkg -l | grep -q "^ii  $pkg"; then
        MISSING="$MISSING $pkg"
    fi
done

if [ -n "$MISSING" ]; then
    echo "Не установлены пакеты:$MISSING"
    read -p "Установить сейчас? (y/n): " install
    if [[ "$install" == "y" ]]; then
        sudo apt-get update
        sudo apt-get install -y $MISSING
    fi
else
    echo "✅ Все необходимые пакеты установлены"
fi

# 4. Создание рабочей директории
echo ""
WORK_DIR="$HOME/debian-packaging/go-dyff"
echo "Создание рабочей директории: $WORK_DIR"
mkdir -p "$WORK_DIR"
cd "$WORK_DIR"

echo "✅ Окружение настроено!"
echo ""
echo "Для применения настроек выполните:"
echo "  source ~/.bashrc"
echo ""
echo "Рабочая директория: $WORK_DIR"
```

Использование:

```bash
wget -O setup-go-dyff-packaging.sh <ссылка>
chmod +x setup-go-dyff-packaging.sh
./setup-go-dyff-packaging.sh
source ~/.bashrc
```

---

## Резюме

### ✅ Что вам нужно:

1. **DEBFULLNAME** - просто ваше имя (любое)
2. **DEBEMAIL** - ваш email (любой существующий)

### ❌ Что вам НЕ нужно:

1. Регистрация на debian.org
2. Debian Account
3. GPG ключи (для начала)
4. Спонсор в Debian
5. Официальные права разработчика

### 🚀 Следующий шаг:

После настройки переменных продолжайте создание пакета:

```bash
# Проверка
echo $DEBFULLNAME
echo $DEBEMAIL

# Если не пусто - можно продолжать!
cd ~/debian-packaging/go-dyff/dyff
dch --create --package go-dyff --newversion 1.5.8-1
```
