# C

![License](https://img.shields.io/github/license/svetlyobg/C)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/C)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/C)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/C)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/C)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/C)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Учебни примери и упражнения за начинаещи по програмиране на езика **C**, както и презентация на български за работа със символни низове в C++.

### Съдържание

| Файл | Тема |
| --- | --- |
| `intro.c` | Първа програма на C (`Hello World`) |
| `4.PrintTextOnTheScreen.c` | Извеждане на текст на екрана с `printf` |
| `6.ConversionCharacters.c` | Форматиращи спецификатори (`%s`, `%d`, `%f`, `%.2f`) |
| `7.Variables.c` | Променливи от тип `int` и изчисления |
| `8.String.c` | Символен низ като масив от `char` |
| `9.INeedArrays.c` | Промяна на елементи в масив и копиране на низове със `strcpy` |
| `10.CreatingHeaderFile.c`, `10.svetInfo.h` | Създаване и включване на собствен header файл и `#define` макроси |
| `11.GettingInputWithScanf.c` | Интерактивно четене на вход от конзолата със `scanf` |
| `12.MathOperations.c` | Основни аритметични операции (`+`, `-`, `*`, `/`, `%`) |
| `cTemplate.txt` | Минимален шаблон за нова програма на C |
| `PITCHME.md`, `PITCHME.yaml` | Примерни GitPitch файлове за презентация |
| `strings/` | GitPitch / Reveal.js презентация за символни низове в C++ (`PITCHME.md`, `PITCHME.yaml`, `PITCHME.css`) |

### Структура на хранилището

```text
C/
├── .gitignore
├── 10.CreatingHeaderFile.c
├── 10.svetInfo.h
├── 11.GettingInputWithScanf.c
├── 12.MathOperations.c
├── 4.PrintTextOnTheScreen.c
├── 6.ConversionCharacters.c
├── 7.Variables.c
├── 8.String.c
├── 9.INeedArrays.c
├── CLAUDE.md
├── cTemplate.txt
├── intro.c
├── LICENSE
├── PITCHME.md
├── PITCHME.yaml
├── README.md
└── strings/
    ├── PITCHME.css
    ├── PITCHME.md
    └── PITCHME.yaml
```

### Изисквания

- Компилатор за езика C — например [GCC](https://gcc.gnu.org/) (на Windows чрез MinGW-w64 / MSYS2) или [Clang](https://clang.llvm.org/).

### Употреба

Компилиране и стартиране на пример (Linux / macOS):

```bash
gcc intro.c -o intro
./intro
```

Очакван резултат:

```text
Hello World
```

Пример с извеждане на текст (Windows PowerShell с MinGW-w64):

```powershell
gcc 4.PrintTextOnTheScreen.c -o 4.PrintTextOnTheScreen.exe
.\4.PrintTextOnTheScreen.exe
```

Очакван резултат:

```text
Svetlyo is awsome
Svetlyo is cool
```

### Бележки

- `11.GettingInputWithScanf.c` използва `scanf("%s", ...)` без ограничение за дължината на входа — примерът е само за учебни цели и не е предназначен за продукционна употреба.
- Презентацията в `strings/PITCHME.md` е написана за C++ (`cin`/`cout` и `char` масиви) във формат за GitPitch / Reveal.js.

### Лиценз

Този проект се разпространява под лиценза MIT — вижте [LICENSE](LICENSE).

---

## English

Beginner programming lessons and code examples in **C**, plus a Bulgarian slide deck covering character-array strings in C++.

### Contents

| File | Topic |
| --- | --- |
| `intro.c` | First C program (`Hello World`) |
| `4.PrintTextOnTheScreen.c` | Printing text to the console with `printf` |
| `6.ConversionCharacters.c` | Format specifiers (`%s`, `%d`, `%f`, `%.2f`) |
| `7.Variables.c` | `int` variables and basic calculations |
| `8.String.c` | Null-terminated string as a `char` array |
| `9.INeedArrays.c` | Modifying array elements and copying strings with `strcpy` |
| `10.CreatingHeaderFile.c`, `10.svetInfo.h` | Creating and including a custom header file and `#define` macros |
| `11.GettingInputWithScanf.c` | Interactive console input with `scanf` |
| `12.MathOperations.c` | Basic arithmetic operators (`+`, `-`, `*`, `/`, `%`) |
| `cTemplate.txt` | Minimal starter template for a C program |
| `PITCHME.md`, `PITCHME.yaml` | Sample GitPitch slide deck files |
| `strings/` | GitPitch / Reveal.js presentation on strings in C++ (`PITCHME.md`, `PITCHME.yaml`, `PITCHME.css`) |

### Repository Structure

```text
C/
├── .gitignore
├── 10.CreatingHeaderFile.c
├── 10.svetInfo.h
├── 11.GettingInputWithScanf.c
├── 12.MathOperations.c
├── 4.PrintTextOnTheScreen.c
├── 6.ConversionCharacters.c
├── 7.Variables.c
├── 8.String.c
├── 9.INeedArrays.c
├── CLAUDE.md
├── cTemplate.txt
├── intro.c
├── LICENSE
├── PITCHME.md
├── PITCHME.yaml
├── README.md
└── strings/
    ├── PITCHME.css
    ├── PITCHME.md
    └── PITCHME.yaml
```

### Requirements

- A C compiler — such as [GCC](https://gcc.gnu.org/) (via MinGW-w64 / MSYS2 on Windows) or [Clang](https://clang.llvm.org/).

### Usage

Compile and run an example (Linux / macOS):

```bash
gcc intro.c -o intro
./intro
```

Expected output:

```text
Hello World
```

Example printing text to the screen (Windows PowerShell with MinGW-w64):

```powershell
gcc 4.PrintTextOnTheScreen.c -o 4.PrintTextOnTheScreen.exe
.\4.PrintTextOnTheScreen.exe
```

Expected output:

```text
Svetlyo is awsome
Svetlyo is cool
```

### Notes

- `11.GettingInputWithScanf.c` uses `scanf("%s", ...)` without field-width bounds — it is intended for beginner learning only, not production code.
- The slide deck in `strings/PITCHME.md` covers C++ (`cin`/`cout` and `char` arrays) using GitPitch / Reveal.js Markdown format.

### License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
