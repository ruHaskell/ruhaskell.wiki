Для работы с Haskell достаточно текстового редактора и базовых навыков работы в терминале (для запуска компилятора и интерактивного интерпретатора, например). Но многие задаются вопросом, можно ли получить бо́льшую поддержку языка в любимом редакторе или среде разработки. Для таковых вопрошающих и создана эта страница.

## Содержание

Редакторы кода и интегрированные среды разработки:
- [Atom](#atom)
- [Emacs](#emacs)
- [Intellij Idea](#intellij-idea)
- [VisualStudio Code](#visualstudio-code)
- [Vim](#vim)
- [NeoVim](#neovim)
- [Sublime Text](#sublime-text)

## Atom

- [Atom Haskell](https://atom-haskell.github.io/)

  Там предлагается пакет, тянущий за собой кучу тормозного и плохо совместимого говна.
  Лучше посмотрите сами на этот список и выберите, что вам интересно.

## Emacs

- [Haskell mode](https://haskell.github.io/haskell-mode/) - основной "режим", нужен всегда.
- Расширенная поддержка Haskell с применением внешних программ (выбрать один из вариантов):
  - [intero](https://commercialhaskell.github.io/intero/)
  - [Haskell IDE Engine][hie]

## Intellij Idea

- **IDE**
  - https://rikvdkleij.github.io/intellij-haskell/
  - http://haskforce.com/ (не обновлялась с июля 2018)

## VisualStudio Code

- **Обязательный минимум**
  - [Haskell Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=justusadam.language-haskell)
- **Полезности**
  - [hlint](https://marketplace.visualstudio.com/items?itemName=lunaryorn.hlint)
    (требует установки [hlint][])
  - [stylish-haskell](https://marketplace.visualstudio.com/items?itemName=vigoo.stylish-haskell)
    (требует установки [stylish-haskell][])
- **IDE**
  - [Haskell Language Server](https://marketplace.visualstudio.com/items?itemName=alanz.vscode-hie-server)
    (требует установки [Haskell IDE Engine][hie])

  - [Haskelly](https://marketplace.visualstudio.com/items?itemName=UCL.haskelly)

    Смотрите раздел `Installation` в документации.

    `stack-run` лучше установить не через `stack`, а из другого [репозитория](https://github.com/andrevdm/stack-run), где исправлены ошибки совместимости с `lts-11.4`. Устанавливается командой `stack install` в папке, куда сделан `git clone`.

    Не умеет показывать сообщения об ошибках в `Problems`. Это умеет `Haskero`, можно поставить дополнительно.

  - [Haskero](https://marketplace.visualstudio.com/items?itemName=Vans.haskero)

    Если не хватает кнопочек `Stack Build/Stack Run` - ставьте дополнительно `Haskelly`.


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

[hie]: https://github.com/haskell/haskell-ide-engine
[hlint]: https://hackage.haskell.org/package/hlint
[stylish-haskell]: https://hackage.haskell.org/package/stylish-haskell
