# Velosthia

RPG tático por turnos, para um jogador, sem internet. Você explora um mundo inspirado no folclore do leste europeu,
conversa, escolhe um ofício e luta em tabuleiro, casa a casa.

![Tela de título](imagens/titulo.jpg)

**Versão atual: 0.0.1-alpha.** A campanha vai do começo ao fim, mas é uma versão de teste: há arestas, e partidas
salvas podem deixar de abrir numa versão futura.

## Baixar

Os arquivos ficam em [Releases](https://github.com/mlucascosta/velosthia-game/releases).

| Sistema | Arquivo | Como instalar |
| --- | --- | --- |
| Windows 10 ou 11, 64 bits | `…-windows-x86_64-instalador.exe` | Abra e siga os passos. Não pede administrador. |
| Windows, sem instalar | `…-windows-x86_64.zip` | Extraia a pasta e abra `Velosthia.exe`. |
| Linux, 64 bits | `…-linux-x86_64.AppImage` | `chmod +x` no arquivo e abra. |
| Linux, em pasta | `…-linux-x86_64.tar.gz` | Extraia e rode `./Velosthia`. |
| macOS 11 ou mais novo, Apple Silicon | `…-macos.dmg` | Arraste o Velosthia para Aplicativos. |

Se o arquivo do seu sistema não está na lista da versão, ele ainda não foi feito.

### O sistema avisa que o programa é desconhecido

O jogo ainda não tem assinatura paga da Microsoft nem da Apple, e por isso o aviso aparece na primeira vez. Baixe
só por esta página e confira o arquivo com o `SHA256SUMS.txt` da versão.

- **Windows:** clique em *Mais informações* e depois em *Executar assim mesmo*.
- **macOS:** tente abrir, feche o aviso e vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*.

### O que o computador precisa ter

- 4 GB de memória (o jogo usa até cerca de 2 GB) e 1 GB livre em disco depois de instalado;
- placa de vídeo com Vulkan, DirectX 12 ou Metal;
- no Linux, os drivers de Vulkan (`mesa-vulkan-drivers` ou os da NVIDIA) e ALSA para o som.

Se rodar ou deixar de rodar no seu, conte numa issue.

## Jogar

![Uma luta na ponte](imagens/luta.jpg)

| | |
| --- | --- |
| Andar, conversar, atacar um grupo | clique |
| Começar a luta | escolha uma casa azul e aperte Enter |
| Feitiços da barra | 1 a 9 |
| Encerrar o turno | Espaço |
| Ver as casas em perigo | D |
| Desistir de um feitiço, fechar janela, menu | Esc |

As teclas podem ser trocadas em *Atalhos*, no menu, e dá para jogar com controle. A ajuda completa está no menu do jogo.

![Um lugar do mundo](imagens/mundo.jpg)
![Uma masmorra](imagens/masmorra.jpg)
![O inventário](imagens/inventario.jpg)

## Onde fica a partida salva

| Sistema | Pasta |
| --- | --- |
| Windows | `%APPDATA%\Velosthia` |
| macOS | `~/Library/Application Support/Velosthia` |
| Linux | `~/.local/share/Velosthia` |

Atualizar ou desinstalar o jogo não apaga essa pasta. Para se garantir, copie-a antes de trocar de versão.

## Atualizar

O jogo não se conecta à internet e não se atualiza sozinho. O botão **Atualizações**, na tela de título, abre a página
de versões. Baixe a nova e instale por cima. O que mudou está no [CHANGELOG](CHANGELOG.md).

## Achou um problema?

Abra uma [issue](https://github.com/mlucascosta/velosthia-game/issues/new/choose). Se o jogo fechou sozinho, anexe o
`relato-de-erro.txt`, que fica na pasta da partida salva.

## O que vem a seguir

- lugar das pessoas nos mapas;
- agressividade dos inimigos;
- animações de andar;
- o que vocês relatarem nas issues.

## Licença

Copyright (c) 2026 Mario Costa. Jogar é de graça; o código e a arte não são abertos. Leia a [LICENSE](LICENSE).
As licenças de terceiros vão na pasta `licencas` de cada pacote.
