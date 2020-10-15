Для работы с Haskell достаточно текстового редактора и базовых навыков работы в терминале (для запуска компилятора и интерактивного интерпретатора, например). Но многие задаются вопросом, можно ли получить бо́льшую поддержку языка в любимом редакторе или среде разработки. Для таковых вопрошающих и создана эта страница.

## Содержание

Редакторы кода и интегрированные среды разработки:
- [Atom](#atom)
- [Emacs](#emacs)
- [Intellij Idea](#intellij-idea)
- [Visual Studio Code](#visual-studio-code)
- [Vim](#vim)
- [NeoVim](#neovim)
- [Sublime Text](#sublime-text)
- [Haskell for Mac](#haskell-for-mac)

## Atom

- [Atom Haskell](https://atom-haskell.github.io/)

  Там предлагается пакет, тянущий за собой кучу тормозного и плохо совместимого говна.
  Лучше посмотрите сами на этот список и выберите, что вам интересно.

## Emacs

- [Haskell mode](https://haskell.github.io/haskell-mode/) - основной "режим", нужен всегда.
- Расширенная поддержка Haskell с применением внешних программ (выбрать один из вариантов):
  - [intero](https://commercialhaskell.github.io/intero/)
  - [Haskell IDE Engine][hie]

## IntelliJ IDEA

- **IDE**
  - https://rikvdkleij.github.io/intellij-haskell/
  - http://haskforce.com/

## Visual Studio Code

После появления официального проекта [haskell-language-server](https://github.com/haskell/haskell-language-server), реализующего интеграцию с редакторами по протоколу LSP, сделать из VSCode IDE для Haskell стало чуть проще:
1. Первым делом необходимо установить из маркетплейса расширение [Haskell](https://marketplace.visualstudio.com/items?itemName=haskell.haskell), которое в качестве зависимости установит [Haskell Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=justusadam.language-haskell). После открытия любого файла с кодом на Haskell расширение в автоматическом режиме определит системную версию GHC и скачает соответствующий бинарный файл `haskell-language-server-<version>-<os>-<ghc version>` и скрипт `haskell-langugae-server-wrapper-<version>-<os>`.
2. Для автоформатирования кода можно установить [Ormolu](https://github.com/tweag/ormolu)/[Fourmolu](https://github.com/parsonsmatt/fourmolu), [Brittany](https://github.com/lspitzner/brittany/), [Floskell](https://github.com/ennocramer/floskell) или [Stylish Haskell](https://github.com/jaspervdj/stylish-haskell) — выбрать форматтер можно в настройках VSCode.
3. По желанию можно установить также плагин [hlint](https://marketplace.visualstudio.com/items?itemName=lunaryorn.hlint)
    (требует установки утилиты [hlint][]).

**Решение возможных проблем**

Если вдруг по какой-то причине вы замечаете, что в редакторе недоступна функциональность, которая есть в changelog haskell-language-server (вроде Evaluate), то проще всего найти расположение файлов haskell-language-server и haskell-language-server-wrapper, и удалить их. После перезагрузки редактора скачаются файлы из наиболее актуального релиза. 

## Vim

  - [Vim page on haskell wiki](https://wiki.haskell.org/Vim) - набор общих советов и список основных плагинов
  - [ghc-mod](https://github.com/eagletmt/ghcmod-vim) - обертка для `ghc-mod`
  - [hdevtools](https://github.com/bitc/vim-hdevtools) - обертка для `hdevtools`

## NeoVim

  - [haskell-vim](https://github.com/neovimhaskell/haskell-vim) - набор полезных скриптов для NeoVim

## Sublime Text
  - Есть привязка к [Haskell IDE Engine][hie]:
    - Ставим плагин Language Server Protocol, прописываем в настройках этого плагина путь к `hie`/`hie-wrapper` согласно инструкции из README [Haskell IDE Engine][hie]
    - запускаем `sublime` через стак, чтобы `hie` увидел все нужные пакеты и бинарники, например, в корне проекта `stack exec -- sublime .` ([здесь](../Установка-вспомогательных-программ-для-разработки-на-Haskell-с-помощью-stack) есть более подробное объяснение этого приёма)

## Haskell for Mac

Отдельный проект коммерческой среды для Haskell, больше подходящей для изучения языка, чем в качестве IDE для полноценной разработки: http://haskellformac.com

[hie]: https://github.com/haskell/haskell-ide-engine
[hlint]: https://hackage.haskell.org/package/hlint
[stylish-haskell]: https://hackage.haskell.org/package/stylish-haskell
