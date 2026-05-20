# Отчет по лабораторной работе №3
## Системы автоматизации сборки проекта на примере CMake

**Студент:** n9s6sstd5h-blip  
**Дата выполнения:** 20.05.2026  
**Репозиторий:** https://github.com/n9s6sstd5h-blip/lab03.git

---

## 1. Подготовка и настройка

### 1.1 Получение исходного проекта

```bash
git clone https://github.com/tp-labs/lab03.git lab03
cd lab03
```

**Листинг вывода:**
```text
Cloning into 'lab03'...
```

### 1.2 Проверка структуры проекта

```bash
find . -maxdepth 2 -type f | sort
```

**Листинг вывода:**
```text
./CMakeLists.txt
./LICENSE
./README.md
./formatter_ex_lib/formatter_ex.cpp
./formatter_ex_lib/formatter_ex.h
./formatter_lib/formatter.cpp
./formatter_lib/formatter.h
./hello_world_application/hello_world.cpp
./preview.png
./solver_application/equation.cpp
./solver_lib/solver.cpp
./solver_lib/solver.h
```

### 1.3 Проверка инструментов

```bash
cmake --version
```

**Листинг вывода:**
```text
cmake version 4.3.1
```

```bash
c++ --version
```

**Листинг вывода:**
```text
Apple clang version 21.0.0 (clang-2100.0.123.102)
Target: arm64-apple-darwin25.3.0
Thread model: posix
```

---

## 2. Домашнее задание

### 2.1 Корневой CMakeLists.txt

В корне проекта был создан общий файл сборки, который подключает все библиотеки и приложения.

```cmake
cmake_minimum_required(VERSION 3.10)

project(lab03)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(formatter_lib)
add_subdirectory(formatter_ex_lib)
add_subdirectory(solver_lib)
add_subdirectory(hello_world_application)
add_subdirectory(solver_application)
```

### 2.2 Библиотека formatter

Для директории `formatter_lib` был создан `CMakeLists.txt`, собирающий статическую библиотеку `formatter`.

```cmake
add_library(formatter STATIC formatter.cpp)

target_include_directories(formatter PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)
```

### 2.3 Библиотека formatter_ex

Для директории `formatter_ex_lib` был создан `CMakeLists.txt`, собирающий статическую библиотеку `formatter_ex`.  
Библиотека `formatter_ex` использует библиотеку `formatter`.

```cmake
add_library(formatter_ex STATIC formatter_ex.cpp)

target_include_directories(formatter_ex PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(formatter_ex PUBLIC formatter)
```

### 2.4 Библиотека solver_lib

Для директории `solver_lib` был создан `CMakeLists.txt`, собирающий статическую библиотеку `solver_lib`.

```cmake
add_library(solver_lib STATIC solver.cpp)

target_include_directories(solver_lib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)
```

Также в `solver.cpp` был подключен заголовочный файл `<cmath>`, а `std::sqrtf` заменен на `std::sqrt`, чтобы код корректно собирался современным компилятором.

### 2.5 Приложение hello_world

Для директории `hello_world_application` был создан `CMakeLists.txt`, собирающий приложение `hello_world`.

```cmake
add_executable(hello_world hello_world.cpp)

target_link_libraries(hello_world formatter_ex)
```

### 2.6 Приложение solver

Для директории `solver_application` был создан `CMakeLists.txt`, собирающий приложение `solver`.

```cmake
add_executable(solver equation.cpp)

target_link_libraries(solver formatter_ex solver_lib)
```

---

## 3. Сборка проекта

### 3.1 Конфигурация CMake

```bash
cmake -S . -B _build
```

**Листинг вывода:**
```text
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /Users/igorivanov/Documents/Codex/2026-05-20/tp-labs-lab03-https-github-com/lab03/_build
```

### 3.2 Компиляция

```bash
cmake --build _build
```

**Листинг вывода:**
```text
[ 20%] Built target formatter
[ 40%] Built target formatter_ex
[ 60%] Built target solver_lib
[ 80%] Built target hello_world
[100%] Built target solver
```

---

## 4. Проверка работы приложений

### 4.1 Запуск hello_world

```bash
_build/hello_world_application/hello_world
```

**Листинг вывода:**
```text
-------------------------
hello, world!
-------------------------
```

### 4.2 Запуск solver

```bash
printf '1 -3 2\n' | _build/solver_application/solver
```

**Листинг вывода:**
```text
-------------------------
x1 = 1.000000
-------------------------
-------------------------
x2 = 2.000000
-------------------------
```

---

## 5. Публикация на GitHub

```bash
git init -b main
git add .
git commit -m "complete lab03"
```

**Листинг вывода:**
```text
Initialized empty Git repository in /private/tmp/lab03-publish-13378/.git/
[main (root-commit) 1384bc1] complete lab03
 19 files changed, 773 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 CMakeLists.txt
 create mode 100644 LICENSE
 create mode 100644 README.md
 create mode 100644 REPORT.md
 create mode 100644 formatter_ex_lib/CMakeLists.txt
 create mode 100644 formatter_ex_lib/formatter_ex.cpp
 create mode 100644 formatter_ex_lib/formatter_ex.h
 create mode 100644 formatter_lib/CMakeLists.txt
 create mode 100644 formatter_lib/formatter.cpp
 create mode 100644 formatter_lib/formatter.h
 create mode 100644 hello_world_application/CMakeLists.txt
 create mode 100644 hello_world_application/hello_world.cpp
 create mode 100644 preview.png
 create mode 100644 solver_application/CMakeLists.txt
 create mode 100644 solver_application/equation.cpp
 create mode 100644 solver_lib/CMakeLists.txt
 create mode 100644 solver_lib/solver.cpp
 create mode 100644 solver_lib/solver.h
```

```bash
git remote add origin https://github.com/n9s6sstd5h-blip/lab03.git
git push -u origin main
```

**Листинг вывода:**
```text
To https://github.com/n9s6sstd5h-blip/lab03.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

---

## 6. Выводы

В ходе выполнения лабораторной работы были изучены и применены:

1. Создание статических библиотек с помощью CMake.
2. Подключение поддиректорий через `add_subdirectory`.
3. Настройка include-директорий через `target_include_directories`.
4. Линковка библиотек и приложений через `target_link_libraries`.
5. Сборка проекта из нескольких библиотек и исполняемых файлов.

Проект успешно конфигурируется, собирается и запускается. Приложения `hello_world` и `solver` работают корректно.
