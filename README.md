<p align="center">
  <a name="nix-config"></a><img src="docs/material-you-suite.svg" width="100%" alt="nix-config">
</p>

<p align="center">
  Снимок конфигурации NixOS без flakes. Он хранит настройки одной машины. Современные проекты Material You подключаются отдельно.
</p>

<p align="center">
  <a href="#перед-использованием"><img src="docs/readme/info.svg" width="202" alt="Перед переносом"></a>
  <a href="#что-здесь"><img src="docs/readme/code.svg" width="111" alt="Файлы"></a>
  <a href="docs/PROJECT-MAP.md"><img src="docs/readme/book.svg" width="108" alt="Карта"></a>
</p>

<p align="center">
  <sub><a href="#экосистема-material-you">Экосистема Material You</a></sub>
</p>

Здесь используются `configuration.nix` и `hardware-configuration.nix`. Файла `flake.nix` в этом снимке нет.

## Что здесь

| Файл | Назначение |
|---|---|
| [configuration.nix](configuration.nix) | Базовая системная конфигурация: сеть, загрузчик, пакеты и службы. |
| [hardware-configuration.nix](hardware-configuration.nix) | Конфигурация оборудования и файловых систем исходной машины. |

## Перед использованием

- Сравни файлы со своей конфигурацией. Не копируй аппаратный файл или настройки дисков и загрузчика как есть.
- Сохрани значение `system.stateVersion`, которое соответствует первой установке твоей системы. Значение в этом снимке относится к исходной машине.
- Сначала проверь конфигурацию сборкой без активации. Только затем решай, что переносить в рабочую систему.

## Экосистема Material You

Эти проекты подключаются отдельно; перечисление не означает, что они уже используются в этом снимке.

[Wallpaper-MY](https://github.com/Kostr2007/Wallpaper-MY) · генератор обоев  
[Wallpaper-Parallax-i3](https://github.com/Kostr2007/Wallpaper-Parallax-i3) · движение обоев  
[Grub-MY](https://github.com/Kostr2007/Grub-MY) · экран загрузки

<p align="center">
  <a href="https://github.com/Kostr2007#проекты">Все проекты</a> · <a href="https://github.com/Kostr2007/Forma-M3">Forma M3</a>
</p>

<sub><a href="https://github.com/NixOS/branding">NixOS Logo</a> © Simon Frankau, Tim Cuthbertson &amp; Daniel Baker · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · Адаптированы цвет, масштаб и движение.</sub>
