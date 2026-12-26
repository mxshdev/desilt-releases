# Desilt

Чистит компьютер так, что не страшно нажать кнопку: показывает, что удалит и почему это безопасно, удаляет ровно это, а лишнее даёт вернуть.

[In English](#in-english) · [Скачать](https://github.com/mxshdev/desilt-releases/releases/latest)

![Главная Desilt](window-ru.png)

## Установить на Mac

Нужны macOS 14 или новее и процессор Apple (M1 и новее).

1. Скачайте файл `.dmg`, откройте его и перетащите Desilt в «Программы».
2. Откройте Desilt. macOS остановит запуск: сборка пока не подписана сертификатом Apple.
3. Если доверяете файлу с этой страницы, откройте «Системные настройки» → «Конфиденциальность и безопасность», внизу нажмите «Всё равно открыть».

Дальше Desilt обновляется сам, по кнопке в окне. После обновления macOS может снова попросить доступ к диску.

## Linux

Распакуйте `desilt-…-linux-x86_64.tar.gz` и запустите `bin/desilt-window` или `bin/desilt`. Проверено на Debian 13; на системах с более старой glibc не запустится. Обновлять нужно вручную.

## Что уходит с компьютера

Ничего о вас. Desilt спрашивает на этой странице, есть ли новая версия; это выключается в настройках.

---

## In English

Cleans a computer without making you afraid of the button: shows what it will delete and why that is safe, deletes exactly that, and lets you take back what would not come back by itself.

[Download](https://github.com/mxshdev/desilt-releases/releases/latest)

![Home of Desilt](window-en.png)

### Install on a Mac

macOS 14 or newer and an Apple processor (M1 or newer).

1. Download the `.dmg`, open it and drag Desilt into Applications.
2. Open Desilt. macOS will stop it: the build is not signed with an Apple certificate yet.
3. If you trust the file from this page, open System Settings → Privacy & Security and press "Open Anyway" at the bottom.

From then on Desilt updates itself by a button in its window. After an update macOS may ask for access to the disk again.

### Linux

Unpack `desilt-…-linux-x86_64.tar.gz` and start `bin/desilt-window` or `bin/desilt`. Tried on Debian 13; it does not start where glibc is older. Updates are by hand.

### What leaves the computer

Nothing about you. Desilt asks this page whether there is a newer version; that can be switched off in its settings.

---

This repository holds only the built program and the file it learns about updates from. All rights reserved; terms of use are in [LICENSE](LICENSE).
