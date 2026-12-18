# OPenRTS

## [⬇ Baixar o instalador para Windows (.exe)](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-brasil-alpha1-x64.exe)

**Windows 64 bits · Alpha 1 · Em inglês**

Inclui Red Alert, Tiberian Dawn e Dune 2000. [Ver versão portátil e downloads para Linux](#downloads-da-alpha-1-em-inglês)

O OPenRTS é uma versão independente do [OpenRA](https://github.com/OpenRA/OpenRA) voltada para quem joga em português do Brasil. Nosso primeiro objetivo é traduzir os menus, as descrições de unidades e as missões de **Red Alert**, **Tiberian Dawn** e **Dune 2000**, com termos familiares a quem joga estratégia em tempo real no Brasil.

> **Quer jogar em português?** A tradução já está no código da branch principal (`bleed`) e ainda passa por revisão. Para usá-la hoje, siga as [instruções de compilação](#como-jogar-em-português). Os executáveis da Alpha 1 ainda estão em inglês.

## Downloads da Alpha 1 em inglês

| Sistema | Baixar | Como abrir |
| --- | --- | --- |
| Windows x64 | [Instalador dos três jogos (.exe)](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-brasil-alpha1-x64.exe) | Execute o instalador e escolha o jogo no menu Iniciar. |
| Windows x64 | [Versão portátil dos três jogos (.zip)](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-brasil-alpha1-x64-winportable.zip) | Extraia a pasta inteira e abra `RedAlert.exe`, `TiberianDawn.exe` ou `Dune2000.exe`. |
| Linux x86-64 | [Red Alert](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-Brasil-Red-Alert-alpha1-x86_64.AppImage) · [Tiberian Dawn](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-Brasil-Tiberian-Dawn-alpha1-x86_64.AppImage) · [Dune 2000](https://github.com/victornaoexiste/OPenRTS/releases/download/brasil-alpha1/OpenRA-Brasil-Dune-2000-alpha1-x86_64.AppImage) | Baixe o AppImage do jogo escolhido. Nas propriedades do arquivo, permita a execução e abra o arquivo. |

A Alpha 1 saiu com o nome **OpenRA Brasil**. Os arquivos para Windows não têm assinatura digital. Consulte as [notas da versão e as somas SHA-256](https://github.com/victornaoexiste/OPenRTS/releases/tag/brasil-alpha1).

Na primeira vez que abrir o jogo, escolha **Quick Install** (Instalação rápida) para baixar os arquivos básicos. Para importar músicas e vídeos de uma cópia original compatível, escolha **Advanced Install** (Instalação avançada).

## Como jogar em português

1. Instale o [SDK do .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0). No Linux, instale também o `make`.
2. [Baixe o código com a tradução (.zip)](https://github.com/victornaoexiste/OPenRTS/archive/refs/heads/bleed.zip) e extraia o conteúdo.
3. Abra um terminal na pasta que contém o arquivo `OpenRA.slnx` e execute os comandos do seu sistema.

**Windows — PowerShell**

```powershell
dotnet build
.\launch-game.cmd Game.Mod=ra
```

**Linux — Terminal**

```bash
make
./launch-game.sh Game.Mod=ra
```

Esses comandos abrem o Red Alert. Para jogar Tiberian Dawn, troque `Game.Mod=ra` por `Game.Mod=cnc`. Para Dune 2000, use `Game.Mod=d2k`. Veja também os [requisitos de compilação em inglês](INSTALL.md).

## Como ajudar na tradução

A primeira tradução usou ferramentas automáticas e teve revisão parcial. Se encontrar uma frase confusa, um nome de unidade incorreto ou um texto que não cabe na tela, indique o jogo, a tela ou missão, o texto atual e sua sugestão em português brasileiro.

Os textos ficam em arquivos Fluent (`.ftl`). Comece pela [interface compartilhada](mods/common/fluent) ou pelos textos de [Red Alert](mods/ra/fluent), [Tiberian Dawn](mods/cnc/fluent) e [Dune 2000](mods/d2k/fluent). Ao editar, preserve os identificadores e as variáveis como `{ $player }`.

Ao abrir um pedido de alteração (*pull request*), confira se o destino é **`victornaoexiste/OPenRTS`**, branch **`bleed`**.

## Créditos e licença

O OPenRTS deriva do trabalho dos [desenvolvedores e colaboradores do OpenRA](AUTHORS). A Electronic Arts não endossa este projeto nem oferece suporte a ele.

Copyright © OpenRA Developers and Contributors. O código é distribuído sob a [GNU GPL versão 3 ou posterior](COPYING).
