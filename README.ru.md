<p align="center"><img src="images/icon.png" width="96" alt=""></p>

<h1 align="center">Unreal Project Doctor</h1>

<p align="center"><b>Пойми свой проект на Unreal Engine 5. Найди узкие места. Оптимизируй уверенно.</b><br>
Бесплатное приложение для Windows, macOS и Linux: сканирует проект, показывает проблемы и помогает их исправить.</p>

<p align="center"><a href="README.md">English</a> · Русский</p>

## Скачать

| Система | Файл |
|---|---|
| **Windows** 10 и 11, 64-бит | ⬇️ **[Скачать установщик (.exe)](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor-setup.exe)** · [.msi](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.msi) |
| **macOS** 11 и новее, Apple silicon и Intel | ⬇️ **[Скачать .dmg](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.dmg)** |
| **Linux** x86-64 (Ubuntu 22.04, Debian 12, Fedora 38 и новее) | ⬇️ **[Скачать .AppImage](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.AppImage)** · [.deb](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.deb) · [.rpm](https://github.com/cosong/unreal-project-doctor-releases/releases/latest/download/UnrealProjectDoctor.rpm) |

По ссылкам всегда скачивается последняя версия. Старые версии и список изменений: [все релизы](https://github.com/cosong/unreal-project-doctor-releases/releases)

**Windows.** Запусти файл. Если появится окно **«Система Windows защитила ваш компьютер»**, нажми **«Подробнее»**, затем **«Выполнить в любом случае»**: установщик не подписан платным сертификатом.

**macOS.** Открой `.dmg` и перетащи приложение в **Applications** («Программы»). Приложение не нотаризовано Apple, поэтому перед первым запуском выполни в Терминале:

```bash
xattr -cr "/Applications/Unreal Project Doctor.app"
```

**Linux.** Сделай `.AppImage` исполняемым (`chmod +x`) и запусти, или установи `.deb` либо `.rpm`.

Всё это нужно только при первой установке. Потом добавь свой файл `.uproject` и запусти **быстрое сканирование**.

Дальше приложение обновляется само: новая версия скачивается в фоне и ставится в один клик. Исключение — пакеты `.deb` и `.rpm`: о новой версии приложение сообщит, а поставить её нужно самому.

![Обзор проекта](images/dashboard.png)

## Что умеет

- **Состояние проекта с одного взгляда.** Оценка, самые важные проблемы и ассеты, из-за которых они возникли.
- **Быстрое сканирование без Unreal Editor.** Размер проекта, крупнейшие файлы, дубликаты, кэши, карты и настройки.
- **Глубокое сканирование.** Меши, текстуры, материалы, Blueprints, уровни, свет и зависимости: их читает сам Unreal Engine.
- **Понятные объяснения.** У каждой проблемы написано, почему она важна, как её исправить и насколько точна находка.
- **Исправления с проверкой.** Просмотри правки и примени их в открытом Unreal Editor. Большинство можно там же отменить, об остальных приложение предупредит.
- **Производительность.** Импорт записей CSV Profiler, сравнение прогонов и поиск регрессий по картам.
- **Отчёты.** Сравнение сканов и экспорт в HTML, PDF, CSV и JSON.
- **12 языков интерфейса.** English, Українська, Русский, 简体中文, Español, Português, Français, Deutsch, 日本語, 한국어, Polski, Türkçe.

| Проблемы | Анализ уровней |
|---|---|
| ![Проблемы](images/issues.png) | ![Анализ уровней](images/levels.png) |

![Оптимизация](images/optimize.png)

<sub>На скриншотах демо-данные.</sub>

## Безопасно для проекта

- **Сканирование только читает.** Проект меняется только после твоего подтверждения.
- **Данные остаются на компьютере.** Без регистрации, телеметрии и облака. В сеть приложение выходит, только чтобы проверить и скачать обновления.
- **Бесплатно, без ограничений и рекламы.** Если приложение помогло, можно [поддержать автора на Ko-fi](https://ko-fi.com/tonyholiday).

## Полезно знать

- Приложение сделано для проектов на Unreal Engine 5.
- Быстрое сканирование работает сразу. Для глубокого сканирования и исправлений нужен небольшой плагин редактора: приложение само соберёт его под твою версию движка и установит после подтверждения. Для сборки нужны инструменты C++: Visual Studio в Windows, Xcode в macOS, тулчейн самого движка в Linux.
