# Desilt

> **Desilt теперь Detilt.** Новые версии для Mac, Windows и Linux: [detilt-releases](https://github.com/mxshdev/detilt-releases). Установленный на Mac Desilt обновится сам, по кнопке в окне; ключи, настройки и всё, что можно вернуть, останутся на месте.
>
> **Desilt is Detilt now.** New versions for a Mac, Windows and Linux: [detilt-releases](https://github.com/mxshdev/detilt-releases). Desilt on a Mac updates itself with the button in its window; keys, settings and everything that can be put back stay.

Чистит компьютер так, что не страшно нажать кнопку: показывает, что удалит и почему это безопасно, удаляет ровно это и заранее говорит, что потом можно вернуть, а что нет.

[In English](#in-english) · [Скачать](https://github.com/mxshdev/desilt-releases/releases/latest)

![Главная Desilt](window-ru.png)

## Установить на Mac

Нужны macOS 14 или новее и процессор Apple (M1 и новее).

1. Скачайте файл `.dmg`, откройте его и перетащите Desilt в «Программы».
2. Откройте Desilt. macOS остановит запуск: сборка пока не подписана сертификатом Apple.
3. Если доверяете файлу с этой страницы, откройте «Системные настройки» → «Конфиденциальность и безопасность», внизу нажмите «Всё равно открыть».

Дальше Desilt обновляется сам, по кнопке в окне. После обновления macOS может снова попросить доступ к диску.

## Linux

Распакуйте `desilt-…-linux-x86_64.tar.gz` и запустите `bin/desilt-window` или `bin/desilt`. Нужна glibc 2.39 или новее: Debian 13, Ubuntu 24.04. Проверено на Debian 13. Обновлять нужно вручную.

## Что уходит с компьютера

Ничего о вас. Сам Desilt спрашивает только, есть ли здесь новая версия; это выключается в настройках. Проверка скорости и списки сайтов обращаются к сети, когда вы нажали их кнопку.

---

## In English

Cleans a computer without making you afraid of the button: shows what it will delete and why that is safe, deletes exactly that, and says beforehand what can be put back and what cannot.

[Download](https://github.com/mxshdev/desilt-releases/releases/latest)

![Home of Desilt](window-en.png)

### Install on a Mac

macOS 14 or newer and an Apple processor (M1 or newer).

1. Download the `.dmg`, open it and drag Desilt into Applications.
2. Open Desilt. macOS will stop it: the build is not signed with an Apple certificate yet.
3. If you trust the file from this page, open System Settings → Privacy & Security and press "Open Anyway" at the bottom.

From then on Desilt updates itself by a button in its window. After an update macOS may ask for access to the disk again.

### Linux

Unpack `desilt-…-linux-x86_64.tar.gz` and start `bin/desilt-window` or `bin/desilt`. It needs glibc 2.39 or newer: Debian 13, Ubuntu 24.04. Tried on Debian 13. Updates are by hand.

### What leaves the computer

Nothing about you. By itself Desilt only asks whether there is a newer version here; that can be switched off in its settings. The speed test and the lists of sites use the network when you press their button.

---

This repository holds only the built program and the file it learns about updates from. All rights reserved; terms of use are in [LICENSE](LICENSE).
