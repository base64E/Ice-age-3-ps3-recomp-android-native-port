🇬🇧 Ice Age 3 — Android Port

Version 1.0.0

A native Android ARM64 port of Ice Age 3, built around a PS3 PowerPC (PPU/SPU) static recompilation approach with a custom runtime and Vulkan rendering backend.

This project aims to bring the original game experience to Android devices without relying on traditional console emulation, Winlator, or Wine.

Features

- Native Android ARM64 application.
- PPU and SPU static recompilation infrastructure.
- Vulkan-based graphics rendering.
- Dynamic resolution scaling.
- Touchscreen controls with an editable layout.
- External gamepad, keyboard, and mouse input support.
- Save import and export through Android Storage Access Framework.
- Automatic save backups.
- English, Russian, and Kazakh interface.
- Runtime diagnostics and settings.

Graphics Settings

The rendering system supports several resolution targets:

- 640×360
- 960×540
- 1280×720
- 1920×1080

Additional options include VSync, screen rotation, and graphics scaling.

Touch Controls

The touch interface allows users to:

- Adjust button and joystick sizes.
- Change button opacity.
- Hide or show individual controls.
- Use grid snapping when editing the layout.

Compatibility

Designed for Android ARM64 devices.

Performance and compatibility depend on the device's processor, GPU, memory, and graphics driver.

Build Status

Version 1.0.0 includes the Android application, runtime integration, input systems, save management, and Vulkan rendering components.

Automated checks:

- Overlay checks: 27/27 passed.
- Python tests: 87 passed, 2 skipped.
- Java and workflow validation completed.

Note: A successful build does not necessarily mean that the full game has been verified on every Android device. Actual gameplay compatibility and performance may vary.

Disclaimer

This project is an independent, unofficial fan-made project and is not affiliated with or endorsed by Activision, Blue Sky Studios, or other rights holders.

Game files are not included. Users must provide their own legally obtained game files.

## Licenses

- `ps3recomp` — MIT License (Ned Heller / sp00nznet).

---

🇰🇿 Ice Age 3 — Android порты

Нұсқа: 1.0.0

Ice Age 3 ойынының Android ARM64 құрылғыларына арналған төл порты. Жоба PS3 PowerPC (PPU/SPU) кодын статикалық қайта компиляциялау тәсіліне, арнайы runtime жүйесіне және Vulkan графикалық жүйесіне негізделген.

Мақсат — дәстүрлі консоль эмуляторларын, Winlator немесе Wine қолданбай, түпнұсқа ойын тәжірибесін Android құрылғыларына бейімдеу.

Мүмкіндіктері

- Android ARM64 үшін төл қолданба.
- PPU және SPU статикалық қайта компиляциялау инфрақұрылымы.
- Vulkan арқылы графиканы көрсету.
- Ажыратымдылықты динамикалық реттеу.
- Өзгертуге болатын сенсорлық басқару жүйесі.
- Геймпад, пернетақта және тінтуірді қолдау.
- Android Storage Access Framework арқылы сақталған ойындарды импорттау және экспорттау.
- Сақтау файлдарының автоматты резервтік көшірмесі.
- Қазақша, орысша және ағылшынша интерфейс.
- Жүйе диагностикасы мен баптаулары.

Графикалық баптаулар

Қолдау көрсетілетін ажыратымдылық нұсқалары:

- 640×360
- 960×540
- 1280×720
- 1920×1080

Қосымша VSync, экран бағыты және графикалық масштабтау параметрлері бар.

Сенсорлық басқару

Басқару интерфейсінде:

- Батырмалар мен джойстик өлшемін өзгертуге;
- Батырмалардың мөлдірлігін реттеуге;
- Жеке басқару элементтерін жасыруға немесе көрсетуге;
- Тор бойынша орналастыруға болады.

Үйлесімділік

Android ARM64 құрылғыларына арналған.

Ойынның өнімділігі мен үйлесімділігі құрылғының процессорына, графикалық процессорына, жедел жадына және графикалық драйверіне байланысты.

Жоба күйі

1.0.0 нұсқасында Android қолданбасы, runtime интеграциясы, басқару жүйелері, сақтау файлдарын басқару және Vulkan графикалық компоненттері қамтылған.

Автоматты тексеру нәтижелері:

- Overlay тексерістері: 27/27 сәтті өтті.
- Python тесттері: 87 сәтті, 2 өткізіліп жіберілді.
- Java және GitHub Actions workflow тексерістері аяқталды.

Ескерту: Қолданбаның сәтті құрастырылуы ойынның барлық Android құрылғыларында толық жұмыс істейтініне кепілдік бермейді. Нақты ойын барысындағы үйлесімділік пен өнімділік құрылғыға байланысты өзгеруі мүмкін.

Құқықтық ескерту

Бұл — тәуелсіз, ресми емес фанаттық жоба. Ол Activision, Blue Sky Studios немесе басқа құқық иелерімен байланысты емес және олардың қолдауына ие емес.

Ойын файлдары жоба құрамына кірмейді. Пайдаланушы ойын файлдарын заңды түрде өзі қамтамасыз етуі тиіс.

## Лицензиялар

- `ps3recomp` — MIT лицензиясы (Ned Heller / sp00nznet).

---

🇷🇺 Ice Age 3 — Android-порт

Версия: 1.0.0

Нативный порт Ice Age 3 для устройств Android ARM64. Проект основан на статической перекомпиляции кода PS3 PowerPC (PPU/SPU), собственной runtime-системе и графическом API Vulkan.

Цель проекта — адаптировать оригинальную игру для Android без использования традиционных эмуляторов консолей, Winlator или Wine.

Возможности

- Нативное Android-приложение ARM64.
- Инфраструктура статической перекомпиляции PPU и SPU.
- Рендеринг графики через Vulkan.
- Динамическое масштабирование разрешения.
- Настраиваемое сенсорное управление.
- Поддержка геймпадов, клавиатуры и мыши.
- Импорт и экспорт сохранений через Android Storage Access Framework.
- Автоматическое резервное копирование сохранений.
- Интерфейс на русском, казахском и английском языках.
- Диагностика и системные настройки.

Настройки графики

Поддерживаемые варианты разрешения:

- 640×360
- 960×540
- 1280×720
- 1920×1080

Также доступны настройки VSync, ориентации экрана и графического масштабирования.

Сенсорное управление

Пользователь может:

- Изменять размеры кнопок и джойстиков.
- Настраивать прозрачность кнопок.
- Скрывать и отображать отдельные элементы управления.
- Использовать привязку к сетке при настройке расположения.

Совместимость

Проект предназначен для устройств Android ARM64.

Производительность и совместимость зависят от процессора, графического ускорителя, объёма оперативной памяти и версии графического драйвера.

Состояние проекта

В версии 1.0.0 реализованы Android-приложение, интеграция runtime, системы управления, работа с сохранениями и графические компоненты Vulkan.

Результаты автоматических проверок:

- Проверки Overlay: 27/27 успешно.
- Тесты Python: 87 пройдены, 2 пропущены.
- Проверки Java и GitHub Actions workflow завершены.

Примечание: Успешная сборка приложения не гарантирует полноценную работу игры на всех Android-устройствах. Совместимость и производительность непосредственно в игре могут различаться.

Отказ от ответственности

Это независимый неофициальный фанатский проект, не связанный с Activision, Blue Sky Studios или другими правообладателями и не одобренный ими.

Файлы игры не входят в состав проекта. Пользователь должен самостоятельно предоставить законно полученные игровые файлы.

## Лицензии

- `ps3recomp` — лицензия MIT (Ned Heller / sp00nznet).