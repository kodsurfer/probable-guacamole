# Подробное руководство по созданию Debian пакета для go-dyff

## Часть 1: Подготовка окружения

### 1.1. Установка необходимых инструментов

```bash
# Обновляем систему
sudo apt-get update

# Устанавливаем базовые инструменты для сборки пакетов
sudo apt-get install -y \
    build-essential \      # компиляторы и базовые инструменты
    devscripts \          # скрипты для разработчиков Debian
    debhelper \           # помощники для создания пакетов
    dh-golang \           # специфичные для Go помощники
    golang-go \           # компилятор Go
    git \                 # система контроля версий
    dh-make \            # создание базовой структуры пакета
    lintian              # проверка качества пакетов
```

### 1.2. Настройка переменных окружения

```bash
# Устанавливаем переменные для создателя пакета
export DEBFULLNAME="Your Full Name"
export DEBEMAIL="your.email@example.com"

# Добавляем в ~/.bashrc для постоянного использования
echo 'export DEBFULLNAME="Your Full Name"' >> ~/.bashrc
echo 'export DEBEMAIL="your.email@example.com"' >> ~/.bashrc
```

### 1.3. Создание рабочей директории

```bash
# Создаем директорию для работы
mkdir -p ~/debian-packaging/go-dyff
cd ~/debian-packaging/go-dyff

# Клонируем репозиторий
git clone https://github.com/homeport/dyff.git
cd dyff

# Смотрим последнюю версию
git tag | tail -5
# Переключаемся на последнюю стабильную версию
git checkout v1.5.8
```

---

## Часть 2: Создание структуры debian/

### 2.1. Создание базовой структуры

```bash
# Создаем директорию debian и поддиректории
mkdir -p debian/source
mkdir -p debian/patches

# Создаем файл с информацией о формате пакета
echo "3.0 (quilt)" > debian/source/format
```

### 2.2. Понимание структуры

```
dyff/
├── debian/
│   ├── changelog          # История изменений пакета
│   ├── control           # Метаданные и зависимости
│   ├── copyright         # Лицензионная информация
│   ├── rules             # Скрипт сборки (Makefile)
│   ├── compat            # Версия совместимости debhelper
│   ├── install           # Список файлов для установки (опционально)
│   ├── dyff.1            # Man-страница (опционально)
│   └── source/
│       └── format        # Формат исходного пакета
├── cmd/
├── pkg/
└── ... (остальные файлы проекта)
```

---

## Часть 3: Создание файла debian/control

Этот файл содержит метаданные о пакете.

### 3.1. Создание базового control файла

```bash
cat > debian/control << 'EOF'
Source: go-dyff
Section: utils
Priority: optional
Maintainer: Your Name <your.email@example.com>
Build-Depends: debhelper-compat (= 13),
               dh-golang,
               golang-go (>= 2:1.18~)
Standards-Version: 4.6.2
Homepage: https://github.com/homeport/dyff
Vcs-Browser: https://github.com/homeport/dyff
Vcs-Git: https://github.com/homeport/dyff.git
Rules-Requires-Root: no

Package: dyff
Architecture: any
Depends: ${shlibs:Depends}, ${misc:Depends}
Description: diff tool for YAML files, and sometimes JSON
 dyff is a diff tool for YAML and JSON files. It provides human-readable
 output with color highlighting and can handle complex nested structures.
 .
 Features:
  * Human-readable YAML/JSON diff output
  * Color highlighting for better readability
  * Support for different output styles
  * Works with Kubernetes manifests
  * Between mode for comparing two files
  * Output in various formats (human, brief, YAML)
 .
 This tool is particularly useful for:
  * Comparing configuration files
  * Reviewing Kubernetes manifest changes
  * CI/CD pipelines
  * Version control diff visualization
EOF
```

### 3.2. Объяснение полей

```bash
# Разбор файла control:

# === Секция Source (информация об исходном пакете) ===
# Source: имя исходного пакета
# Section: категория пакета в репозитории
#   - utils (утилиты)
#   - devel (разработка)
#   - admin (администрирование)
#   - net (сетевые утилиты)
# Priority: важность пакета
#   - required (необходим для работы системы)
#   - important (важен для большинства систем)
#   - standard (стандартная установка)
#   - optional (опциональный, наш случай)
# Maintainer: ответственный за пакет
# Build-Depends: зависимости для сборки
# Standards-Version: версия стандартов Debian Policy
# Homepage: домашняя страница проекта
# Vcs-*: информация о системе контроля версий

# === Секция Package (информация о бинарном пакете) ===
# Package: имя бинарного пакета
# Architecture: архитектуры, для которых собирается пакет
#   - any (любая архитектура)
#   - all (независим от архитектуры)
#   - amd64, arm64, i386 и т.д.
# Depends: зависимости времени выполнения
#   - ${shlibs:Depends} - автоматические зависимости от библиотек
#   - ${misc:Depends} - другие автоматические зависимости
# Description: описание пакета
```

---

## Часть 4: Создание файла debian/changelog

### 4.1. Автоматическое создание

```bash
# Создаем начальный changelog
dch --create \
    --package go-dyff \
    --newversion 1.5.8-1 \
    --distribution unstable

# Откроется редактор, добавьте описание:
```

### 4.2. Ручное создание

```bash
cat > debian/changelog << 'EOF'
go-dyff (1.5.8-1) unstable; urgency=medium

  * Initial release of dyff for Debian
  * Package version 1.5.8 upstream
  * Added bash completion support
  * Added man page

 -- Your Name <your.email@example.com>  Mon, 01 Jan 2024 12:00:00 +0300
EOF
```

### 4.3. Формат changelog

```
package-name (version-revision) distribution; urgency=level

  * Change description 1
  * Change description 2
    - Sub-item
  * Change description 3

 -- Maintainer Name <email@example.com>  Day, DD Mon YYYY HH:MM:SS +ZZZZ

Объяснение:
- package-name: имя пакета
- version: версия upstream
- revision: номер ревизии Debian пакета (начинается с -1)
- distribution: unstable, testing, stable или UNRELEASED
- urgency: low, medium, high, emergency, critical
- Изменения начинаются с "  * " (два пробела, звездочка, пробел)
- Строка с maintainer начинается с " -- " (пробел, два дефиса, пробел)
- Дата в формате RFC 2822
```

### 4.4. Генерация правильной даты

```bash
# Текущая дата в правильном формате
date -R

# Вставить в changelog
echo " -- $DEBFULLNAME <$DEBEMAIL>  $(date -R)" 
```

---

## Часть 5: Создание файла debian/copyright

### 5.1. Проверка лицензии проекта

```bash
# Смотрим лицензию в репозитории
cat LICENSE
```

### 5.2. Создание copyright файла

```bash
cat > debian/copyright << 'EOF'
Format: https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/
Upstream-Name: dyff
Upstream-Contact: Matthias Diester <matthias.diester@sap.com>
Source: https://github.com/homeport/dyff

Files: *
Copyright: 2018-2024 Matthias Diester
           2018-2024 SAP SE or an SAP affiliate company
License: MIT

Files: debian/*
Copyright: 2024 Your Name <your.email@example.com>
License: MIT

License: MIT
 Permission is hereby granted, free of charge, to any person obtaining a
 copy of this software and associated documentation files (the "Software"),
 to deal in the Software without restriction, including without limitation
 the rights to use, copy, modify, merge, publish, distribute, sublicense,
 and/or sell copies of the Software, and to permit persons to whom the
 Software is furnished to do so, subject to the following conditions:
 .
 The above copyright notice and this permission notice shall be included
 in all copies or substantial portions of the Software.
 .
 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
 THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
 DEALINGS IN THE SOFTWARE.
EOF
```

### 5.3. Структура copyright файла

```
Format: ссылка на формат спецификации
Upstream-Name: имя upstream проекта
Upstream-Contact: контакт разработчика
Source: откуда получен исходный код

Files: шаблон файлов (например, *)
Copyright: информация о правообладателях
License: краткое название лицензии

License: полное название лицензии
 Полный текст лицензии с отступом в один пробел
 .
 Пустые строки обозначаются точкой с отступом
```

---

## Часть 6: Создание файла debian/rules

Это самый важный файл - Makefile для сборки пакета.

### 6.1. Простая версия (рекомендуется для начала)

```bash
cat > debian/rules << 'EOF'
#!/usr/bin/make -f

# Включаем вывод всех команд для отладки
#export DH_VERBOSE = 1

# Указываем, что используем Go modules
export GO111MODULE=on

# Отключаем CGO для статической сборки
export CGO_ENABLED=0

%:
	dh $@

override_dh_auto_clean:
	dh_auto_clean
	rm -f dyff

override_dh_auto_build:
	# Сборка бинарника
	go build -v -trimpath \
		-ldflags="-s -w -X github.com/homeport/dyff/internal/cmd.version=$(shell dpkg-parsechangelog -S Version | cut -d- -f1)" \
		-o dyff \
		./cmd/dyff

override_dh_auto_test:
	# Запускаем тесты
	go test -v ./...

override_dh_auto_install:
	# Устанавливаем бинарник
	install -D -m 0755 dyff $(CURDIR)/debian/dyff/usr/bin/dyff
	
	# Устанавливаем документацию
	install -D -m 0644 README.md $(CURDIR)/debian/dyff/usr/share/doc/dyff/README.md
	install -D -m 0644 LICENSE $(CURDIR)/debian/dyff/usr/share/doc/dyff/copyright

override_dh_dwz:
	# Пропускаем оптимизацию DWARF для Go бинарников
	true
EOF
```

### 6.2. Делаем файл исполняемым

```bash
chmod +x debian/rules
```

### 6.3. Расширенная версия с дополнительными возможностями

```bash
cat > debian/rules << 'EOF'
#!/usr/bin/make -f

export DH_VERBOSE = 1
export GO111MODULE = on
export CGO_ENABLED = 0
export GOCACHE = $(CURDIR)/.cache/go-build
export GOPATH = $(CURDIR)/.go

# Получаем версию из changelog
VERSION := $(shell dpkg-parsechangelog -S Version | cut -d- -f1)
GIT_COMMIT := $(shell git rev-parse --short HEAD 2>/dev/null || echo "unknown")
BUILD_DATE := $(shell date -u +"%Y-%m-%dT%H:%M:%SZ")

# Флаги линковки
LDFLAGS = -s -w \
	-X github.com/homeport/dyff/internal/cmd.version=$(VERSION) \
	-X github.com/homeport/dyff/internal/cmd.commit=$(GIT_COMMIT) \
	-X github.com/homeport/dyff/internal/cmd.date=$(BUILD_DATE)

%:
	dh $@

override_dh_auto_clean:
	dh_auto_clean
	rm -rf $(GOCACHE) $(GOPATH)
	rm -f dyff
	rm -f debian/dyff.1

override_dh_auto_build:
	# Скачиваем зависимости
	go mod download
	go mod verify
	
	# Сборка
	go build -v -trimpath -ldflags="$(LDFLAGS)" -o dyff ./cmd/dyff
	
	# Генерация man-страницы (если поддерживается)
	# ./dyff man > debian/dyff.1 2>/dev/null || true
	
	# Генерация bash completion (если поддерживается)
	# ./dyff completion bash > debian/dyff.bash-completion 2>/dev/null || true

override_dh_auto_test:
	# Запуск тестов
	go test -v -cover ./...

override_dh_auto_install:
	# Бинарник
	install -D -m 0755 dyff \
		$(CURDIR)/debian/dyff/usr/bin/dyff
	
	# Документация
	install -D -m 0644 README.md \
		$(CURDIR)/debian/dyff/usr/share/doc/dyff/README.md
	
	# Man-страница (если была создана)
	if [ -f debian/dyff.1 ]; then \
		install -D -m 0644 debian/dyff.1 \
			$(CURDIR)/debian/dyff/usr/share/man/man1/dyff.1; \
	fi
	
	# Bash completion (если был создан)
	if [ -f debian/dyff.bash-completion ]; then \
		install -D -m 0644 debian/dyff.bash-completion \
			$(CURDIR)/debian/dyff/usr/share/bash-completion/completions/dyff; \
	fi

override_dh_dwz:
	# Пропускаем для Go
	true

override_dh_strip:
	# Пропускаем strip для Go бинарников
	dh_strip --no-automatic-dbgsym
EOF

chmod +x debian/rules
```

### 6.4. Объяснение правил (rules)

```makefile
# #!/usr/bin/make -f
# Shebang указывает, что это Makefile

# %:
#     dh $@
# Это основное правило - использует debhelper для автоматизации

# override_dh_auto_*
# Переопределяем стандартные этапы сборки:
# - dh_auto_clean: очистка после сборки
# - dh_auto_build: компиляция
# - dh_auto_test: тестирование
# - dh_auto_install: установка файлов в debian/package/

# Последовательность вызова:
# 1. dh_auto_clean
# 2. dh_auto_configure
# 3. dh_auto_build
# 4. dh_auto_test
# 5. dh_auto_install
# 6. dh_install
# 7. dh_installdocs
# 8. dh_installman
# 9. dh_compress
# 10. dh_fixperms
# 11. dh_strip
# 12. dh_makeshlibs
# 13. dh_shlibdeps
# 14. dh_gencontrol
# 15. dh_md5sums
# 16. dh_builddeb
```

---

## Часть 7: Создание дополнительных файлов

### 7.1. debian/compat

```bash
# Указываем уровень совместимости debhelper
echo "13" > debian/compat
```

### 7.2. debian/install (опционально)

```bash
# Если нужно установить дополнительные файлы
cat > debian/install << 'EOF'
# Формат: source_path destination_path
# Пример:
# config/dyff.yaml etc/dyff/
# docs/*.md usr/share/doc/dyff/
EOF
```

### 7.3. debian/docs (опционально)

```bash
cat > debian/docs << 'EOF'
README.md
EOF
```

### 7.4. debian/watch (для отслеживания новых версий)

```bash
cat > debian/watch << 'EOF'
version=4
opts=filenamemangle=s/.+\/v?(\d\S+)\.tar\.gz/go-dyff-$1\.tar\.gz/ \
  https://github.com/homeport/dyff/tags .*/v?(\d\S+)\.tar\.gz
EOF
```

### 7.5. Создание man-страницы

```bash
cat > debian/dyff.1 << 'EOF'
.TH DYFF 1 "2024" "dyff 1.5.8" "User Commands"
.SH NAME
dyff \- diff tool for YAML files, and sometimes JSON
.SH SYNOPSIS
.B dyff
[\fI\,OPTIONS\/\fR]
\fI\,COMMAND\/\fR
[\fI\,ARGS\/\fR...]
.SH DESCRIPTION
dyff is a diff tool for YAML and JSON files. It provides human-readable
output with color highlighting and can handle complex nested structures.
.SH COMMANDS
.TP
\fBbetween\fR
Compare differences between two input files
.TP
\fBjson\fR
JSON related commands
.TP
\fByaml\fR
YAML related commands
.TP
\fBversion\fR
Shows the version
.SH OPTIONS
.TP
\fB\-h\fR, \fB\-\-help\fR
help for dyff
.TP
\fB\-v\fR, \fB\-\-version\fR
version for dyff
.SH EXAMPLES
.TP
Compare two YAML files:
.B dyff between file1.yaml file2.yaml
.TP
Compare with color output disabled:
.B dyff between --no-color file1.yaml file2.yaml
.TP
Show output in brief format:
.B dyff between --output brief file1.yaml file2.yaml
.SH SEE ALSO
diff(1), yaml(3)
.SH AUTHOR
Matthias Diester and contributors
.SH BUGS
Report bugs at: https://github.com/homeport/dyff/issues
EOF
```

---

## Часть 8: Сборка пакета

### 8.1. Проверка перед сборкой

```bash
# Проверяем структуру
ls -la debian/

# Должны быть:
# changelog
# control
# copyright
# rules (исполняемый)
# compat
# source/format

# Проверяем синтаксис control файла
dpkg-parsechangelog

# Проверяем, что rules исполняемый
ls -la debian/rules
```

### 8.2. Установка build-зависимостей

```bash
# Устанавливаем зависимости, указанные в debian/control
sudo apt-get build-dep .

# Или вручную, если не работает:
sudo apt-get install -y debhelper-compat dh-golang golang-go
```

### 8.3. Первая сборка (без подписи)

```bash
# Сборка без подписи .changes и .dsc файлов
dpkg-buildpackage -us -uc -b

# Объяснение флагов:
# -us: не подписывать .buildinfo и .changes файл
# -uc: не подписывать .dsc файл
# -b: только бинарный пакет (не создавать source package)

# Альтернативно с debuild:
debuild -us -uc -b
```

### 8.4. Полная сборка с source пакетом

```bash
# Создание и бинарного и source пакета
dpkg-buildpackage -us -uc

# Флаги:
# -us -uc: без подписи
# без -b: создать и source и binary пакеты
```

### 8.5. Сборка только source пакета

```bash
dpkg-buildpackage -us -uc -S

# -S: только source package
```

### 8.6. Отладка сборки

```bash
# Если возникли ошибки, можно собрать с подробным выводом
DH_VERBOSE=1 dpkg-buildpackage -us -uc -b

# Проверка отдельных этапов:
# Очистка
fakeroot debian/rules clean

# Сборка
fakeroot debian/rules build

# Установка в временную директорию
fakeroot debian/rules binary
```

### 8.7. Логи сборки

```bash
# Сохранение лога сборки
dpkg-buildpackage -us -uc -b 2>&
