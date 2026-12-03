<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

A reclamação mais comum nas análises negativas da Steam: só dá para salvar em checkpoints fixos. Um pulo errado, um bug
ou um urso, e o grupo inteiro volta; e recarregar joga fora os reparos feitos desde então.

O RV Checkpoint+ adiciona:

| Tecla | O que faz |
|---|---|
| **F5** | **Salvamento rápido.** Salva o trailer na hora: danos, reparos, itens em cima, inventário e onde ele está. |
| **F9** | **Carregamento rápido.** Leva você ao último salvamento rápido, não ao checkpoint. |
| **Shift+F9** | **Backups.** O mod guarda as 3 últimas cópias do save do jogo (uma a cada salvamento rápido e checkpoint). Shift+F9 lista (aperte de novo para as mais antigas), F9 restaura a escolhida. Um save quebrado não estraga mais a viagem. |
| **F8** | **Menu de checkpoints.** Volte a qualquer checkpoint anterior, por exemplo para buscar um item esquecido. F8 de novo volta mais, F9 vai, ou espere para cancelar. O trailer mantém os reparos atuais. |
| **F7** | **Recuperar trailer.** Capotou, atolou ou caiu através do mundo? O primeiro aperto o solta. Um segundo em poucos segundos o coloca sobre as rodas no último lugar seguro. |
| **F6** | **Desatolar.** Coloca você ao lado da porta do trailer. **Shift+F6** traz todos os jogadores para o trailer. |
| (auto) | **Os reparos são salvos** alguns segundos depois de consertar o trailer, então recarregar não os desfaz mais. |

Mais detalhes:
- **O fim de jogo mantém seu salvamento rápido.** Quando o trailer é destruído, o jogo reinicia e o mod coloca o trailer
  e os jogadores de volta no salvamento rápido, não no checkpoint.
- **Sair no meio da rota.** Aperte F5, saia e depois use *Carregar jogo*: você continua do salvamento rápido.
- **Salvamentos rápidos antigos expiram.** Um novo checkpoint substitui o anterior. Um jogo novo com um nome antigo ignora o arquivo velho.
- **Sem saves quebrados.** O mod não salva enquanto o trailer está no ar ou de lado.
- **Carregamento seguro.** O trailer é colocado reto sobre as rodas, os jogadores voltam em volta dele (no chão, nunca no ar)
  e ninguém leva dano enquanto um salvamento rápido carrega.

## Instalação
O mod roda com o **UE4SS**. Sem ele nada acontece, e o Vortex não instala o UE4SS para você.

**Mais fácil:** baixe `RVCheckpointPlus-<versão>-with-UE4SS.zip` e extraia na pasta do jogo
(`...\steamapps\common\RV There Yet?`, a que tem `Ride.exe`). Ele já traz o UE4SS e o mod nos lugares certos. Inicie o
jogo; ao apertar F5 aparece uma mensagem.

**Manual / você já tem UE4SS:**
1. Copie `dwmapi.dll` e a pasta `ue4ss` de uma
   [versão experimental recente do RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) para o lado de
   `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe`. Versões antigas do UE4SS podem não iniciar no jogo v1.4.
2. Copie a pasta `RVCheckpointPlus` para `...\Win64\ue4ss\Mods\`. Ela já tem o `enabled.txt`.
3. Inicie o jogo.

As configurações ficam em `RVCheckpointPlus\Scripts\config.lua`: teclas, salvamento automático após reparo, salvamento
automático por tempo e duração das mensagens na tela.

## Multijogador
- Só o **anfitrião** precisa do mod. Neste jogo os saves e checkpoints são do anfitrião. Jogadores sem o mod podem entrar.
- O trailer é movido com o teleporte de rede do próprio jogo, então todas as cópias se movem igual.
- Os jogadores são movidos com o `TeleportPlayerTo` do próprio jogo.
- Testado em cooperativo como anfitrião + um amigo (duas cópias do jogo). O amigo também pode ter o mod: o F6 dele funciona
  e as teclas do anfitrião só avisam.

## Desinstalar
Apague `ue4ss\Mods\RVCheckpointPlus`. Os salvamentos rápidos ficam na pasta `saves` dele. Seus saves normais nunca são
alterados, exceto pela função de salvar do próprio jogo.

## Compatibilidade
- Testado na versão do jogo **v1.4.1.22327** (UE 5.6) com UE4SS v3.0.1-1218, Mabutts Valley.
- Não substitui arquivos do jogo nem usa mods pak. Se parar de funcionar após uma atualização, atualize primeiro o UE4SS.

## Mudanças
Veja a [página em inglês](README.md#changes).

## Créditos
- Mod criado pelo Claude (IA da Anthropic) para [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), que o testou no jogo e o publica.
- UE4SS pela equipe UE4SS-RE.
- RV There Yet? da Nuggets Entertainment.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
