<img src="scripts/branding/src/tile-macos.svg" alt="" width="96">

# ArmDesk

[![Сборка выпуска](../../actions/workflows/flutter-nightly.yml/badge.svg)](../../actions/workflows/flutter-nightly.yml)
[![Тесты](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)
[![Последний выпуск](https://img.shields.io/github/v/release/armilenru/armdesk)](../../releases/latest)
[![Лицензия: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENCE)

[English version](README.md)

ArmDesk это форк клиента удалённого рабочего стола
[RustDesk](https://github.com/rustdesk/rustdesk). Его собирает ИТ-студия
[ARMILEN](https://www.armilen.ru) для поддержки своих клиентов. Человек
запускает программу, и наш специалист подключается к его экрану, а адрес
сервера и ключ вводить не нужно: клиент заранее настроен на наши серверы и
выходит под нашим именем. Сборка независимая: проект RustDesk с ней не связан
и её не одобрял.

## Быстрый старт

1. Скачайте ArmDesk для Windows, macOS, Linux или Android на
   https://www.armilen.ru/support. Те же файлы приложены к
   [релизам](../../releases) этого репозитория.
2. Запустите его. На Windows и Linux программа работает без установки и прав
   администратора.
3. Продиктуйте специалисту ARMILEN ID и одноразовый пароль из главного окна.

## Отличия от RustDesk

- Своё имя, значки, логотипы и акцентный цвет.
- По умолчанию подключается к нашим серверам `hbbs`/`hbbr` с нашим ключом
  сервера.
- Вход в учётную запись и адресная книга работают через наш сервер API, а не
  через публичный сервер RustDesk.
- Новую версию проверяет на www.armilen.ru и по умолчанию обновляется сам. В
  RustDesk автообновление выключено; здесь его отключает галка «Auto update»
  в настройках.
- Ссылка на политику конфиденциальности ведёт на
  https://www.armilen.ru/legal/armdesk-privacy.

Всё остальное это код RustDesk.

## Версии

Номер версии читается как `<версия RustDesk>-<сборка ArmDesk>`: `1.5.0-1` это
первая сборка ArmDesk на основе RustDesk 1.5.0. Новые версии RustDesk
вливаются по мере выхода.

## Состояние

ArmDesk ведёт ARMILEN, им пользуются наши клиенты. Исправления выходят только
в последней версии. Вопросы: info@armilen.ru.

## Сообщить о проблеме

- Ошибка в ArmDesk: напишите на info@armilen.ru шаги, что ожидали и что
  получили.
- Ошибка, которая есть и в RustDesk: сообщите о ней
  [RustDesk](https://github.com/rustdesk/rustdesk/issues), и исправление
  дойдёт до обоих.
- Уязвимость: сообщите закрыто, как описано в
  [политике безопасности](.github/SECURITY.md).

Пул-реквесты принимаем: куда идёт правка и что ей нужно, сказано в
[руководстве для участников](.github/CONTRIBUTING.md).

## Сборка

Собирается так же, как RustDesk: порядок описан в его
[README](https://github.com/rustdesk/rustdesk#readme). Сборки для релизов
делает GitHub Actions в этом репозитории.

## Лицензия

AGPL-3.0, как у RustDesk: текст в файле [LICENCE](LICENCE). Исходный код
каждой выпущенной сборки лежит в этом репозитории.
