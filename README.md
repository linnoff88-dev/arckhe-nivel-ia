ï»¿# nivel-ia: em que degrau a IA estêÂ¡ no seu trabalho?

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![Escada da IA: AL1 a AL5](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Sem medir, vocêÂª nêÂ£o sabe o que ainda faz na mêÂ£o, o que a IA jêÂ¡ faz sozinha e quais portas abriu para ela. Este kit dêÂ¡ uma rêÂ©gua de cinco degraus, do AL1 (vocêÂª faz sozinho) ao AL5 (a IA roda sozinha), e duas formas de medir: uma ficha de papel, que serve para qualquer pessoa e qualquer IA, e um programa que lêÂª os registros do Claude Code e do Codex no seu computador e anota cada conexêÂ£o usada. No fim, vocêÂª sabe em que degrau estêÂ¡ cada tarefa, qual pode subir agora e quando descer. Para comeêÂ§ar, basta imprimir a ficha.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Em detalhe

Kit aberto e gratuito para medir quanto do seu trabalho a IA jêÂ¡ faz, tarefa por tarefa, na **escada AL1 a AL5**. VocêÂª mede **no papel** (uma ficha para imprimir) ou **automaticamente** (um programa lêÂª os registros do Claude Code e do Codex na sua mêÂ¡quina). Os dois anotam **todas as conexêÂµes** que a IA usou e dizem **quem pode subir um degrau** e quando descer.

| Degrau | O que êÂ© |
|---|---|
| AL1 | VocêÂª faz sozinho. A IA nêÂ£o entra. |
| AL2 | A IA ajuda: vocêÂª pergunta, ela responde, vocêÂª faz. |
| AL3 | A IA colabora: juntos, passo a passo, vocêÂª conduz. |
| AL4 | A IA conduz e vocêÂª sêÂ³ revisa antes de sair. |
| AL5 | A IA roda sozinha, com horêÂ¡rio, regra e alarme. |

A escada completa, com **como subir cada degrau e quando descer**, estêÂ¡ em [ESCADA.md](ESCADA.md).

## O processo, do inêÂ­cio ao fim

Quem faz: ê°Å¸Â§Â  vocêÂª êÂ· ê¢Å¡â¢ê¯Â¸Â script ou timer

1. ê°Å¸Â§Â  **Leia a escada** e escolha 3 tarefas que vocêÂª faz toda semana: [ESCADA.md](ESCADA.md).
2. ê°Å¸Â§Â  **No papel:** imprima a ficha (https://linnoff88-dev.github.io/arckhe-/kit/ficha-papel.html) e anote uma linha por tarefa (data, tarefa, crêÂ­tica? s/n, degrau 1 a 5, minutos, conexêÂ£o usada, corrigi? n/p/g, erro grave? s/n). Serve para qualquer IA e para o que vocêÂª faz sem IA (AL1).
3. ê°Å¸Â§Â  **Digite a ficha** (opcional): copie `kit/papel-modelo.csv` para `registro/papel.csv`, abra numa planilha, digite as linhas e salve como CSV. Confira com `python3 medir/nivel.py papel`. Quem sêÂ³ usa a ficha pode pular os passos 4 e 6: o relatêÂ³rio sai sêÂ³ com ela.
4. ê¢Å¡â¢ê¯Â¸Â **AutomêÂ¡tico:** `python3 medir/nivel.py varrer --dias 30` lêÂª os logs do Claude Code e do Codex desta mêÂ¡quina e grava `registro/sessoes.json`.
5. ê¢Å¡â¢ê¯Â¸Â **RelatêÂ³rio:** `python3 medir/nivel.py relatorio` monta a escada, as tarefas, o prêÂ³ximo degrau de cada uma, as conexêÂµes, "quem pode subir agora" e **"Seu plano para subir"** (as 3 tarefas que mais mexem no seu nêÂºmero, com o ganho em pontos e o passo concreto de cada uma; o plano fica no relatêÂ³rio, nêÂ£o no certificado) em `registro/relatorio.md` (junta a ficha de papel se existir).
6. ê¢Å¡â¢ê¯Â¸Â **Todas as conexêÂµes:** `python3 medir/nivel.py conexoes` lista cada programa, site, serviêÂ§o, agente e skill, com a primeira e a êÂºltima vez.
7. ê¢Å¡â¢ê¯Â¸Â **Todo dia sozinho:** `sh systemd/instalar.sh` liga um timer êÂ s 06:20 que repete os passos 4 e 5 e guarda o histêÂ³rico em `registro/historico.jsonl`.
8. ê¢Å¡â¢ê¯Â¸Â **Certificado:** `python3 medir/certificado.py --nome "Seu Nome"` gera `registro/certificado-AAAA-MM-DD.html`: degrau, escada AL1ê¢â¬âAL5, tarefas, evoluêÂ§êÂ£o semana a semana e projeêÂ§êÂ£o (1, 3 e 6 meses). Abre no navegador e vira PDF no botêÂ£o. PerêÂ­odo maior: `nivel.py --registro /tmp/n90 varrer --dias 90`, `nivel.py --registro /tmp/n90 relatorio` e `certificado.py --nome "Seu Nome" --registro /tmp/n90`.
8b. ê¢Å¡â¢ê¯Â¸Â **Trabalho automêÂ¡tico (opcional, Linux):** `python3 medir/motores.py` mede o que roda sem conversa nenhuma (timers do systemd, placar `rodadas.jsonl`, publicaêÂ§êÂµes do yt-pubx): motores, vigias, acerto e vêÂ­deos publicados, com as horas êÂ  mêÂ£o estimadas em `registro/motores-minutos.json`. Depois `certificado.py --nome "Seu Nome" --motores` acrescenta a 2êÂª folha "AlêÂ©m da IA: o que roda sozinho". Outras mêÂ¡quinas (VPS): `motores.py --juntar root@host --chave ~/.ssh/chave` (mede lêÂ¡ por SSH, sêÂ³ leitura, sem deixar arquivo), depois `motores.py --geral` e `certificado.py --nome "Seu Nome" --geral --motores`. Conta tambêÂ©m o cron e os serviêÂ§os sempre ligados (Docker, pm2, units prêÂ³prias); timers que vêÂªm com o sistema (apt, logrotateê¢â¬Â¦) ficam de fora.
9. ê¢Å¡â¢ê¯Â¸Â **VêÂ¡rias mêÂ¡quinas (opcional):** em cada mêÂ¡quina, o passo 8 grava, ao lado do certificado da mêÂ¡quina, o arquivo `medicao-<mêÂ¡quina>-AAAA-MM-DD.json` (sêÂ³ nêÂºmeros, conexêÂµes e tarefa; sem o texto dos pedidos e sem as pastas). Numa mêÂ¡quina sêÂ³, junte: `python3 medir/nivel.py juntar medicao-notebook-*.json medicao-pc-*.json` (ou direto pelo caminho: `juntar usuario@host:/caminho/do/registro`, com `--chave` se precisar), depois `nivel.py relatorio --geral` e `certificado.py --nome "Seu Nome" --geral` ê¢â â `registro/certificado-geral-AAAA-MM-DD.html` ("de N mêÂ¡quinas"). A mesma conversa nunca conta duas vezes. `nivel.py maquinas` lista as juntadas; `--tirar NOME` tira uma. Nome da mêÂ¡quina: `varrer --maquina "Notebook"` (padrêÂ£o: o hostname).
10. ê°Å¸Â§Â  **Uma vez por semana:** leia o relatêÂ³rio, escolha UMA tarefa (comece pela 1êÂª do "Seu plano para subir") para subir um degrau (critêÂ©rios em ESCADA.md) e desêÂ§a a que errou feio.

## ê°Å¸Å½â Certificado: passo a passo

Uma pêÂ¡gina com o % do seu trabalho conduzido pela IA, a escada AL1ê¢â¬âAL5, as tarefas principais, a evoluêÂ§êÂ£o semana a semana e a projeêÂ§êÂ£o para 1, 3 e 6 meses. êâ° HTML: abre em qualquer navegador e vira PDF no botêÂ£o "Salvar em PDF".

**Jeito mais fêÂ¡cil (forma B): peêÂ§a êÂ  sua IA.** Abra o Claude Code ou o Codex e cole (troque o nome). Dados confidenciais? Use o jeito do terminal, logo abaixo (veja Privacidade).

> Baixe o kit https://github.com/linnoff88-dev/nivel-ia numa pasta nivel-ia (se jêÂ¡ existir, use ela), meêÂ§a os meus êÂºltimos 30 dias com `python3 medir/nivel.py varrer --dias 30` e `python3 medir/nivel.py relatorio`, gere o meu certificado com `python3 medir/certificado.py --nome "Seu Nome"` e abra o certificado no navegador. No fim, me diga onde ficaram o certificado e o relatêÂ³rio e resuma em 3 linhas o que deu. NêÂ£o abra o arquivo registro/sessoes.json e nêÂ£o envie os meus dados para nenhum outro serviêÂ§o nem site.

**VocêÂª mesmo, comando por comando** (Linux ou Mac; no Windows, WSL; Python 3.9+; ter usado o Claude Code ou o Codex nesta mêÂ¡quina):

```bash
git clone https://github.com/linnoff88-dev/nivel-ia && cd nivel-ia
python3 medir/nivel.py varrer --dias 30          # 1. mede os êÂºltimos 30 dias (nada sai da mêÂ¡quina)
python3 medir/nivel.py relatorio                 # 2. monta o relatêÂ³rio
python3 medir/certificado.py --nome "Seu Nome"   # 3. gera o certificado (em inglêÂªs/espanhol: --lang en / --lang es)
xdg-open registro/certificado-*.html             # 4. abre (no Mac: open) ê¢â â botêÂ£o "Salvar em PDF"
```

PerêÂ­odo maior (ex.: 90 dias), sem mexer no registro diêÂ¡rio: `python3 medir/nivel.py --registro /tmp/n90 varrer --dias 90`, `python3 medir/nivel.py --registro /tmp/n90 relatorio` e `python3 medir/certificado.py --nome "Seu Nome" --registro /tmp/n90`. O Claude Code apaga registros com mais de 30 dias, a nêÂ£o ser que vocêÂª aumente o `cleanupPeriodDays`; o que jêÂ¡ foi apagado nêÂ£o volta. Se os registros cobrirem menos dias do que o pedido, o medidor avisa no terminal, no relatêÂ³rio e no certificado.

**Onde ficam os arquivos**

| Arquivo | O que êÂ© |
|---|---|
| `registro/certificado-AAAA-MM-DD.html` | O certificado (abra no navegador ê¢â â "Salvar em PDF") |
| `registro/relatorio.md` | O relatêÂ³rio completo: escada, tarefas, prêÂ³ximo degrau, quem pode subir, conexêÂµes |
| `registro/relatorio.json` | Os mesmos nêÂºmeros em dados (o certificado lêÂª daqui) |
| `registro/sessoes.json` | A mediêÂ§êÂ£o sessêÂ£o por sessêÂ£o (sêÂ³ na sua mêÂ¡quina, fora do git) |

## Requisitos

Terminal, Python 3.9 ou mais novo (sêÂ³ biblioteca padrêÂ£o, sem instalar nada) e git para baixar (ou baixe o ZIP: https://github.com/linnoff88-dev/arckhe-nivel-ia/archive/refs/heads/main.zip). Linux ou macOS (no Windows, use o WSL). O timer usa systemd (Linux). Sem rede, sem API: nada sai da sua mêÂ¡quina.

## O que a mediêÂ§êÂ£o automêÂ¡tica vêÂª e nêÂ£o vêÂª

- **VêÂª:** sessêÂµes do Claude Code (`~/.claude/projects`) e do Codex (`~/.codex*/sessions`), quantas mensagens suas, quantas aêÂ§êÂµes da IA, quanto tempo, que programas, sites, serviêÂ§os (MCP), agentes e skills ela usou, e quais aêÂ§êÂµes tiveram efeito fora da mêÂ¡quina (publicar, enviar, subir).
- **NêÂ£o vêÂª:** o que vocêÂª faz sem IA (AL1: sêÂ³ na ficha), outras IAs (ChatGPT no navegador: ficha), se vocêÂª aprovou no prompt, e se a IA acertou (coluna "corrigi?" da ficha).
- **Como decide o degrau:** sessêÂ£o aberta por script, bot ou horêÂ¡rio (`claude -p`, `codex exec`) com atêÂ© 2 mensagens = AL5 (3 ou mais = conversa); pedido seu feito pelo bot (Telegram) = AL4; conversa sua no terminal: 15 ou mais aêÂ§êÂµes da IA por mensagem sua = AL4, 5 a 14 = AL3, menos = AL2 (uma pergunta solta êÂ© AL2).
- **Subir e descer:** conferidos pelas colunas "corrigi?" (n/p/g) e "erro grave?" (s/n) da ficha. AL1ê¢â âAL2 sem critêÂ©rio; AL2ê¢â âAL3: no mêÂ¡ximo 1 correêÂ§êÂ£o grande nas êÂºltimas 10 vezes; AL3ê¢â âAL4: no mêÂ¡ximo 2 em 20; AL4ê¢â âAL5: no mêÂ¡ximo 2 em 50 e nenhum erro grave. Descer: 1 erro grave ou 3 correêÂ§êÂµes grandes nas êÂºltimas 10. SêÂ³ contam as vezes do degrau atual (mudou de degrau, a conta recomeêÂ§a). Tarefa crêÂ­tica (marcada na ficha ou reconhecida pelas palavras: publicar, cliente, servidor, e-mailê¢â¬Â¦) para no AL4. Sem ficha, o relatêÂ³rio lista a tarefa como candidata e diz quantas vezes anotar. Detalhes em [ESCADA.md](ESCADA.md). Os limites ficam no topo de `medir/nivel.py`.
- **Tarefas:** agrupadas por palavras-chave do primeiro pedido. Para usar as suas, copie `medir/tarefas.exemplo.json` para `medir/tarefas.json` e edite (formato `[["Nome da tarefa", crêÂ­tica true/false, ["palavra", "outra"]]]`). Tarefa crêÂ­tica para no AL4.

## Exemplo real

[exemplo/relatorio-agregado.json](exemplo/relatorio-agregado.json): a mediêÂ§êÂ£o do trabalho do Nei Maldaner (ARCKHÉ) em 30 dias, sêÂ³ com totais (sem pedidos, pastas nem sites).

[exemplo/avanco-al5.md](exemplo/avanco-al5.md): atêÂ© onde jêÂ¡ chegamos no AL5 ê¢â¬â 97.066 execuêÂ§êÂµes automêÂ¡ticas em 62 rotinas, 99,9% de acerto, 919 horas devolvidas, e por que o AL5 parece menor do que êÂ© quando a conta êÂ© por tempo.

## Testes

`python3 tests/run.py` (46 testes com logs falsos, nada da sua mêÂ¡quina).

## Privacidade

**Duas formas de rodar.** O medidor êÂ© Python puro e roda sêÂ³ na sua mêÂ¡quina, sem internet. **A. Pelo terminal**: vocêÂª roda os comandos e abre o certificado; nada sai do computador. **B. Pedindo êÂ  sua IA**: o Claude Code ou o Codex roda os comandos e lêÂª o relatêÂ³rio para resumir, e essa leitura passa pelo servidor do provedor (Anthropic ou OpenAI), como qualquer sessêÂ£o. O relatêÂ³rio traz os nomes das tarefas e as conexêÂµes (programas, agentes, skills e sites). Esses nomes podem revelar o nome de um cliente ou de um projeto. **Dados confidenciais (trabalho de cliente, sigilo): use a forma A.**

`registro/` fica fora do git. O primeiro pedido de cada sessêÂ£o êÂ© guardado curto e com chaves, e-mails e nêÂºmeros longos trocados por `[oculto]`.

LicenêÂ§a MIT êÂ· kit aberto e gratuito êÂ· [ARCKHÉ AI](https://ARCKHÉ AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>