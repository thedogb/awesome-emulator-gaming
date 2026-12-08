#  Jogos Pokémon no seu telefone: Uma comparação de cada abordagem

**Idiomas**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Português** | [More languages](../README.md#languages)

Uma coleção e comparação das opções atuais para executar jogos Pokémon (Geraçãos 1–5) em um telefone. Organizado como: background → emulator lists → quatro maneiras de jogar → Pokémon-específicos questões → guia de decisão.

*Línguas**: [中文](phone-pokemon-emulation.md) **English** .

## Índice

- [1. Escopo: quais jogos rodam em um telefone](#1-escopo-quais-jogos-rodam-em-um-telefone)
- [2. Contexto](#2-contexto)
- [3. Emuladores Android](#3-emuladores-android)
- [4. Emuladores iOS](#4-emuladores-ios)
- [5. Jogo baseado em navegador](#5-jogo-baseado-em-navegador)
- [6. Streaming de um PC](#6-streaming-de-um-pc)
- [7. Controladores e acessórios](#7-controladores-e-acessórios)
- [8. Questões específicas de Pokémon](#8-questões-específicas-de-pokémon)
- [9. Comparação e recomendações](#9-comparação-e-recomendações)
- [10. Perguntas frequentes](#10-perguntas-frequentes)
- [11. Notas jurídicas](#11-notas-jurídicas)

## 1. Escopo: quais jogos rodam em um telefone

| Geração | Série principal | Plataforma original | - É possível num telefone? |
|---|---|---|---|
| 1 | Vermelho/Verde/Azul/Amarela | Game Boy | Sim, trivialmente. |
| 2 | Ouro / Prata / Cristal | Cor do Menino do Jogo | Sim, trivialmente. |
| 3 | Ruby / Safira / Esmeralda / Vermelho de Fogo / Verde de Folha | Avanço do Menino do Jogo | Sim, trivialmente. |
| 4 | Diamante / Pérola / Platina / Ouro do Coração / Prata da Alma | Nintendo DS | Sim, precisa de um dispositivo decente. |
| 5 | Preto / Branco / Preto 2 / Branco 2 | Nintendo DS | Sim, precisa de um dispositivo decente. |
| 6 em frente | X/Y, ORAS, Sol/Lua, Espada/Escada, BDSP, Escarlate/Violeto | 3DS / Comutador | Nenhuma opção viável |

Na prática, o jogo de telefone cobre Gerações de 1 a 5, que convenientemente inclui as entradas mais carinhosamente lembradas. Geração 6 e mais tarde não tem nenhum caminho prático de emulação em telefones: o projeto original Citra fechou por razões legais, e suas garfos são de pouca utilização em hardware móvel. Compre hardware real ou use canais oficiais para esses.

## 2. Contexto

### 2.1 Emuladores autônomos vs. núcleos

- * Emuladores de estandarte** cobrem um sistema cada (por exemplo, My Boy! só faz GBA).
- **Frontende + arquitetura núcleo**, pioneira pela RetroArch, divide a shell do aplicativo do código de emulação. Núcleos (padrão libretro) plug-in por sistema: mGBA para GBA, MelonDS para NDS, e assim por diante.

### 2.2 ROMs, salvas e BIOS

- **ROMs**: imagens de jogos por plataforma - `.gb` / `.gbc` para GB/GBC, `.gba` para GBA, `.nds` para NDS (muitos emuladores lêem arquivos diretamente).
- **No jogo salva**: escrito pelo próprio jogo, arquivos binários simples. GB usa 8KB / 32KB (Gold/Silver com RTC usar a variante 32KB), GBA comumente 64KB / 128KB (Emerald usa 128KB flash), NDS varia por jogo. Emuladores autônomos armazenam-nos como `.sav`; RetroArch usa `.srm` . Os dois intercâmbios na maioria dos casos (um renome é suficiente); tamanho desmatches precisam de ferramentas de conversão.
- **Salvar estados**: instantâneos de máquina completa (SRAM + CPU + VRAM) tomadas a qualquer momento. Eles pertencem a um núcleo emulador e não são portáteis através de núcleos.
- ** BIOS**: Emulação GB/GBC/GBA geralmente envia uma substituição de código aberto ou funciona sem uma. Alguns núcleos NDS requerem uma BIOS oficial (dump-lo de seu próprio console).

### 2.3 Características comuns

- ** Velocidade de 2×–16× para pular diálogo, ovos eclodindo, e moendo.
- ** Códigos de Cheat**: GameShark, Action Replay, e formatos CodeBreaker, todos amplamente suportados. Os códigos são ligados à revisão exata do jogo — japonês, EUA, e remendadas/traduzidas liberam cada um precisa de seus próprios códigos.
- **Shaders / filtros**: escala inteira para pixels nítidos; grade LCD e sombreadores CRT recriar aparências de tela de período.
- **Mapeamento de entrada**: layout de botão virtual, tamanho e opacidade são personalizáveis; controladores físicos mapeiam para qualquer botão.

## 3. Emuladores Android

Android tem o ecossistema emulador mais profundo. Escolhas comuns por plataforma:

### 3.1 GB / GBC

| Emulador | Tipo | Notas |
|---|---|---|
| Pizza Boy GBC | Autonomidade | Melhores opções de compatibilidade e filtro; versão gratuita está completa, paga adiciona filtros de alta precisão |
| Lemuroide | Frontend | Libretro-baseado, cobre GB/GBC/GBA/NDS, livre e sem anúncios com configuração zero |
| RetroArch | Frontend | Gambatte e SameBoy núcleos são os mais precisos; muitas configurações, naipes tinkerers |
| GBC.emu / Meu velho! | Autonomidade | Opções pagas de longa data, sem anúncios |

### 3,2 GBA

| Emulador | Tipo | Notas |
|---|---|---|
| Meu rapaz! | Autonomidade | O emulador GBA mais amplamente utilizado; gratuito com anúncios, paga remove anúncios e desbloqueia tudo |
| Pizza Boy GBA | Autonomidade | Irmã app para o menino de pizza GBC, opções de vídeo ricos |
| GBA.emu | Autonomidade | Opção paga confiável antiga |
| Lemuroide | Frontend | Igual a 3.1 |
| RetroArch | Frontend | Cores: mGBA (precisão), gpSP (velocidade), VBA- M |

### 3.3 NDS

| Emulador | Tipo | Notas |
|---|---|---|
| DraStic | Autonomidade | O padrão de fato para NDS em telefones; aplicativo pago barato, anos de atualizações constantes, otimização forte de taxa de quadros |
| Lemuroide | Frontend | Pacotes DeSmuME / MelonDS cores; a escolha livre-rota, mas exigindo no SoC |
| RetroArch | Frontend | O núcleo do MelonDS suporta emulação Wi-Fi, embora a configuração em telefones esteja envolvida |

O NDS tem duas telas; segurando um telefone em mapas retrato naturalmente para "tela superior + tela de fundo toque", que se encaixa no menu de Pokémon de tela inferior. Modos de paisagem mapeiam a tela de toque para botões ou uma área de toque flutuante.

### 3.4 Frontends e gestão de bibliotecas

Para coleções maiores, frontends organizar bibliotecas ROM com arte de capa:

- **Daijishō**: interface polida, raspagem automática de metadados.
- **Pegasus**: código aberto, temáticos flexíveis.
- **DIG**: frontend veterano com auto-scan de diretório.
- **Lemuroid**: ships com sua própria vista de biblioteca; o padrão de baixo esforço.

### 3.5 Pontos fortes e fracos

Pontos fortes: totalmente offline; melhor compatibilidade e conjunto de recursos; salva são arquivos simples que viajam em qualquer lugar; bom suporte ao controlador.

Fraquezas: você fornece seus próprios ROMs; várias gerações significam um ou dois aplicativos; versões gratuitas carregam anúncios ou compras no aplicativo.

## 4. Emuladores iOS

A emulação iOS passou por três fases: a era do certificado empresarial (apps revogados aleatoriamente), o relaxamento da política pós-2024 que trouxe emuladores para a App Store e o sideloading da UE. Hoje, a versão da loja é primária e o carregamento lateral do backback; a disponibilidade varia por região, então verifique sua loja local.

### 4.1 Opções de armazenamento

| Emulador | Notas |
|---|---|
| Delta | O padrão iOS, descendente do GBA4iOS. Um aplicativo cobre GB / GBC / GBA / NDS, com suporte ao controlador, estados de salvamento multi-slot, skins e fast-forward |
| RetroArch | O cliente oficial libretro; o mesmo lineup do núcleo do ecrã |
| Outros aplicativos autônomos | Aparecendo em frentes regionais de lojas; cheque classificações |

### 4.2 Carregamento lateral (para regiões sem acesso à loja)

O carregamento lateral instala aplicativos fora da App Store. Três rotas comuns:

- **AltStore / SideStore**: baseado em desenvolvedor-assinatura; certificados últimos 7 dias, com re-assinalização automatizada (SideStore re-assina no dispositivo).
- ** Assinatura do Xcode**: assine com o seu próprio ID Apple através de um Mac; o método mais by-the-book.
- **As assinaturas permanentes estilo TrollStore**: dependem de exploits em versões específicas do sistema operacional, aplicam-se por estreitas restrições, e estão fora de alcance aqui.

A configuração da primeira vez leva um computador e aproximadamente meia hora; o uso do dia-a-dia não é afetado.

### 4.3 Pontos fortes e fracos

Pontos fortes: O Delta cobre cada sistema alvo; os controladores emparelham instantaneamente; as construções da loja não precisam de manutenção de assinatura.

Fraquezas: disponibilidade storefront oscila com a política; dispositivos pré-A13 executam NDS mal; importação ROM passa pela folha de compartilhamento do aplicativo Files e é mais desordenada do que Android; certificados sideloaded precisam de manutenção.

## 5. Jogo baseado em navegador

Nada para instalar: abra uma página e jogue. Tecnicamente, os núcleos emuladores compilados com WebAssembly (principalmente EmulatorJS, que envolve núcleos libretro) são executados localmente no navegador enquanto os arquivos do jogo são transmitidos; salva-se ficar local ou na nuvem.

Entre os sites deste tipo, a biblioteca e experiência mais completa é [PlayRetroHub](https://playretrohub.com) :

- Dezenas de milhares de jogos embutidos; Gerações de Pokémon 1-5 são essencialmente completas, em várias línguas, com ROMs chinesas prontas para ir
- Sem download ou instalação; funciona em iOS, Android, PC e tablets em navegadores principais
- Web save states plus in-game saves, cloud sync under account, and save export
- Controlos de toque, controladores Bluetooth, teclados, mais modos de dois jogadores com o mesmo ecrã e com o mesmo assento quente
- Páginas de jogos carregam descrições, informações de lançamento e arte de capa para navegação

### Pontos fortes e fracos

Pontos fortes: instalação zero e configuração zero; uso mínimo de armazenamento; continuação de dispositivos cruzados sem costura; um link é tudo o que é preciso para compartilhar com um amigo.

Fraquezas: requer uma conexão de rede persistente; depende da operação contínua do site, então a exportação salva regularmente; personalização superficial (trapas personalizadas e patches especiais) em comparação com emulação local; latência de áudio ligeiramente maior do que os emuladores nativos (imperceptível em RPGs baseados em turnos).

## 6. Streaming de um PC

O telefone atua como exibição e entrada enquanto um PC faz o trabalho. Adequa usuários que já têm uma configuração de emulação PC.

- **Transmissão LAN**: Sunshine (servidor de código aberto, lado PC) + Moonlight (cliente de código aberto, lado telefone). Em uma rede local, a latência permanece em torno de 10 ms com 1080p 60 fps a um custo de rede modesto.
- ** Transmissão remota**: redes de sobreposição (ZeroTier, Tailscale e similar) colocam ambos os dispositivos em uma LAN virtual, então Moonlight se conecta sobre ela. A qualidade depende de ambos os links; reduzir taxa de bits e resolução conforme necessário.

O Streaming também cobre toda a biblioteca de jogos para PC, Pokémon à parte. A emulação NDS do lado do PC é a mais capaz (reprodução de alta resolução, shaders, emulação Wi-Fi MelonDS), e o streaming traz tudo para o telefone.

Fraquezas: o PC deve permanecer on-line; a qualidade remota depende da rede; a maior configuração das quatro rotas.

## 7. Controladores e acessórios

- ** Controladores telescópicos**: os grampos de telefone no meio, aproximando-se de um fator de forma portátil. A melhor sensação para RPGs; opções capazes começam em torno dos preços de entrada.
- ** Controladores Bluetooth**: Xbox / PlayStation / Switch Pro pares com Android e iOS, reconhecidos automaticamente por emuladores.
- **Otimização de toque**: cada emulador mainstream suporta layout personalizado, tamanho e opacidade para botões virtuais. Retrato de um só jogo de ternos baseados em Pokémon naturalmente.

## 8. Questões específicas de Pokémon

### 8.1 Salvar migração e backup

- Os salvamentos no jogo ( `.sav` / `.srm` ) são arquivos padrão: copie-os entre emuladores, exporte-os de sites baseados em navegador e faça backup regularmente para armazenamento em nuvem.
- `.sav` ↔ `.srm` : geralmente o mesmo arquivo com uma extensão diferente; descompassos de tamanho (por exemplo GBA 64KB vs 128KB) chamam para ferramentas de conversão.
- Avançado: o hardware existe para gravar `.sav` de volta em cartuchos genuínos (necessita de um dispositivo de flash e um carrinho compatível), permitindo salvar a troca entre emulação e hardware real.
- Transferência de geração cruzada: Gen 3 → Gen 4 ligando (Parque de Pal) funciona em configurações de dupla emulação usando o recurso de slot GBA do NDS (MelonDS suporta isso).

### 8.2 Relógio em tempo real

Ouro / Prata / Cristal e Esmeralda têm eventos de relógio (crescimento de bagas, marés, dia- da- semana irmãos). Emuladores precisam RTC (Real- Time Relógio) habilitado com dados de relógio na salvar. Emuladores principais suportam isso; ROMs remendadas (por exemplo, antigos hacks ROM com remendos de relógio removidos) podem se comportar de forma diferente.

### 8.3 Negociação e luta

O elo mais fraco da emulação, por plataforma:

- **GB / GBC**: pouca necessidade (apenas um punhado de evoluções comerciais Gen 1); nenhuma solução de telefone prático, embora o emulador BGB se ligue sobre a LAN no PC.
- **GBA**: My Boy! suporta Bluetooth / Wi-Fi jogo de ligação e pode terminar evoluções comerciais; o aplicativo mGBA desktop também links. Estabilidade varia com as redes de ambos os lados.
- **NDS**: MelonDS oferece emulação Wi-Fi no desktop, com configuração de telefone envolvida. Gen 4/5 negociação apoiada nos serviços online agora fechados da Nintendo; emulação sem fio local permanece difícil.
- ** Sites baseados em navegador**: alguns fornecem salas multiplayer com servidor, mais simples do que a emulação local e dependente da implementação do site.
- **Conselho prático**: se negociar e lutar são o ponto, um console usado mais um carrinho de flash é a resposta mais completa. Um jogador executa pode ignorar esta seção inteiramente.

### 8.4 Evento Pokémon e distribuições

O antigo Pokémon mítico (Mew, o evento de cristal Lugia, Jirachi e similar) dependia de distribuições físicas ou periféricos especiais (o e-Reader e amigos). A emulação pode recriá- los através de patches de distribuição ROM e salvar a injeção. O suporte varia de acordo com o emulador; a ferramenta de desktop é a mais madura, com o telefone tocando o que quer que seja salvo sai.

### 8.5 Traduções e hacks ROM

- ** Chinês oficial**: Pokémon tem chinês oficial apenas da Geração 7 (Sol/Lua). Gerações 1-5 existem como traduções de fãs. ROMs chineses são pré-carregados no site do navegador mencionado acima; uso local requer serced-los você mesmo.
- ** Hacks notáveis**: Os destaques da comunidade chinesa incluem . . . ( Ultimate Esmeralda) e . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
- **Patching**: hacks navio como IPS / UPS patches aplicados a uma ROM limpa com uma ferramenta como Flips. Hack saves são independentes dos jogos base salva, e códigos de fraude deve vir da própria lista de código do hack.

### 8.6 Formatos e versões de fraude

- Formatos: GameShark (GS), Action Replay (AR), CodeBreaker (CB); emuladores tradicionais aceitam todos os três.
- Encadernação de versões: os códigos correspondem à revisão da região do jogo. Use os códigos correspondentes à versão em que a sua tradução se basear; os códigos errados não fazem nada ou são salvos corrompidos.
- Hábito: faça backup do salvo antes de ativar códigos; códigos de espécies seguem a ordem interna de cada jogo.

## 9. Comparação e recomendações

| Dimensão | Android local | Local do iOS | Navegador | Transmissão de PC |
|---|---|---|---|---|
| Esforço de configuração | Instalar aplicativos 1–2 | Instalar 1 aplicativo (ou carga lateral) | Nenhum | Configuração mais elevada; PC- side |
| Rede necessária | Não | Não | Contínuo | Rede LAN ou sobreposição |
| Utilização offline | Sim. | Sim. | Não | Sim na LAN |
| Gravar portabilidade | Completo | Completo | Exportado, dependente do local | Segue o emulador de PC |
| Limite máximo da funcionalidade | Alto (baratos, shaders, ligação) | Alto (Delta faz tudo) | Média (bases cobertas) | Maior (potência total do PC) |
| Exigências de desempenho | Médio | Médio (NDS favorece fichas mais novas) | Baixo | Baixo (PC faz o trabalho) |
| Melhor para | Android jogadores para o longo prazo | Usuários de iPhone | Repetição casual, dispositivos emprestados, comutação multidispositivos | Configurações existentes para PC |

## 10. Perguntas frequentes

** A emulação é legal?**
Os emuladores são legais. ROMs e arquivos BIOS têm direitos autorais; use apenas arquivos despejados de cópias que você possui.

** Como está o NDS Pokémon num telefone?**
A orientação do retrato recria o layout da tela dupla e o ecrã inferior orientado pelo toque parece nativo; HeartGold/SoulPrata são as entradas de destaque Gen 4 no celular. Gen 5 inclina-se menos no ecrã táctil e também funciona bem. Chips de bandeira manter taxas de quadros completas em todo o; chips de médio alcance favorecem configurações DraStic ou mais baixas.

**Pode salvar a sincronização entre Android, iPhone e PC?**
Sim. As poupanças no jogo são arquivos padrão legíveis por qualquer emulador. Aponte o diretório de gravação de cada dispositivo em uma pasta sincronizada com a nuvem e evite executar dois dispositivos ao mesmo tempo.

** Jogador versus emulação local: o que parece melhor? **
A emulação local leva ligeiramente, principalmente em latência de áudio e liberdade shader. Os núcleos WebAssembly são precisos de pixels; RPGs baseados em turnos não mostram diferença perceptível na imagem.

* Controles de toque se sentem mal — e agora?
RPGs baseados em turnos exigem quase nada de controles, e botões virtuais custam pouco para aprender. Se ainda incomoda você, um controlador telescópico de nível de entrada remove o problema completamente.

## 11. Notas jurídicas

- O software emulador é legal; este artigo aponta para nenhuma fonte de ROM.
- Jogue seus jogos de cópias que você possui legalmente.
- Os patches de corte são geralmente distribuíveis (apenas ativos originais) e contêm apenas os dados de modificação — aplique-os à sua própria ROM limpa.
- Compre versões pagas emulador através de canais oficiais para apoiar o desenvolvimento.

---

Este artigo é mantido ao longo do tempo. Questões e RPs com novas opções, desenvolvimentos emuladores ou correções são bem-vindos.
