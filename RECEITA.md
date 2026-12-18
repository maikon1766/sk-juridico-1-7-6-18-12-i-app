# 🧬 Receita para recriar: SK Jurídico — Assistente IA

_Gerada sem IA, lendo 736 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** SK Jurídico — Assistente IA
- **Partes de código:** 588 (133 tela, 413 logica, 32 servidor, 2 dados, 8 estilo)
- **Tem servidor (rotas /api):** sim — veja o passo do servidor
- **Peças de fora (bibliotecas):** @capacitor/cli, @google/genai, @neondatabase/serverless, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-aspect-ratio, @radix-ui/react-avatar, @radix-ui/react-checkbox, @radix-ui/react-collapsible, @radix-ui/react-context-menu, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-hover-card, @radix-ui/react-label, @radix-ui/react-menubar, @radix-ui/react-navigation-menu, @radix-ui/react-popover, @radix-ui/react-progress, @radix-ui/react-radio-group, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-slider, @radix-ui/react-slot, @radix-ui/react-switch, @radix-ui/react-tabs, @radix-ui/react-toast, @radix-ui/react-toggle, @radix-ui/react-toggle-group, @radix-ui/react-tooltip…

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-schema.js       ← dados (era shared/schema.ts)
js/15-db.js           ← dados (era shared/db.ts)
js/20-build-server.js ← logica (era build-server.mjs)
js/25-capacitor-config.js← logica (era capacitor.config.ts)
js/30-cacador-erros.js← 🐞 CAÇADOR DE ERROS — só observa, não muda nada no Jurídico. Anota soz (era client/public/cacador-erros.js)
js/35-base.js         ← Meu Chat — 00-base.js: peças comuns (MC) (era client/public/ferramentas/meu-chat/js/00-base.js)
js/40-banco.js        ← Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho (era client/public/ferramentas/meu-chat/js/10-banco.js)
js/45-online.js       ← Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Ante (era client/public/ferramentas/meu-chat/js/11-online.js)
js/50-nuvem.js        ← Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua (era client/public/ferramentas/meu-chat/js/12-nuvem.js)
js/55-aovivo.js       ← Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num apa (era client/public/ferramentas/meu-chat/js/13-aovivo.js)
js/60-entrada.js      ← Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à (era client/public/ferramentas/meu-chat/js/14-entrada.js)
js/65-ver-nuvem.js    ← Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CO (era client/public/ferramentas/meu-chat/js/16-ver-nuvem.js)
js/70-provedores.js   ← Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenR (era client/public/ferramentas/meu-chat/js/20-provedores.js)
js/75-memoria.js      ← Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. (era client/public/ferramentas/meu-chat/js/30-memoria.js)
js/80-contextos.js    ← Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que vo (era client/public/ferramentas/meu-chat/js/33-contextos.js)
js/85-guia.js         ← 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual  (era client/public/ferramentas/meu-chat/js/34-guia.js)
js/90-jeito.js        ← Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança d (era client/public/ferramentas/meu-chat/js/35-jeito.js)
js/91-gasto.js        ← Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica:  (era client/public/ferramentas/meu-chat/js/36-gasto.js)
js/92-arquivos.js     ← Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - (era client/public/ferramentas/meu-chat/js/37-arquivos.js)
js/93-limpo.js        ← Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque deslig (era client/public/ferramentas/meu-chat/js/37-limpo.js)
js/94-codigos.js      ← Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground (era client/public/ferramentas/meu-chat/js/38-codigos.js)
js/95-voz-conversa.js ← Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK (era client/public/ferramentas/meu-chat/js/38-voz-conversa.js)
js/96-qr.js           ← Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escol (era client/public/ferramentas/meu-chat/js/39-qr.js)
js/97-voz.js          ← Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS (era client/public/ferramentas/meu-chat/js/40-voz.js)
js/98-pronto.js       ← Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o (era client/public/ferramentas/meu-chat/js/41-pronto.js)
js/98-testar.js       ← Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (era client/public/ferramentas/meu-chat/js/42-testar.js)
js/98-links.js        ← Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "cola (era client/public/ferramentas/meu-chat/js/43-links.js)
js/98-docs.js         ← Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada proj (era client/public/ferramentas/meu-chat/js/44-docs.js)
js/98-mesa.js         ← Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (co (era client/public/ferramentas/meu-chat/js/45-mesa.js)
js/98-internet.js     ← Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Cla (era client/public/ferramentas/meu-chat/js/50-internet.js)
js/98-previa.js       ← Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: (era client/public/ferramentas/meu-chat/js/60-previa.js)
js/98-texto.js        ← Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, li (era client/public/ferramentas/meu-chat/js/70-texto.js)
js/98-chat.js         ← Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, li (era client/public/ferramentas/meu-chat/js/80-chat.js)
js/98-config.js       ← Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instru (era client/public/ferramentas/meu-chat/js/85-config.js)
js/98-cofre.js        ← Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (era client/public/ferramentas/meu-chat/js/87-cofre.js)
js/98-repo-terminal.js← logica (era client/public/ferramentas/meu-chat/js/88-repo-terminal.js)
js/98-kits.js         ← Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / ? (era client/public/ferramentas/meu-chat/js/89-kits.js)
js/98-backup.js       ← Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajus (era client/public/ferramentas/meu-chat/js/90-backup.js)
js/98-restaurar.js    ← Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒  (era client/public/ferramentas/meu-chat/js/91-restaurar.js)
js/98-ponte-lab.js    ← 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratór (era client/public/ferramentas/meu-chat/js/95-ponte-lab.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era client/public/ferramentas/meu-chat/js/janela-pc.js)
js/98-cofre-arquivo.js← 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Ch (era client/public/ferramentas/meu-chat/js/lib/cofre-arquivo.js)
js/98-ferramentas-lista.js← lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa (era client/public/ferramentas/meu-chat/js/lib/ferramentas-lista.js)
js/98-ferramentas-montadas.js← Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferra (era client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js)
js/98-guia-maikon.js  ← 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mi (era client/public/ferramentas/meu-chat/js/lib/guia-maikon.js)
js/98-guia-versoes.js ← 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, (era client/public/ferramentas/meu-chat/js/lib/guia-versoes.js)
js/98-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era client/public/ferramentas/meu-chat/js/lib/kits-terminal.js)
js/98-nuvem-neon.js   ← 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HT (era client/public/ferramentas/meu-chat/js/lib/nuvem-neon.js)
js/98-playground-replit.js← logica (era client/public/ferramentas/meu-chat/js/lib/playground-replit.js)
js/98-reconhecer.js   ← ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML  (era client/public/ferramentas/meu-chat/js/lib/reconhecer.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/meu-chat/js/lib/saldo-comum.js)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/meu-chat/js/lib/segredos.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era client/public/ferramentas/meu-chat/js/lib/voz-conversa.js)
js/98-nuvem-embutida.js← ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg (era client/public/ferramentas/meu-chat/js/nuvem-embutida.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/meu-chat/voz-francisco.py)
js/98-ais-tudo.js     ← AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os  (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ais-tudo.js)
js/98-baixar-seguro.js← AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/baixar-seguro.js)
js/98-celular-firme.js← AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/celular-firme.js)
js/98-conversa-celular.js← AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (0 (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/conversa-celular.js)
js/98-economico.js    ← 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mand (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/economico.js)
js/98-editor-projeto.js← 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora t (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/editor-projeto.js)
js/98-ferramentas-extras.js← AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas ago (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ferramentas-extras.js)
js/98-github-projeto.js← AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao  (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/github-projeto.js)
js/98-juridico-motor.js← AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex):  (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/juridico-motor.js)
js/98-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/kits-terminal.js)
js/98-md-vivo.js      ← 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini S (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/md-vivo.js)
js/98-modo-juridico.js← AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeit (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/modo-juridico.js)
js/98-pacotes.js      ← AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA q (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pacotes.js)
js/98-partes-juntar.js← AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat  (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/partes-juntar.js)
js/98-pc-acoes.js     ← AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "te (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-acoes.js)
js/98-pc-extras.js    ← logica (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-extras.js)
js/98-ponte-pai.js    ← 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ponte-pai.js)
js/98-previa-viva.js  ← AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODU (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/previa-viva.js)
js/98-receitas-guardar.js← 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no M (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-guardar.js)
js/98-receitas-leitor.js← receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a I (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-leitor.js)
js/98-receitas-prontas.js← AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-prontas.js)
js/98-receitas.js     ← logica (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas.js)
js/98-repo-ais.js     ← AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/repo-ais.js)
js/98-rodar-projeto.js← ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar  (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/rodar-projeto.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/saldo-comum.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/sk-repo.js)
js/98-tela-compacta.js← AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/tela-compacta.js)
js/98-terminal-chat.js← AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e d (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-chat.js)
js/98-terminal-claro.js← AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fi (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-claro.js)
js/98-voz-ais.js      ← AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) n (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-ais.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-conversa.js)
js/98-zip-indice.js   ← 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip p (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/zip-indice.js)
js/98-juntar.js       ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/juntar.py)
js/98-organizar.js    ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/organizar.py)
js/98-servir.js       ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/servir.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/voz-francisco.py)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/lib/segredos.js)
js/98-ais-tudo.js     ← AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js)
js/98-baixar-seguro.js← AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/baixar-seguro.js)
js/98-celular-firme.js← AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/celular-firme.js)
js/98-conversa-celular.js← AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (0 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/conversa-celular.js)
js/98-economico.js    ← 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mand (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/economico.js)
js/98-editor-projeto.js← 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora t (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/editor-projeto.js)
js/98-ferramentas-extras.js← AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas ago (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js)
js/98-github-projeto.js← AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js)
js/98-juridico-motor.js← AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex):  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js)
js/98-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js)
js/98-md-vivo.js      ← 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini S (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/md-vivo.js)
js/98-modo-juridico.js← AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeit (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js)
js/98-pacotes.js      ← AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA q (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pacotes.js)
js/98-partes-juntar.js← AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/partes-juntar.js)
js/98-pc-acoes.js     ← AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "te (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js)
js/98-pc-extras.js    ← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js)
js/98-ponte-pai.js    ← 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ponte-pai.js)
js/98-previa-viva.js  ← AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODU (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/previa-viva.js)
js/98-receitas-guardar.js← 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no M (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js)
js/98-receitas-leitor.js← receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a I (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-leitor.js)
js/98-receitas-prontas.js← AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js)
js/98-receitas.js     ← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js)
js/98-repo-ais.js     ← AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/repo-ais.js)
js/98-rodar-projeto.js← ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js)
js/98-tela-compacta.js← AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/tela-compacta.js)
js/98-terminal-chat.js← AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e d (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-chat.js)
js/98-terminal-claro.js← AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fi (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-claro.js)
js/98-voz-ais.js      ← AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) n (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-ais.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js)
js/98-zip-indice.js   ← 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip p (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/zip-indice.js)
js/98-juntar.js       ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/juntar.py)
js/98-organizar.js    ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/organizar.py)
js/98-servir.js       ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/servir.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/voz-francisco.py)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/lib/segredos.js)
js/98-analisador-corretor.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-corretor.js)
js/98-analisador-projeto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-projeto.js)
js/98-analisador-universal.js← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-universal.js)
js/98-banco-neon.js   ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/banco-neon.js)
js/98-caca-sql.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/caca-sql.js)
js/98-catalogador.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/catalogador.js)
js/98-chaves.js       ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/chaves.js)
js/98-cirurgiao-juridico.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js)
js/98-cirurgiao.js    ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao.js)
js/98-colecionador-receitas.js← Ferramenta do Caça-Bug 2.22 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/colecionador-receitas.js)
js/98-comparador-versoes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/comparador-versoes.js)
js/98-corretor-auto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/corretor-auto.js)
js/98-dependencias.js ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dependencias.js)
js/98-desembrulhar.js ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/desembrulhar.js)
js/98-destravar-html.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/destravar-html.js)
js/98-dissecador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dissecador.js)
js/98-dividir-juntar.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dividir-juntar.js)
js/98-gerador-eas.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/gerador-eas.js)
js/98-imagem.js       ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/imagem.js)
js/98-juntador-plus.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/juntador-plus.js)
js/98-leitor-backup.js← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-backup.js)
js/98-leitor-md.js    ← Ferramenta do Caça-Bug 2.31 (17/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-md.js)
js/98-leitor.js       ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor.js)
js/98-limpa-projeto.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/limpa-projeto.js)
js/98-mapeador.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapeador.js)
js/98-markdown.js     ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/markdown.js)
js/98-base.js         ← Meu Chat — 00-base.js: peças comuns (MC) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/00-base.js)
js/98-banco.js        ← Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/10-banco.js)
js/98-online.js       ← Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Ante (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/11-online.js)
js/98-nuvem.js        ← Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/12-nuvem.js)
js/98-aovivo.js       ← Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num apa (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/13-aovivo.js)
js/98-entrada.js      ← Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/14-entrada.js)
js/98-ver-nuvem.js    ← Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CO (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/16-ver-nuvem.js)
js/98-provedores.js   ← Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenR (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/20-provedores.js)
js/98-memoria.js      ← Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/30-memoria.js)
js/98-contextos.js    ← Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que vo (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/33-contextos.js)
js/98-guia.js         ← 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/34-guia.js)
js/98-jeito.js        ← Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança d (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/35-jeito.js)
js/98-gasto.js        ← Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica:  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/36-gasto.js)
js/98-arquivos.js     ← Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-arquivos.js)
js/98-limpo.js        ← Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque deslig (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-limpo.js)
js/98-codigos.js      ← Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-codigos.js)
js/98-voz-conversa.js ← Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-voz-conversa.js)
js/98-qr.js           ← Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escol (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/39-qr.js)
js/98-voz.js          ← Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/40-voz.js)
js/98-pronto.js       ← Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/41-pronto.js)
js/98-testar.js       ← Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/42-testar.js)
js/98-links.js        ← Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "cola (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/43-links.js)
js/98-docs.js         ← Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada proj (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/44-docs.js)
js/98-mesa.js         ← Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (co (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/45-mesa.js)
js/98-internet.js     ← Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Cla (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/50-internet.js)
js/98-previa.js       ← Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/60-previa.js)
js/98-texto.js        ← Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, li (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/70-texto.js)
js/98-chat.js         ← Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, li (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/80-chat.js)
js/98-config.js       ← Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instru (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/85-config.js)
js/98-cofre.js        ← Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/87-cofre.js)
js/98-repo-terminal.js← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/88-repo-terminal.js)
js/98-kits.js         ← Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / ? (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/89-kits.js)
js/98-backup.js       ← Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajus (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/90-backup.js)
js/98-restaurar.js    ← Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/91-restaurar.js)
js/98-ponte-lab.js    ← 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratór (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/95-ponte-lab.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/janela-pc.js)
js/98-cofre-arquivo.js← 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Ch (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/cofre-arquivo.js)
js/98-ferramentas-lista.js← lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-lista.js)
js/98-ferramentas-montadas.js← Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferra (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-montadas.js)
js/98-guia-maikon.js  ← 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mi (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-maikon.js)
js/98-guia-versoes.js ← 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-versoes.js)
js/98-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/kits-terminal.js)
js/98-nuvem-neon.js   ← 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HT (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/nuvem-neon.js)
js/98-playground-replit.js← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/playground-replit.js)
js/98-reconhecer.js   ← ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/reconhecer.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/saldo-comum.js)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/segredos.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/voz-conversa.js)
js/98-nuvem-embutida.js← ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/nuvem-embutida.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/voz-francisco.py)
js/98-monta-projeto.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/monta-projeto.js)
js/98-montar.js       ← Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem me (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/montar.py)
js/98-oficina-v4.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/oficina-v4.js)
js/98-playground.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/playground.js)
js/98-preparador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/preparador.js)
js/98-procurar.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/procurar.js)
js/98-projeto-lab.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/projeto-lab.js)
js/98-pwa.js          ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/pwa.js)
js/98-raio-x-pasta.js ← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raio-x-pasta.js)
js/98-raiox-pacotes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-pacotes.js)
js/98-raiox-zip.js    ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-zip.js)
js/98-raiox.js        ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox.js)
js/98-restaurador.js  ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/restaurador.js)
js/98-scanner-pro.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/scanner-pro.js)
js/98-sem-chiclete.js ← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/sem-chiclete.js)
js/98-triagem.js      ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/triagem.js)
js/98-tsx-para-html.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/tsx-para-html.js)
js/98-um-por-um.js    ← Ferramenta do Caça-Bug 2.32 (17/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/um-por-um.js)
js/98-zip.js          ← Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/20-zip.js)
js/98-projeto.js      ← Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/30-projeto.js)
js/98-ferramentas.js  ← Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/40-ferramentas.js)
js/98-organizar.js    ← Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (a (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/45-organizar.js)
js/98-limpo.js        ← Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da R (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/46-limpo.js)
js/98-abrir-github.js ← Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um proje (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/47-abrir-github.js)
js/98-repo.js         ← Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco ( (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/48-repo.js)
js/98-relatorios.js   ← Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/50-relatorios.js)
js/98-comparar.js     ← Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais proje (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/60-comparar.js)
js/98-ia.js           ← Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Ge (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/70-ia.js)
js/98-terminal.js     ← Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/80-terminal.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/janela-pc.js)
js/98-chat-eco.js     ← gerado por embutir.py: o app "eco" inteiro num texto, para abrir com s (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-eco.js)
js/98-chat-oficial.js ← gerado por embutir.py: o app "oficial" inteiro num texto, para abrir c (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-oficial.js)
js/98-expo-core.js    ← expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Us (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/expo-core.js)
js/98-kits-embutidos.js← Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-B (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/kits-embutidos.js)
js/98-organizar-core.js← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/organizar-core.js)
js/98-plano-core.js   ← logica (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/plano-core.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/sk-repo.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/tema.js)
js/98-base.js         ← Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, av (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/00-base.js)
js/98-ia.js           ← Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter  (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/10-ia.js)
js/98-caso.js         ← Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevend (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/20-caso.js)
js/98-roteiro.js      ← Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/30-roteiro.js)
js/98-voz.js          ← Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz  (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js)
js/98-som.js          ← Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de loc (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/42-som.js)
js/98-voz-ia.js       ← Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz  (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js)
js/98-musica.js       ← Estúdio de Histórias — 46-musica.js: música de fundo criada pelo própr (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/46-musica.js)
js/98-voz-clonada.js  ← Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualque (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/47-voz-clonada.js)
js/98-imagens.js      ← Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criad (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/50-imagens.js)
js/98-imagens-ia.js   ← Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptad (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/52-imagens-ia.js)
js/98-video.js        ← Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e gr (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/60-video.js)
js/98-config.js       ← Estúdio de Histórias — 70-config.js: chave da IA e projeto (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/70-config.js)
js/98-arrumar.js      ← Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC  (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/75-arrumar.js)
js/98-inicio.js       ← Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as a (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/90-inicio.js)
js/98-voz-clonada.js  ← -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-clonada.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-francisco.py)
js/98-base.js         ← Meu Chat — 00-base.js: peças comuns (MC) (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/00-base.js)
js/98-banco.js        ← Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/10-banco.js)
js/98-online.js       ← Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Ante (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/11-online.js)
js/98-nuvem.js        ← Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/12-nuvem.js)
js/98-aovivo.js       ← Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num apa (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/13-aovivo.js)
js/98-entrada.js      ← Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/14-entrada.js)
js/98-ver-nuvem.js    ← Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CO (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/16-ver-nuvem.js)
js/98-provedores.js   ← Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenR (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/20-provedores.js)
js/98-memoria.js      ← Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/30-memoria.js)
js/98-contextos.js    ← Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que vo (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/33-contextos.js)
js/98-guia.js         ← 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual  (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/34-guia.js)
js/98-jeito.js        ← Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança d (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/35-jeito.js)
js/98-gasto.js        ← Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica:  (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/36-gasto.js)
js/98-arquivos.js     ← Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-arquivos.js)
js/98-limpo.js        ← Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque deslig (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-limpo.js)
js/98-codigos.js      ← Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-codigos.js)
js/98-voz-conversa.js ← Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-voz-conversa.js)
js/98-qr.js           ← Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escol (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/39-qr.js)
js/98-voz.js          ← Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/40-voz.js)
js/98-pronto.js       ← Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/41-pronto.js)
js/98-testar.js       ← Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/42-testar.js)
js/98-links.js        ← Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "cola (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/43-links.js)
js/98-docs.js         ← Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada proj (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/44-docs.js)
js/98-mesa.js         ← Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (co (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/45-mesa.js)
js/98-mesa-kits.js    ← Meu Chat — 46-mesa-kits.js (10/12): 🧰 os KITS dentro da mesa (a "caix (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/46-mesa-kits.js)
js/98-internet.js     ← Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Cla (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/50-internet.js)
js/98-previa.js       ← Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/60-previa.js)
js/98-texto.js        ← Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, li (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/70-texto.js)
js/98-chat.js         ← Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, li (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/80-chat.js)
js/98-config.js       ← Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instru (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/85-config.js)
js/98-cofre.js        ← Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/87-cofre.js)
js/98-repo-terminal.js← logica (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/88-repo-terminal.js)
js/98-kits.js         ← Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / ? (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/89-kits.js)
js/98-backup.js       ← Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajus (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/90-backup.js)
js/98-restaurar.js    ← Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒  (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/91-restaurar.js)
js/98-ponte-lab.js    ← 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratór (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/95-ponte-lab.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/janela-pc.js)
js/98-cofre-arquivo.js← 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Ch (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/cofre-arquivo.js)
js/98-ferramentas-lista.js← lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-lista.js)
js/98-ferramentas-montadas.js← Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferra (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-montadas.js)
js/98-guia-maikon.js  ← 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mi (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-maikon.js)
js/98-guia-versoes.js ← 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-versoes.js)
js/98-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/kits-terminal.js)
js/98-nuvem-neon.js   ← 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HT (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/nuvem-neon.js)
js/98-playground-replit.js← logica (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/playground-replit.js)
js/98-reconhecer.js   ← ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML  (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/reconhecer.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/saldo-comum.js)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/segredos.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/voz-conversa.js)
js/98-nuvem-embutida.js← ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/nuvem-embutida.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/voz-francisco.py)
js/98-base.js         ← Navegador SK — 00-base.js: peças comuns (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/00-base.js)
js/98-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/10-busca.js)
js/98-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/20-traducao.js)
js/98-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/30-leitura.js)
js/98-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/40-pagina.js)
js/98-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/50-guardar.js)
js/98-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/90-inicio.js)
js/98-tema.js         ← 15/12: 🌙/☀️ TROCAR COR — escuro (padrão) ou claro. Fica guardado nest (era client/public/ferramentas/mini-juridico/js/02-tema.js)
js/98-ia.js           ← Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (era client/public/ferramentas/mini-juridico/js/10-ia.js)
js/98-saldo.js        ← Assistente Jurídico — 11-saldo.js (05/12) 💳 QUANTO CUSTOU E QUANTO RE (era client/public/ferramentas/mini-juridico/js/11-saldo.js)
js/98-online.js       ← SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/ (era client/public/ferramentas/mini-juridico/js/12-online.js)
js/98-voz.js          ← Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 l (era client/public/ferramentas/mini-juridico/js/12-voz.js)
js/98-nuvem.js        ← SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO (era client/public/ferramentas/mini-juridico/js/13-nuvem.js)
js/98-entrada.js      ← SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) (era client/public/ferramentas/mini-juridico/js/14-entrada.js)
js/98-importar.js     ← Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), T (era client/public/ferramentas/mini-juridico/js/15-importar.js)
js/98-internet.js     ← Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUAL (era client/public/ferramentas/mini-juridico/js/16-internet.js)
js/98-banco.js        ← SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do (era client/public/ferramentas/mini-juridico/js/17-banco.js)
js/98-texto.js        ← Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve  (era client/public/ferramentas/mini-juridico/js/18-texto.js)
js/98-bd.js           ← logica (era client/public/ferramentas/mini-juridico/js/19-bd.js)
js/98-processar.js    ← Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto d (era client/public/ferramentas/mini-juridico/js/20-processar.js)
js/98-motor.js        ← SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os (era client/public/ferramentas/mini-juridico/js/21-motor.js)
js/98-drive.js        ← Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busc (era client/public/ferramentas/mini-juridico/js/22-drive.js)
js/98-processar-abas.js← Assistente Jurídico — 23-processar-abas.js (17/12-AP) ⚡ PROCESSAR EM A (era client/public/ferramentas/mini-juridico/js/23-processar-abas.js)
js/98-regras.js       ← Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, q (era client/public/ferramentas/mini-juridico/js/25-regras.js)
js/98-editor.js       ← Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (era client/public/ferramentas/mini-juridico/js/30-editor.js)
js/98-docx.js         ← Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui (era client/public/ferramentas/mini-juridico/js/35-docx.js)
js/98-conversa.js     ← Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso (era client/public/ferramentas/mini-juridico/js/40-conversa.js)
js/98-voz-conversa.js ← logica (era client/public/ferramentas/mini-juridico/js/42-voz-conversa.js)
js/98-clientes.js     ← Assistente Jurídico — 45-clientes.js  (02/12) 👥 Cadastro de clientes  (era client/public/ferramentas/mini-juridico/js/45-clientes.js)
js/98-documentos.js   ← Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelh (era client/public/ferramentas/mini-juridico/js/50-documentos.js)
js/98-github.js       ← Assistente Jurídico — 52-github.js  (04/12) ☁️ GITHUB COMO "NUVEM" — s (era client/public/ferramentas/mini-juridico/js/52-github.js)
js/98-biblioteca.js   ← Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [ (era client/public/ferramentas/mini-juridico/js/55-biblioteca.js)
js/98-restaurar.js    ← SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/ (era client/public/ferramentas/mini-juridico/js/56-restaurar.js)
js/98-codigos.js      ← Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GU (era client/public/ferramentas/mini-juridico/js/60-codigos.js)
js/98-ferramentas.js  ← Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funci (era client/public/ferramentas/mini-juridico/js/70-ferramentas.js)
js/98-terminal-pc.js  ← Assistente Jurídico — 72-terminal-pc.js (15/12) ⌨️ TERMINAL DO COMPUTA (era client/public/ferramentas/mini-juridico/js/72-terminal-pc.js)
js/98-config.js       ← Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Gro (era client/public/ferramentas/mini-juridico/js/80-config.js)
js/98-conta-neon-embutida.js← 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer  (era client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era client/public/ferramentas/mini-juridico/js/janela-pc.js)
js/98-conta-neon.js   ← logica (era client/public/ferramentas/mini-juridico/js/lib/conta-neon.js)
js/98-ai-studio.js    ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/ai-studio.js)
js/98-banco-neon-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js)
js/98-calculadora-sentenca-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js)
js/98-colador-html.js ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js)
js/98-comunicacoes-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js)
js/98-conversor-indices-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js)
js/98-datajud-html.js ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js)
js/98-estudio-historias.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js)
js/98-extrator-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js)
js/98-extrator-juridico-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js)
js/98-extrator-regras-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js)
js/98-gerenciador-chaves-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js)
js/98-leitor-md-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/leitor-md_html.js)
js/98-limpador-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js)
js/98-meu-chat.js     ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/meu-chat.js)
js/98-montador-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js)
js/98-montador-padroes-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js)
js/98-navegador-sk.js ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js)
js/98-perito-html.js  ← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js)
js/98-testar-ia-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/testar-ia_html.js)
js/98-token-pdpj-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js)
js/98-transcrever-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js)
js/98-um-por-um-html.js← logica (era client/public/ferramentas/mini-juridico/js/lib/ferr/um-por-um_html.js)
js/98-nuvem-neon.js   ← 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HT (era client/public/ferramentas/mini-juridico/js/lib/nuvem-neon.js)
js/98-playground-replit.js← logica (era client/public/ferramentas/mini-juridico/js/lib/playground-replit.js)
js/98-previa-viva.js  ← AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODU (era client/public/ferramentas/mini-juridico/js/lib/previa-viva.js)
js/98-receitas-guardar.js← 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no M (era client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js)
js/98-receitas-leitor.js← receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a I (era client/public/ferramentas/mini-juridico/js/lib/receitas-leitor.js)
js/98-receitas-prontas.js← AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro (era client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js)
js/98-reconhecer.js   ← ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML  (era client/public/ferramentas/mini-juridico/js/lib/reconhecer.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era client/public/ferramentas/mini-juridico/js/lib/segredos.js)
js/98-sk-backup.js    ← 💾 SK BACKUP + ♻️ RESTAURADOR (17/12) — o mesmo no Jurídico, no Mini S (era client/public/ferramentas/mini-juridico/js/lib/sk-backup.js)
js/98-nuvem-embutida.js← ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg (era client/public/ferramentas/mini-juridico/js/nuvem-embutida.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era client/public/ferramentas/mini-juridico/js/tema.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era client/public/ferramentas/mini-juridico/kits/voz-francisco.py)
js/98-datajud.js      ← 📡 Ponte do DataJud (CNJ) — a API pública não deixa ser chamada direto (era client/public/ferramentas/mini-juridico/netlify/functions/datajud.js)
js/98-plano-b.js      ← 🧩 PLANO B do SK Jurídico (28/10 · 18/12: qualquer chave, ler PDF/Word (era client/public/plano-b.js)
js/98-sk-porteiro.js  ← logica (era client/public/sk-porteiro.js)
js/98-use-mobile.js   ← logica (era client/src/hooks/use-mobile.tsx)
js/98-use-toast.js    ← logica (era client/src/hooks/use-toast.ts)
js/98-chaves.js       ← 🔑 Chave própria: reconhece QUALQUER chave pelo começo dela (prefixo). (era client/src/lib/chaves.ts)
js/98-legal-formatter.js← Converts AI-generated plain text (legal documents) to properly formatt (era client/src/lib/legal-formatter.ts)
js/98-queryclient.js  ← logica (era client/src/lib/queryClient.ts)
js/98-sync-storage.js ← SyncStorage — Persistência local robusta Usa IndexedDB como armazename (era client/src/lib/sync-storage.ts)
js/98-utils.js        ← logica (era client/src/lib/utils.ts)
js/98-app.js          ← tela (era client/src/App.tsx)
js/98-drizzle-config.js← Cria as tabelas no seu banco (Neon ou Supabase): coloque o endereço em (era drizzle.config.ts)
js/98-antigo-preload.js← SK Jurídico — Preload Electron Expõe APIs seguras para o renderer via  (era electron/antigo-preload.js)
js/98-main-antigo-1-7-0.js← SK Jurídico IA — Electron Main Process Versão: 1.7.0 Inicia o backend  (era electron/main-antigo-1.7.0.js)
js/98-voz.js          ← 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não  (era electron/voz.cjs)
js/98-permissoes-android.js← 🔓 Coloca o KIT COMPLETO de autorizações no APK (o GitHub roda isto an (era ferramentas/permissoes-android.cjs)
js/98-voltar-android.js← ⬅ Botão VOLTAR do celular dentro do APK: volta a página DENTRO do app  (era ferramentas/voltar-android.cjs)
js/98-iniciar.js      ← ⚖️ npm run dev — liga o SK Jurídico inteiro com UM comando: o SERVIDOR (era iniciar.mjs)
js/98-modelos-ia.js   ← 🤖 Nomes dos modelos de IA num lugar só (15/11). Quando o Google ou a  (era shared/modelos-ia.ts)
js/98-vite-config.js  ← ⚖️ SK Jurídico 1.7.1 (versão simplificada) — a TELA. npm run tela   →  (era vite.config.ts)
js/98-mapa-rotas.js   ← Ferramenta do Caça-Bug 2.30 (16/12) (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapa-rotas.js)
js/98-raiox-projetos.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-projetos.js)
js/98-mapa-rotas.js   ← Mapa de Rotas — 🧭 Mapa de Rotas🌙 (era client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html)
js/98-mapa-rotas-html.js← servidor (era client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js)
js/98-cacador-erros.js← 🐞 Caçador de erros — lado do SERVIDOR (só observa; não muda o funcion (era server/cacador-erros.ts)
js/98-file-storage.js ← SK Jurídico — FileStorage: armazenamento local em arquivo JSON Ativado (era server/file-storage.ts)
js/98-gemini-ponte.js ← Ponte do Gemini — chave nova "AQ." (e a antiga "AIza"). O Google troco (era server/gemini-ponte.ts)
js/98-gemini-reserva.js← 🛟 Reserva do Gemini (15/11): se o Google tirar um modelo do ar (erro  (era server/gemini-reserva.ts)
js/98-logger.js       ← servidor (era server/lib/logger.ts)
js/98-server.js       ← servidor (era server/index.ts)
js/98-local-config.js ← servidor (era server/local-config.ts)
js/98-jwt-auth.js     ← servidor (era server/middleware/jwt-auth.ts)
js/98-ai.js           ← servidor (era server/routes/ai.ts)
js/98-assinatura.js   ← Assinatura Digital — BirdID + VIDaaS + A1/A3 (ITI) BirdID é uma plataf (era server/routes/assinatura.ts)
js/98-auth-jwt.js     ← Auth JWT — Autenticação multi-usuário com JWT POST /api/auth/escritori (era server/routes/auth-jwt.ts)
js/98-colaborativo.js ← SK Jurídico v1.6.0 — Modo Colaborativo (SSE + REST) Permite que múltip (era server/routes/colaborativo.ts)
js/98-compat.js       ← 🔧 compat.ts — rotas que a TELA do 1.7 chama e que o servidor do 1.7 n (era server/routes/compat.ts)
js/98-crud.js         ← servidor (era server/routes/crud.ts)
js/98-drive-sync.js   ← Google Drive Sync — Sincronização completa de documentos POST /api/dri (era server/routes/drive-sync.ts)
js/98-extra.js        ← Extra routes migrated from ZIP2/routes.ts Covers: JWT, DataJud queries (era server/routes/extra.ts)
js/98-health.js       ← servidor (era server/routes/health.ts)
js/98-routes.js       ← servidor (era server/routes/index.ts)
js/98-integracoes.js  ← Integrações com sistemas jurídicos externos: e-SAJ, PROJUDI, SEEU, Epr (era server/routes/integracoes.ts)
js/98-jurisprudencia.js← servidor (era server/routes/jurisprudencia.ts)
js/98-ollama.js       ← 🦙 Ollama — IA grátis rodando no PRÓPRIO computador (ou no Termux do c (era server/routes/ollama.ts)
js/98-pje.js          ← PJe — Processo Judicial Eletrônico Consulta de processos via API públi (era server/routes/pje.ts)
js/98-prazos.js       ← Prazos processuais + Push Notifications FCM GET    /api/prazos         (era server/routes/prazos.ts)
js/98-settings.js     ← servidor (era server/routes/settings.ts)
js/98-status.js       ← Status e Health Check Estendido GET /api/status           — Status com (era server/routes/status.ts)
js/98-upload.js       ← servidor (era server/routes/upload.ts)
js/98-storage.js      ← servidor (era server/storage.ts)
js/98-404.js          ← SK Jurídico — Assistente IA (era client/404.html)
js/98-client.js       ← SK Jurídico — Assistente IA (era client/index.html)
js/98-calculadora-sentenca.js← Calculadora da Sentença — Memória de cálculo (era client/public/ferramentas/calculadora-sentenca.html)
js/98-colador.js      ← Colador de Links — 🔗 Colador de Links (era client/public/ferramentas/colador.html)
js/98-colecionador.js ← Colecionador de Comandos (era client/public/ferramentas/colecionador.html)
js/98-comparador.js   ← Comparador de Versões — ⚖️ Comparador de Versões (era client/public/ferramentas/comparador.html)
js/98-juntador.js     ← Juntador de Arquivos — 🧩 Juntador de Arquivos (era client/public/ferramentas/juntador.html)
js/98-laboratorio.js  ← Laboratório HTML — Advocacia Previdenciária (era client/public/ferramentas/laboratorio.html)
js/98-meu-chat.js     ← Meu Chat (era client/public/ferramentas/meu-chat/index.html)
js/98-ai-studio.js    ← AI Studio PC — Título (era client/public/ferramentas/mini-juridico/ferramentas/ai-studio/index.html)
js/98-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html)
js/98-ai-studio.js    ← AI Studio PC — Título (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/index.html)
js/98-meu-chat.js     ← Meu Chat (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/index.html)
js/98-cacabug.js      ← Caça-Bug (era client/public/ferramentas/mini-juridico/ferramentas/cacabug/index.html)
js/98-calculadora-sentenca.js← Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financei (era client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html)
js/98-colador.js      ← Colador de Links — 🔗 Colador de Links (era client/public/ferramentas/mini-juridico/ferramentas/colador.html)
js/98-comunicacoes.js ← Comunicações Processuais — ⚖️ Comunicações Processuais (era client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html)
js/98-conversor-indices.js← Conversor de Índices — Conversor de índices (era client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html)
js/98-datajud.js      ← Processos e Jurisprudência (CNJ) — Processos e jurisprudência (era client/public/ferramentas/mini-juridico/ferramentas/datajud.html)
js/98-estudio-historias.js← Estúdio de Histórias (era client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html)
js/98-extrator-juridico.js← Extrator Jurídico — Maikon Caldeira OAB/MG 183712 (era client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html)
js/98-extrator-regras.js← Extrator de Regras — 🧩 Extrator de Regras (era client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html)
js/98-extrator.js     ← Extrator de Sites — 🛠️ Extrator de Sites (era client/public/ferramentas/mini-juridico/ferramentas/extrator.html)
js/98-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html)
js/98-leitor-md.js    ← Leitor MD (era client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html)
js/98-limpador.js     ← Limpador de Processos — Limpador de Processos (era client/public/ferramentas/mini-juridico/ferramentas/limpador.html)
js/98-meu-chat.js     ← Meu Chat (era client/public/ferramentas/mini-juridico/ferramentas/meu-chat/index.html)
js/98-montador-padroes.js← Montador de Padrões — 🧩 Montador de Padrões (era client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html)
js/98-montador.js     ← Montador Universal — 🧩 Montador Universal (era client/public/ferramentas/mini-juridico/ferramentas/montador.html)
js/98-navegador-sk.js ← Navegador SK (era client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html)
js/98-perito.js       ← Perito de Metadados — Perito de Metadados (era client/public/ferramentas/mini-juridico/ferramentas/perito.html)
js/98-testar-ia.js    ← Testar chave de IA — 🔌 Testar chave de IA (era client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html)
js/98-token-pdpj.js   ← Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM (era client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html)
js/98-transcrever.js  ← Transcrever Áudio — 🎙 Transcrever Áudio (era client/public/ferramentas/mini-juridico/ferramentas/transcrever.html)
js/98-um-por-um.js    ← SK Um por Um (era client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html)
js/98-mini-juridico.js← SK Jurídico HTML (era client/public/ferramentas/mini-juridico/index.html)
js/98-montador-universal.js← Montador Universal — 🧩 Montador Universal (era client/public/ferramentas/montador-universal.html)
js/98-organizador.js  ← Organizador de Documentos — 📑 Organizador de Documentos (era client/public/ferramentas/organizador.html)
js/98-verificador-citacoes.js← Verificador de Citações (era client/public/ferramentas/verificador-citacoes.html)
js/98-ollama.js       ← 🦙 Ollama — SK Jurídico — 🦙 Ollama — IA grátis no seu aparelho (era client/public/ollama.html)
js/98-chave-ajuda.js  ← tela (era client/src/components/chave-ajuda.tsx)
js/98-ollama-card.js  ← 🦙 Ollama — IA grátis no próprio computador (ou no Termux do celular), (era client/src/components/ollama-card.tsx)
js/98-pwa-install.js  ← tela (era client/src/components/pwa-install.tsx)
js/98-theme-provider.js← tela (era client/src/components/theme-provider.tsx)
js/98-theme-toggle.js ← tela (era client/src/components/theme-toggle.tsx)
js/98-tiptap-editor.js← tela (era client/src/components/tiptap-editor.tsx)
js/98-accordion.js    ← tela (era client/src/components/ui/accordion.tsx)
js/98-alert-dialog.js ← tela (era client/src/components/ui/alert-dialog.tsx)
js/98-alert.js        ← tela (era client/src/components/ui/alert.tsx)
js/98-aspect-ratio.js ← tela (era client/src/components/ui/aspect-ratio.tsx)
js/98-avatar.js       ← tela (era client/src/components/ui/avatar.tsx)
js/98-badge.js        ← tela (era client/src/components/ui/badge.tsx)
js/98-breadcrumb.js   ← tela (era client/src/components/ui/breadcrumb.tsx)
js/98-button-group.js ← tela (era client/src/components/ui/button-group.tsx)
js/98-button.js       ← tela (era client/src/components/ui/button.tsx)
js/98-calendar.js     ← tela (era client/src/components/ui/calendar.tsx)
js/98-card.js         ← tela (era client/src/components/ui/card.tsx)
js/98-carousel.js     ← tela (era client/src/components/ui/carousel.tsx)
js/98-chart.js        ← tela (era client/src/components/ui/chart.tsx)
js/98-checkbox.js     ← tela (era client/src/components/ui/checkbox.tsx)
js/98-collapsible.js  ← tela (era client/src/components/ui/collapsible.tsx)
js/98-command.js      ← tela (era client/src/components/ui/command.tsx)
js/98-context-menu.js ← tela (era client/src/components/ui/context-menu.tsx)
js/98-dialog.js       ← tela (era client/src/components/ui/dialog.tsx)
js/98-drawer.js       ← tela (era client/src/components/ui/drawer.tsx)
js/98-dropdown-menu.js← tela (era client/src/components/ui/dropdown-menu.tsx)
js/98-empty.js        ← tela (era client/src/components/ui/empty.tsx)
js/98-field.js        ← tela (era client/src/components/ui/field.tsx)
js/98-form.js         ← tela (era client/src/components/ui/form.tsx)
js/98-hover-card.js   ← tela (era client/src/components/ui/hover-card.tsx)
js/98-input-group.js  ← tela (era client/src/components/ui/input-group.tsx)
js/98-input-otp.js    ← tela (era client/src/components/ui/input-otp.tsx)
js/98-input.js        ← tela (era client/src/components/ui/input.tsx)
js/98-item.js         ← tela (era client/src/components/ui/item.tsx)
js/98-kbd.js          ← tela (era client/src/components/ui/kbd.tsx)
js/98-label.js        ← tela (era client/src/components/ui/label.tsx)
js/98-menubar.js      ← tela (era client/src/components/ui/menubar.tsx)
js/98-navigation-menu.js← tela (era client/src/components/ui/navigation-menu.tsx)
js/98-pagination.js   ← tela (era client/src/components/ui/pagination.tsx)
js/98-popover.js      ← tela (era client/src/components/ui/popover.tsx)
js/98-progress.js     ← tela (era client/src/components/ui/progress.tsx)
js/98-radio-group.js  ← tela (era client/src/components/ui/radio-group.tsx)
js/98-resizable.js    ← tela (era client/src/components/ui/resizable.tsx)
js/98-scroll-area.js  ← tela (era client/src/components/ui/scroll-area.tsx)
js/98-select.js       ← tela (era client/src/components/ui/select.tsx)
js/98-separator.js    ← tela (era client/src/components/ui/separator.tsx)
js/98-sheet.js        ← tela (era client/src/components/ui/sheet.tsx)
js/98-sidebar.js      ← tela (era client/src/components/ui/sidebar.tsx)
js/98-skeleton.js     ← tela (era client/src/components/ui/skeleton.tsx)
js/98-slider.js       ← tela (era client/src/components/ui/slider.tsx)
js/98-sonner.js       ← tela (era client/src/components/ui/sonner.tsx)
js/98-spinner.js      ← tela (era client/src/components/ui/spinner.tsx)
js/98-switch.js       ← tela (era client/src/components/ui/switch.tsx)
js/98-table.js        ← tela (era client/src/components/ui/table.tsx)
js/98-tabs.js         ← tela (era client/src/components/ui/tabs.tsx)
js/98-textarea.js     ← tela (era client/src/components/ui/textarea.tsx)
js/98-toast.js        ← tela (era client/src/components/ui/toast.tsx)
js/98-toaster.js      ← tela (era client/src/components/ui/toaster.tsx)
js/98-toggle-group.js ← tela (era client/src/components/ui/toggle-group.tsx)
js/98-toggle.js       ← tela (era client/src/components/ui/toggle.tsx)
js/98-tooltip.js      ← tela (era client/src/components/ui/tooltip.tsx)
js/98-admin.js        ← tela (era client/src/pages/admin.tsx)
js/98-assinatura.js   ← tela (era client/src/pages/assinatura.tsx)
js/98-auditoria-financeira.js← tela (era client/src/pages/auditoria-financeira.tsx)
js/98-codigo.js       ← tela (era client/src/pages/codigo.tsx)
js/98-colaborativo.js ← SK Jurídico v1.6.0 — Modo Colaborativo Múltiplos advogados editam o me (era client/src/pages/colaborativo.tsx)
js/98-comparador-juridico.js← tela (era client/src/pages/comparador-juridico.tsx)
js/98-comunicacoes-cnj.js← tela (era client/src/pages/comunicacoes-cnj.tsx)
js/98-configuracoes.js← tela (era client/src/pages/configuracoes.tsx)
js/98-consulta-corporativo.js← tela (era client/src/pages/consulta-corporativo.tsx)
js/98-consulta-pdpj.js← tela (era client/src/pages/consulta-pdpj.tsx)
js/98-consulta-processual.js← tela (era client/src/pages/consulta-processual.tsx)
js/98-ementas.js      ← tela (era client/src/pages/ementas.tsx)
js/98-escritorio.js   ← tela (era client/src/pages/escritorio.tsx)
js/98-ferramentas.js  ← tela (era client/src/pages/ferramentas.tsx)
js/98-filtrador.js    ← tela (era client/src/pages/filtrador.tsx)
js/98-historico.js    ← tela (era client/src/pages/historico.tsx)
js/98-jurisprudencia.js← tela (era client/src/pages/jurisprudencia.tsx)
js/98-legal-assistant.js← tela (era client/src/pages/legal-assistant.tsx)
js/98-login.js        ← tela (era client/src/pages/login.tsx)
js/98-not-found.js    ← tela (era client/src/pages/not-found.tsx)
js/98-painel-processos.js← tela (era client/src/pages/painel-processos.tsx)
js/98-pje.js          ← tela (era client/src/pages/pje.tsx)
js/98-playground.js   ← tela (era client/src/pages/playground.tsx)
js/98-prazos.js       ← tela (era client/src/pages/prazos.tsx)
js/98-previdenciario.js← tela (era client/src/pages/previdenciario.tsx)
js/98-robo-djen.js    ← tela (era client/src/pages/robo-djen.tsx)
js/98-status.js       ← tela (era client/src/pages/status.tsx)
js/98-templates-juridicos.js← tela (era client/src/pages/templates-juridicos.tsx)
js/98-token-generator.js← tela (era client/src/pages/token-generator.tsx)
js/98-tramitacao.js   ← tela (era client/src/pages/tramitacao.tsx)
js/98-inicio.js       ← SK-Juridico-1-7-6-18-12-I — SK-Juridico-1-7-6-18-12-I (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `shared/schema.ts` | `js/10-schema.js` | dados | — | — |
| 2 | `shared/db.ts` | `js/15-db.js` | dados | — | schema.ts |
| 3 | `build-server.mjs` | `js/20-build-server.js` | logica | buildAll | — |
| 4 | `capacitor.config.ts` | `js/25-capacitor-config.js` | logica | — | — |
| 5 | `client/public/cacador-erros.js` | `js/30-cacador-erros.js` | logica | 🐞 CAÇADOR DE ERROS — só observa, não muda nada no Jurídico. Anota sozinho: - erros da pág | — |
| 6 | `client/public/ferramentas/meu-chat/js/00-base.js` | `js/35-base.js` | logica | Meu Chat — 00-base.js: peças comuns (MC) | — |
| 7 | `client/public/ferramentas/meu-chat/js/10-banco.js` | `js/40-banco.js` | logica | Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fecha | — |
| 8 | `client/public/ferramentas/meu-chat/js/11-online.js` | `js/45-online.js` | logica | Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho gua | — |
| 9 | `client/public/ferramentas/meu-chat/js/12-nuvem.js` | `js/50-nuvem.js` | logica | Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM int | — |
| 10 | `client/public/ferramentas/meu-chat/js/13-aovivo.js` | `js/55-aovivo.js` | logica | Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no out | — |
| 11 | `client/public/ferramentas/meu-chat/js/14-entrada.js` | `js/60-entrada.js` | logica | Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu | — |
| 12 | `client/public/ferramentas/meu-chat/js/16-ver-nuvem.js` | `js/65-ver-nuvem.js` | logica | Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está gu | — |
| 13 | `client/public/ferramentas/meu-chat/js/20-provedores.js` | `js/70-provedores.js` | logica | Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepS | — |
| 14 | `client/public/ferramentas/meu-chat/js/30-memoria.js` | `js/75-memoria.js` | logica | Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha | — |
| 15 | `client/public/ferramentas/meu-chat/js/33-contextos.js` | `js/80-contextos.js` | logica | Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. D | — |
| 16 | `client/public/ferramentas/meu-chat/js/34-guia.js` | `js/85-guia.js` | logica | 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a | — |
| 17 | `client/public/ferramentas/meu-chat/js/35-jeito.js` | `js/90-jeito.js` | logica | Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troc | — |
| 18 | `client/public/ferramentas/meu-chat/js/36-gasto.js` | `js/91-gasto.js` | logica | Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resp | — |
| 19 | `client/public/ferramentas/meu-chat/js/37-arquivos.js` | `js/92-arquivos.js` | logica | Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer text | — |
| 20 | `client/public/ferramentas/meu-chat/js/37-limpo.js` | `js/93-limpo.js` | logica | Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app col | — |
| 21 | `client/public/ferramentas/meu-chat/js/38-codigos.js` | `js/94-codigos.js` | logica | Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico origina | — |
| 22 | `client/public/ferramentas/meu-chat/js/38-voz-conversa.js` | `js/95-voz-conversa.js` | logica | Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat ofi | — |
| 23 | `client/public/ferramentas/meu-chat/js/39-qr.js` | `js/96-qr.js` | logica | Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o tex | — |
| 24 | `client/public/ferramentas/meu-chat/js/40-voz.js` | `js/97-voz.js` | logica | Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙ | — |
| 25 | `client/public/ferramentas/meu-chat/js/41-pronto.js` | `js/98-pronto.js` | logica | Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer | — |
| 26 | `client/public/ferramentas/meu-chat/js/42-testar.js` | `js/98-testar.js` | logica | Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = u | — |
| 27 | `client/public/ferramentas/meu-chat/js/43-links.js` | `js/98-links.js` | logica | Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui d | — |
| 28 | `client/public/ferramentas/meu-chat/js/44-docs.js` | `js/98-docs.js` | logica | Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md | — |
| 29 | `client/public/ferramentas/meu-chat/js/45-mesa.js` | `js/98-mesa.js` | logica | Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tabl | — |
| 30 | `client/public/ferramentas/meu-chat/js/50-internet.js` | `js/98-internet.js` | logica | Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinh | — |
| 31 | `client/public/ferramentas/meu-chat/js/60-previa.js` | `js/98-previa.js` | logica | Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como  | — |
| 32 | `client/public/ferramentas/meu-chat/js/70-texto.js` | `js/98-texto.js` | logica | Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos  | — |
| 33 | `client/public/ferramentas/meu-chat/js/80-chat.js` | `js/98-chat.js` | logica | Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). C | — |
| 34 | `client/public/ferramentas/meu-chat/js/85-config.js` | `js/98-config.js` | logica | Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema | — |
| 35 | `client/public/ferramentas/meu-chat/js/87-cofre.js` | `js/98-cofre.js` | logica | Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) | — |
| 36 | `client/public/ferramentas/meu-chat/js/88-repo-terminal.js` | `js/98-repo-terminal.js` | logica | pausa, pCaixa, b64, deB64 | — |
| 37 | `client/public/ferramentas/meu-chat/js/89-kits.js` | `js/98-kits.js` | logica | Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do | — |
| 38 | `client/public/ferramentas/meu-chat/js/90-backup.js` | `js/98-backup.js` | logica | Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM | — |
| 39 | `client/public/ferramentas/meu-chat/js/91-restaurar.js` | `js/98-restaurar.js` | logica | Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora ente | — |
| 40 | `client/public/ferramentas/meu-chat/js/95-ponte-lab.js` | `js/98-ponte-lab.js` | logica | 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o La | — |
| 41 | `client/public/ferramentas/meu-chat/js/99-app.js` | css/app.css | logica | Meu Chat — 99-app.js: liga tudo quando abre | — |
| 42 | `client/public/ferramentas/meu-chat/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 43 | `client/public/ferramentas/meu-chat/js/lib/cofre-arquivo.js` | `js/98-cofre-arquivo.js` | logica | 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier dep | — |
| 44 | `client/public/ferramentas/meu-chat/js/lib/ferramentas-lista.js` | `js/98-ferramentas-lista.js` | logica | lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa | — |
| 45 | `client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js` | `js/98-ferramentas-montadas.js` | logica | Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html s | — |
| 46 | `client/public/ferramentas/meu-chat/js/lib/guia-maikon.js` | `js/98-guia-maikon.js` | logica | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A | — |
| 47 | `client/public/ferramentas/meu-chat/js/lib/guia-versoes.js` | `js/98-guia-versoes.js` | logica | 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo  | — |
| 48 | `client/public/ferramentas/meu-chat/js/lib/kits-terminal.js` | `js/98-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 49 | `client/public/ferramentas/meu-chat/js/lib/nuvem-neon.js` | `js/98-nuvem-neon.js` | logica | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o ende | — |
| 50 | `client/public/ferramentas/meu-chat/js/lib/playground-replit.js` | `js/98-playground-replit.js` | logica | ESC, App, completo, limparDoc | — |
| 51 | `client/public/ferramentas/meu-chat/js/lib/reconhecer.js` | `js/98-reconhecer.js` | logica | ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Receb | — |
| 52 | `client/public/ferramentas/meu-chat/js/lib/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 53 | `client/public/ferramentas/meu-chat/js/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 54 | `client/public/ferramentas/meu-chat/js/lib/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 55 | `client/public/ferramentas/meu-chat/js/nuvem-embutida.js` | `js/98-nuvem-embutida.js` | logica | ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave | — |
| 56 | `client/public/ferramentas/meu-chat/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 57 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ais-tudo.js` | `js/98-ais-tudo.js` | logica | AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 K | — |
| 58 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/baixar-seguro.js` | `js/98-baixar-seguro.js` | logica | AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular ap | — |
| 59 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/celular-firme.js` | `js/98-celular-firme.js` | logica | AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (? | — |
| 60 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/conversa-celular.js` | `js/98-conversa-celular.js` | logica | AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arqu | — |
| 61 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/economico.js` | `js/98-economico.js` | logica | 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens | — |
| 62 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/editor-projeto.js` | `js/98-editor-projeto.js` | logica | 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, | — |
| 63 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ferramentas-extras.js` | `js/98-ferramentas-extras.js` | logica | AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app | — |
| 64 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/github-projeto.js` | `js/98-github-projeto.js` | logica | AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 | — |
| 65 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/juridico-motor.js` | `js/98-juridico-motor.js` | logica | AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo  | — |
| 66 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/kits-terminal.js` | `js/98-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 67 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/md-vivo.js` | `js/98-md-vivo.js` | logica | 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de co | — |
| 68 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/modo-juridico.js` | `js/98-modo-juridico.js` | logica | AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (impo | — |
| 69 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pacotes.js` | `js/98-pacotes.js` | logica | AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligad | — |
| 70 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/partes-juntar.js` | `js/98-partes-juntar.js` | logica | AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a  | — |
| 71 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-acoes.js` | `js/98-pc-acoes.js` | logica | AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do  | — |
| 72 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-extras.js` | `js/98-pc-extras.js` | logica | $id, tokenTerm, virouPC, acharTerminalPC | — |
| 73 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ponte-pai.js` | `js/98-ponte-pai.js` | logica | 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do | — |
| 74 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/previa-viva.js` | `js/98-previa-viva.js` | logica | AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os ar | — |
| 75 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-guardar.js` | `js/98-receitas-guardar.js` | logica | 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico | — |
| 76 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-leitor.js` | `js/98-receitas-leitor.js` | logica | receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o . | — |
| 77 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-prontas.js` | `js/98-receitas-prontas.js` | logica | AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro | — |
| 78 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas.js` | `js/98-receitas.js` | logica | $id, toast, esc, pausa | — |
| 79 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/repo-ais.js` | `js/98-repo-ais.js` | logica | AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda  | — |
| 80 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/rodar-projeto.js` | `js/98-rodar-projeto.js` | logica | ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o códi | — |
| 81 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 82 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 83 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/tela-compacta.js` | `js/98-tela-compacta.js` | logica | AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a lin | — |
| 84 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-chat.js` | `js/98-terminal-chat.js` | logica | AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o te | — |
| 85 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-claro.js` | `js/98-terminal-claro.js` | logica | AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fica claro também (ant | — |
| 86 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-ais.js` | `js/98-voz-ais.js` | logica | AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA  | — |
| 87 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 88 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/zip-indice.js` | `js/98-zip-indice.js` | logica | 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a l | — |
| 89 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/juntar.py` | `js/98-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 90 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/organizar.py` | `js/98-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 91 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/servir.py` | `js/98-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 92 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 93 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 94 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js` | `js/98-ais-tudo.js` | logica | AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 K | — |
| 95 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/baixar-seguro.js` | `js/98-baixar-seguro.js` | logica | AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular ap | — |
| 96 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/celular-firme.js` | `js/98-celular-firme.js` | logica | AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (? | — |
| 97 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/conversa-celular.js` | `js/98-conversa-celular.js` | logica | AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arqu | — |
| 98 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/economico.js` | `js/98-economico.js` | logica | 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens | — |
| 99 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/editor-projeto.js` | `js/98-editor-projeto.js` | logica | 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, | — |
| 100 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js` | `js/98-ferramentas-extras.js` | logica | AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app | — |
| 101 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js` | `js/98-github-projeto.js` | logica | AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 | — |
| 102 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js` | `js/98-juridico-motor.js` | logica | AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo  | — |
| 103 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js` | `js/98-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 104 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/md-vivo.js` | `js/98-md-vivo.js` | logica | 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de co | — |
| 105 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js` | `js/98-modo-juridico.js` | logica | AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (impo | — |
| 106 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pacotes.js` | `js/98-pacotes.js` | logica | AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligad | — |
| 107 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/partes-juntar.js` | `js/98-partes-juntar.js` | logica | AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a  | — |
| 108 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js` | `js/98-pc-acoes.js` | logica | AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do  | — |
| 109 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js` | `js/98-pc-extras.js` | logica | $id, tokenTerm, virouPC, acharTerminalPC | — |
| 110 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ponte-pai.js` | `js/98-ponte-pai.js` | logica | 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do | — |
| 111 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/previa-viva.js` | `js/98-previa-viva.js` | logica | AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os ar | — |
| 112 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js` | `js/98-receitas-guardar.js` | logica | 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico | — |
| 113 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-leitor.js` | `js/98-receitas-leitor.js` | logica | receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o . | — |
| 114 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js` | `js/98-receitas-prontas.js` | logica | AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro | — |
| 115 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js` | `js/98-receitas.js` | logica | $id, toast, esc, pausa | — |
| 116 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/repo-ais.js` | `js/98-repo-ais.js` | logica | AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda  | — |
| 117 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js` | `js/98-rodar-projeto.js` | logica | ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o códi | — |
| 118 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 119 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 120 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/tela-compacta.js` | `js/98-tela-compacta.js` | logica | AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a lin | — |
| 121 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-chat.js` | `js/98-terminal-chat.js` | logica | AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o te | — |
| 122 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-claro.js` | `js/98-terminal-claro.js` | logica | AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fica claro também (ant | — |
| 123 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-ais.js` | `js/98-voz-ais.js` | logica | AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA  | — |
| 124 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 125 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/zip-indice.js` | `js/98-zip-indice.js` | logica | 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a l | — |
| 126 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/juntar.py` | `js/98-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 127 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/organizar.py` | `js/98-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 128 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/servir.py` | `js/98-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 129 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 130 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 131 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-corretor.js` | `js/98-analisador-corretor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).h | — |
| 132 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-projeto.js` | `js/98-analisador-projeto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Analisa | — |
| 133 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-universal.js` | `js/98-analisador-universal.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 134 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/banco-neon.js` | `js/98-banco-neon.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 135 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/caca-sql.js` | `js/98-caca-sql.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sq | — |
| 136 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/catalogador.js` | `js/98-catalogador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalog | — |
| 137 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/chaves.js` | `js/98-chaves.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 138 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js` | `js/98-cirurgiao-juridico.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).h | — |
| 139 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao.js` | `js/98-cirurgiao.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 140 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/colecionador-receitas.js` | `js/98-colecionador-receitas.js` | logica | Ferramenta do Caça-Bug 2.22 | — |
| 141 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/comparador-versoes.js` | `js/98-comparador-versoes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html | — |
| 142 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/corretor-auto.js` | `js/98-corretor-auto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Correto | — |
| 143 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dependencias.js` | `js/98-dependencias.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).h | — |
| 144 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/desembrulhar.js` | `js/98-desembrulhar.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 145 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/destravar-html.js` | `js/98-destravar-html.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 146 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dissecador.js` | `js/98-dissecador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: disseca | — |
| 147 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dividir-juntar.js` | `js/98-dividir-juntar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir | — |
| 148 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/gerador-eas.js` | `js/98-gerador-eas.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 149 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/imagem.js` | `js/98-imagem.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 150 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/juntador-plus.js` | `js/98-juntador-plus.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 151 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-backup.js` | `js/98-leitor-backup.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 152 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-md.js` | `js/98-leitor-md.js` | logica | Ferramenta do Caça-Bug 2.31 (17/12) | — |
| 153 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor.js` | `js/98-leitor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor- | — |
| 154 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/limpa-projeto.js` | `js/98-limpa-projeto.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 155 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapeador.js` | `js/98-mapeador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeado | — |
| 156 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/markdown.js` | `js/98-markdown.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 157 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/00-base.js` | `js/98-base.js` | logica | Meu Chat — 00-base.js: peças comuns (MC) | — |
| 158 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/10-banco.js` | `js/98-banco.js` | logica | Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fecha | — |
| 159 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/11-online.js` | `js/98-online.js` | logica | Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho gua | — |
| 160 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/12-nuvem.js` | `js/98-nuvem.js` | logica | Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM int | — |
| 161 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/13-aovivo.js` | `js/98-aovivo.js` | logica | Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no out | — |
| 162 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/14-entrada.js` | `js/98-entrada.js` | logica | Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu | — |
| 163 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/16-ver-nuvem.js` | `js/98-ver-nuvem.js` | logica | Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está gu | — |
| 164 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/20-provedores.js` | `js/98-provedores.js` | logica | Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepS | — |
| 165 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/30-memoria.js` | `js/98-memoria.js` | logica | Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha | — |
| 166 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/33-contextos.js` | `js/98-contextos.js` | logica | Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. D | — |
| 167 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/34-guia.js` | `js/98-guia.js` | logica | 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a | — |
| 168 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/35-jeito.js` | `js/98-jeito.js` | logica | Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troc | — |
| 169 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/36-gasto.js` | `js/98-gasto.js` | logica | Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resp | — |
| 170 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-arquivos.js` | `js/98-arquivos.js` | logica | Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer text | — |
| 171 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-limpo.js` | `js/98-limpo.js` | logica | Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app col | — |
| 172 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-codigos.js` | `js/98-codigos.js` | logica | Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico origina | — |
| 173 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-voz-conversa.js` | `js/98-voz-conversa.js` | logica | Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat ofi | — |
| 174 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/39-qr.js` | `js/98-qr.js` | logica | Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o tex | — |
| 175 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/40-voz.js` | `js/98-voz.js` | logica | Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙ | — |
| 176 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/41-pronto.js` | `js/98-pronto.js` | logica | Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer | — |
| 177 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/42-testar.js` | `js/98-testar.js` | logica | Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = u | — |
| 178 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/43-links.js` | `js/98-links.js` | logica | Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui d | — |
| 179 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/44-docs.js` | `js/98-docs.js` | logica | Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md | — |
| 180 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/45-mesa.js` | `js/98-mesa.js` | logica | Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tabl | — |
| 181 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/50-internet.js` | `js/98-internet.js` | logica | Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinh | — |
| 182 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/60-previa.js` | `js/98-previa.js` | logica | Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como  | — |
| 183 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/70-texto.js` | `js/98-texto.js` | logica | Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos  | — |
| 184 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/80-chat.js` | `js/98-chat.js` | logica | Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). C | — |
| 185 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/85-config.js` | `js/98-config.js` | logica | Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema | — |
| 186 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/87-cofre.js` | `js/98-cofre.js` | logica | Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) | — |
| 187 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/88-repo-terminal.js` | `js/98-repo-terminal.js` | logica | pausa, pCaixa, b64, deB64 | — |
| 188 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/89-kits.js` | `js/98-kits.js` | logica | Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do | — |
| 189 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/90-backup.js` | `js/98-backup.js` | logica | Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM | — |
| 190 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/91-restaurar.js` | `js/98-restaurar.js` | logica | Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora ente | — |
| 191 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/95-ponte-lab.js` | `js/98-ponte-lab.js` | logica | 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o La | — |
| 192 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/99-app.js` | css/app.css | logica | Meu Chat — 99-app.js: liga tudo quando abre | — |
| 193 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 194 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/cofre-arquivo.js` | `js/98-cofre-arquivo.js` | logica | 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier dep | — |
| 195 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-lista.js` | `js/98-ferramentas-lista.js` | logica | lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa | — |
| 196 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-montadas.js` | `js/98-ferramentas-montadas.js` | logica | Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html s | — |
| 197 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-maikon.js` | `js/98-guia-maikon.js` | logica | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A | — |
| 198 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-versoes.js` | `js/98-guia-versoes.js` | logica | 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo  | — |
| 199 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/kits-terminal.js` | `js/98-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 200 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/nuvem-neon.js` | `js/98-nuvem-neon.js` | logica | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o ende | — |
| 201 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/playground-replit.js` | `js/98-playground-replit.js` | logica | ESC, App, completo, limparDoc | — |
| 202 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/reconhecer.js` | `js/98-reconhecer.js` | logica | ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Receb | — |
| 203 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 204 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 205 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 206 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/nuvem-embutida.js` | `js/98-nuvem-embutida.js` | logica | ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave | — |
| 207 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 208 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/monta-projeto.js` | `js/98-monta-projeto.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 209 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/montar.py` | `js/98-montar.js` | logica | Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: pyt | — |
| 210 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/oficina-v4.js` | `js/98-oficina-v4.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.h | — |
| 211 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/playground.js` | `js/98-playground.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playgro | — |
| 212 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/preparador.js` | `js/98-preparador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: prepara | package.json |
| 213 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/procurar.js` | `js/98-procurar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procura | — |
| 214 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/projeto-lab.js` | `js/98-projeto-lab.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 215 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/pwa.js` | `js/98-pwa.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 ( | — |
| 216 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raio-x-pasta.js` | `js/98-raio-x-pasta.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 217 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-pacotes.js` | `js/98-raiox-pacotes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html | — |
| 218 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-zip.js` | `js/98-raiox-zip.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x- | — |
| 219 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox.js` | `js/98-raiox.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 220 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/restaurador.js` | `js/98-restaurador.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 221 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/scanner-pro.js` | `js/98-scanner-pro.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html | — |
| 222 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/sem-chiclete.js` | `js/98-sem-chiclete.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 223 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/triagem.js` | `js/98-triagem.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 224 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/tsx-para-html.js` | `js/98-tsx-para-html.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 225 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/um-por-um.js` | `js/98-um-por-um.js` | logica | Ferramenta do Caça-Bug 2.32 (17/12) | — |
| 226 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/00-core.js` | css/app.css | logica | Caça-Bug — 00-core.js (a mesma base do Mini SK, com banco próprio) Base de tudo: atalhos,  | — |
| 227 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/20-zip.js` | `js/98-zip.js` | logica | Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa ( | — |
| 228 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/30-projeto.js` | `js/98-projeto.js` | logica | Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no a | — |
| 229 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/40-ferramentas.js` | `js/98-ferramentas.js` | logica | Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito | — |
| 230 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/45-organizar.js` | `js/98-organizar.js` | logica | Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolad | — |
| 231 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/46-limpo.js` | `js/98-limpo.js` | logica | Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo:  | — |
| 232 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/47-abrir-github.js` | `js/98-abrir-github.js` | logica | Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, c | — |
| 233 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/48-repo.js` | `js/98-repo.js` | logica | Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o  | — |
| 234 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/50-relatorios.js` | `js/98-relatorios.js` | logica | Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho,  | — |
| 235 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/60-comparar.js` | `js/98-comparar.js` | logica | Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja | — |
| 236 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/70-ia.js` | `js/98-ia.js` | logica | Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRout | — |
| 237 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/80-terminal.js` | `js/98-terminal.js` | logica | Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laborat | — |
| 238 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/99-app.js` | css/app.css | logica | Caça-Bug — 99-app.js Liga tudo: abas de baixo, tela de Projetos e tela de Diagnóstico | — |
| 239 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 240 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-eco.js` | `js/98-chat-eco.js` | logica | gerado por embutir.py: o app "eco" inteiro num texto, para abrir com srcdoc (funciona fora | — |
| 241 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-oficial.js` | `js/98-chat-oficial.js` | logica | gerado por embutir.py: o app "oficial" inteiro num texto, para abrir com srcdoc (funciona  | — |
| 242 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/expo-core.js` | `js/98-expo-core.js` | logica | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (D | app.json |
| 243 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/kits-embutidos.js` | `js/98-kits-embutidos.js` | logica | Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como arquivo | — |
| 244 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/organizar-core.js` | `js/98-organizar-core.js` | logica | base, dir, ext, norm | — |
| 245 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/plano-core.js` | `js/98-plano-core.js` | logica | ext, uniq, normRota, arvore | — |
| 246 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 247 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 248 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/00-base.js` | `js/98-base.js` | logica | Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas) | — |
| 249 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/10-ia.js` | `js/98-ia.js` | logica | Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatível) | — |
| 250 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/20-caso.js` | `js/98-caso.js` | logica | Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir o roteiro | — |
| 251 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/30-roteiro.js` | `js/98-roteiro.js` | logica | Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro | — |
| 252 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js` | `js/98-voz.js` | logica | Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz (gravada no teleprom | — |
| 253 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/42-som.js` | `js/98-som.js` | logica | Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tudo no apare | — |
| 254 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js` | `js/98-voz-ia.js` | logica | Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz da IA do Google (Gem | — |
| 255 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/46-musica.js` | `js/98-musica.js` | logica | Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, conforme o c | — |
| 256 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/47-voz-clonada.js` | `js/98-voz-clonada.js` | logica | Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (no PC, com  | — |
| 257 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/50-imagens.js` | `js/98-imagens.js` | logica | Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA ou escolhid | — |
| 258 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/52-imagens-ia.js` | `js/98-imagens-ia.js` | logica | Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso de cada c | — |
| 259 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/60-video.js` | `js/98-video.js` | logica | Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o vídeo (no próp | — |
| 260 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/70-config.js` | `js/98-config.js` | logica | Estúdio de Histórias — 70-config.js: chave da IA e projeto | — |
| 261 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/75-arrumar.js` | `js/98-arrumar.js` | logica | Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC (programa do Estúdio | — |
| 262 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/90-inicio.js` | `js/98-inicio.js` | logica | Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas | — |
| 263 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-clonada.py` | `js/98-voz-clonada.js` | logica | -*- coding: utf-8 -*- | — |
| 264 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 265 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/00-base.js` | `js/98-base.js` | logica | Meu Chat — 00-base.js: peças comuns (MC) | — |
| 266 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/10-banco.js` | `js/98-banco.js` | logica | Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fecha | — |
| 267 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/11-online.js` | `js/98-online.js` | logica | Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho gua | — |
| 268 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/12-nuvem.js` | `js/98-nuvem.js` | logica | Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM int | — |
| 269 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/13-aovivo.js` | `js/98-aovivo.js` | logica | Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no out | — |
| 270 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/14-entrada.js` | `js/98-entrada.js` | logica | Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu | — |
| 271 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/16-ver-nuvem.js` | `js/98-ver-nuvem.js` | logica | Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está gu | — |
| 272 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/20-provedores.js` | `js/98-provedores.js` | logica | Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepS | — |
| 273 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/30-memoria.js` | `js/98-memoria.js` | logica | Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha | — |
| 274 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/33-contextos.js` | `js/98-contextos.js` | logica | Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. D | — |
| 275 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/34-guia.js` | `js/98-guia.js` | logica | 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a | — |
| 276 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/35-jeito.js` | `js/98-jeito.js` | logica | Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troc | — |
| 277 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/36-gasto.js` | `js/98-gasto.js` | logica | Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resp | — |
| 278 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-arquivos.js` | `js/98-arquivos.js` | logica | Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer text | — |
| 279 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-limpo.js` | `js/98-limpo.js` | logica | Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app col | — |
| 280 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-codigos.js` | `js/98-codigos.js` | logica | Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico origina | — |
| 281 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-voz-conversa.js` | `js/98-voz-conversa.js` | logica | Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat ofi | — |
| 282 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/39-qr.js` | `js/98-qr.js` | logica | Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o tex | — |
| 283 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/40-voz.js` | `js/98-voz.js` | logica | Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙ | — |
| 284 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/41-pronto.js` | `js/98-pronto.js` | logica | Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer | — |
| 285 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/42-testar.js` | `js/98-testar.js` | logica | Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = u | — |
| 286 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/43-links.js` | `js/98-links.js` | logica | Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui d | — |
| 287 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/44-docs.js` | `js/98-docs.js` | logica | Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md | — |
| 288 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/45-mesa.js` | `js/98-mesa.js` | logica | Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tabl | — |
| 289 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/46-mesa-kits.js` | `js/98-mesa-kits.js` | logica | Meu Chat — 46-mesa-kits.js (10/12): 🧰 os KITS dentro da mesa (a "caixinha"). No celular a | — |
| 290 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/50-internet.js` | `js/98-internet.js` | logica | Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinh | — |
| 291 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/60-previa.js` | `js/98-previa.js` | logica | Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como  | — |
| 292 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/70-texto.js` | `js/98-texto.js` | logica | Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos  | — |
| 293 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/80-chat.js` | `js/98-chat.js` | logica | Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). C | — |
| 294 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/85-config.js` | `js/98-config.js` | logica | Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema | — |
| 295 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/87-cofre.js` | `js/98-cofre.js` | logica | Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) | — |
| 296 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/88-repo-terminal.js` | `js/98-repo-terminal.js` | logica | pausa, pCaixa, b64, deB64 | — |
| 297 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/89-kits.js` | `js/98-kits.js` | logica | Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do | — |
| 298 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/90-backup.js` | `js/98-backup.js` | logica | Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM | — |
| 299 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/91-restaurar.js` | `js/98-restaurar.js` | logica | Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora ente | — |
| 300 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/95-ponte-lab.js` | `js/98-ponte-lab.js` | logica | 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o La | — |
| 301 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/99-app.js` | css/app.css | logica | Meu Chat — 99-app.js: liga tudo quando abre | — |
| 302 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 303 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/cofre-arquivo.js` | `js/98-cofre-arquivo.js` | logica | 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier dep | — |
| 304 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-lista.js` | `js/98-ferramentas-lista.js` | logica | lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa | — |
| 305 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-montadas.js` | `js/98-ferramentas-montadas.js` | logica | Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html s | — |
| 306 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-maikon.js` | `js/98-guia-maikon.js` | logica | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A | — |
| 307 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-versoes.js` | `js/98-guia-versoes.js` | logica | 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo  | — |
| 308 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/kits-terminal.js` | `js/98-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 309 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/nuvem-neon.js` | `js/98-nuvem-neon.js` | logica | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o ende | — |
| 310 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/playground-replit.js` | `js/98-playground-replit.js` | logica | ESC, App, completo, limparDoc | — |
| 311 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/reconhecer.js` | `js/98-reconhecer.js` | logica | ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Receb | — |
| 312 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 313 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 314 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 315 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/nuvem-embutida.js` | `js/98-nuvem-embutida.js` | logica | ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave | — |
| 316 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 317 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/00-base.js` | `js/98-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 318 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/10-busca.js` | `js/98-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 319 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/20-traducao.js` | `js/98-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 320 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/30-leitura.js` | `js/98-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 321 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/40-pagina.js` | `js/98-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 322 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/50-guardar.js` | `js/98-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 323 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/90-inicio.js` | `js/98-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 324 | `client/public/ferramentas/mini-juridico/js/00-core.js` | css/app.css | logica | Assistente Jurídico — 00-core.js  (A LOCOMOTIVA: vem primeiro) Cria o "caixa comum" J que  | — |
| 325 | `client/public/ferramentas/mini-juridico/js/02-tema.js` | `js/98-tema.js` | logica | 15/12: 🌙/☀️ TROCAR COR — escuro (padrão) ou claro. Fica guardado neste aparelho. Só os do | — |
| 326 | `client/public/ferramentas/mini-juridico/js/10-ia.js` | `js/98-ia.js` | logica | Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (chave grátis, AIza | — |
| 327 | `client/public/ferramentas/mini-juridico/js/11-saldo.js` | `js/98-saldo.js` | logica | Assistente Jurídico — 11-saldo.js (05/12) 💳 QUANTO CUSTOU E QUANTO RESTA: toda vez que a  | — |
| 328 | `client/public/ferramentas/mini-juridico/js/12-online.js` | `js/98-online.js` | logica | SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Com a nuvem liga | — |
| 329 | `client/public/ferramentas/mini-juridico/js/12-voz.js` | `js/98-voz.js` | logica | Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 leitura em voz NATURA | — |
| 330 | `client/public/ferramentas/mini-juridico/js/13-nuvem.js` | `js/98-nuvem.js` | logica | SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO LOGIN e o MESMO Sup | — |
| 331 | `client/public/ferramentas/mini-juridico/js/14-entrada.js` | `js/98-entrada.js` | logica | SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abr | — |
| 332 | `client/public/ferramentas/mini-juridico/js/15-importar.js` | `js/98-importar.js` | logica | Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), TXT, MD, RTF, HTML. P | — |
| 333 | `client/public/ferramentas/mini-juridico/js/16-internet.js` | `js/98-internet.js` | logica | Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUALQUER IA (Ollama, Gro | — |
| 334 | `client/public/ferramentas/mini-juridico/js/17-banco.js` | `js/98-banco.js` | logica | SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do Neon Abre por ⚙️ Co | — |
| 335 | `client/public/ferramentas/mini-juridico/js/18-texto.js` | `js/98-texto.js` | logica | Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve (com ##, **negrito** | — |
| 336 | `client/public/ferramentas/mini-juridico/js/19-bd.js` | `js/98-bd.js` | logica | masc, conn, ligado, criarTabelas | — |
| 337 | `client/public/ferramentas/mini-juridico/js/20-processar.js` | `js/98-processar.js` | logica | Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto do processo → escolha | — |
| 338 | `client/public/ferramentas/mini-juridico/js/21-motor.js` | `js/98-motor.js` | logica | SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os textos abaixo viera | — |
| 339 | `client/public/ferramentas/mini-juridico/js/22-drive.js` | `js/98-drive.js` | logica | Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busca arquivos na SUA co | — |
| 340 | `client/public/ferramentas/mini-juridico/js/23-processar-abas.js` | `js/98-processar-abas.js` | logica | Assistente Jurídico — 23-processar-abas.js (17/12-AP) ⚡ PROCESSAR EM ABAS (igual o CodeLen | — |
| 341 | `client/public/ferramentas/mini-juridico/js/25-regras.js` | `js/98-regras.js` | logica | Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, que cresce com o temp | — |
| 342 | `client/public/ferramentas/mini-juridico/js/30-editor.js` | `js/98-editor.js` | logica | Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (folha A4, padrão A | — |
| 343 | `client/public/ferramentas/mini-juridico/js/35-docx.js` | `js/98-docx.js` | logica | Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui no aparelho, sem in | — |
| 344 | `client/public/ferramentas/mini-juridico/js/40-conversa.js` | `js/98-conversa.js` | logica | Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso — por texto ou por  | — |
| 345 | `client/public/ferramentas/mini-juridico/js/42-voz-conversa.js` | `js/98-voz-conversa.js` | logica | ACOES_MOTOR, regrasAcoes, cfgConv, salvarCfg | — |
| 346 | `client/public/ferramentas/mini-juridico/js/45-clientes.js` | `js/98-clientes.js` | logica | Assistente Jurídico — 45-clientes.js  (02/12) 👥 Cadastro de clientes + documentos prontos | — |
| 347 | `client/public/ferramentas/mini-juridico/js/50-documentos.js` | `js/98-documentos.js` | logica | Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelho + 🕐 histórico do  | — |
| 348 | `client/public/ferramentas/mini-juridico/js/52-github.js` | `js/98-github.js` | logica | Assistente Jurídico — 52-github.js  (04/12) ☁️ GITHUB COMO "NUVEM" — sem banco de dados, s | — |
| 349 | `client/public/ferramentas/mini-juridico/js/55-biblioteca.js` | `js/98-biblioteca.js` | logica | Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [CAMPOS]) e 📚 Ementa | — |
| 350 | `client/public/ferramentas/mini-juridico/js/56-restaurar.js` | `js/98-restaurar.js` | logica | SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) Escolha QUALQUER | — |
| 351 | `client/public/ferramentas/mini-juridico/js/60-codigos.js` | `js/98-codigos.js` | logica | Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GUARDA. Para os seus c | — |
| 352 | `client/public/ferramentas/mini-juridico/js/70-ferramentas.js` | `js/98-ferramentas.js` | logica | Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funcionam, cada uma no se | — |
| 353 | `client/public/ferramentas/mini-juridico/js/72-terminal-pc.js` | `js/98-terminal-pc.js` | logica | Assistente Jurídico — 72-terminal-pc.js (15/12) ⌨️ TERMINAL DO COMPUTADOR dentro do ⚡ Proc | — |
| 354 | `client/public/ferramentas/mini-juridico/js/80-config.js` | `js/98-config.js` | logica | Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Groq de reserva), voz,  | — |
| 355 | `client/public/ferramentas/mini-juridico/js/99-app.js` | css/app.css | logica | Assistente Jurídico — 99-app.js  (O ÚLTIMO VAGÃO: vem por último) Monta cada módulo na sua | — |
| 356 | `client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js` | `js/98-conta-neon-embutida.js` | logica | 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer aparelho → e-mail +  | — |
| 357 | `client/public/ferramentas/mini-juridico/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 358 | `client/public/ferramentas/mini-juridico/js/lib/conta-neon.js` | `js/98-conta-neon.js` | logica | ativa, conn, sessao, guardarSessao | — |
| 359 | `client/public/ferramentas/mini-juridico/js/lib/ferr/ai-studio.js` | `js/98-ai-studio.js` | logica | — | — |
| 360 | `client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js` | `js/98-banco-neon-html.js` | logica | vazio, quando, txtHtml, colunas | — |
| 361 | `client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js` | `js/98-calculadora-sentenca-html.js` | logica | setClock, log, avisar, fmtBRL | — |
| 362 | `client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js` | `js/98-colador-html.js` | logica | uid, ler, gravar, nomeLista | — |
| 363 | `client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js` | `js/98-comunicacoes-html.js` | logica | esc, PAI, carregarDados, iso | — |
| 364 | `client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js` | `js/98-conversor-indices-html.js` | logica | num, ano, mesDe, chave | — |
| 365 | `client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js` | `js/98-datajud-html.js` | logica | esc, ler, gravar, mascara | — |
| 366 | `client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js` | `js/98-estudio-historias.js` | logica | buscar, parar, sistema, roteiroModelo | — |
| 367 | `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js` | `js/98-extrator-html.js` | logica | esc, LEITOR, hist, salvarHist | — |
| 368 | `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js` | `js/98-extrator-juridico-html.js` | logica | qsa, esc, copyText, dlBlob | — |
| 369 | `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js` | `js/98-extrator-regras-html.js` | logica | nota, tipoSugerido, deCodigo, deJSON | — |
| 370 | `client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js` | `js/98-gerenciador-chaves-html.js` | logica | aviso, b64, de64, chaveDe | — |
| 371 | `client/public/ferramentas/mini-juridico/js/lib/ferr/leitor-md_html.js` | `js/98-leitor-md-html.js` | logica | ESC, mdHtml, inl, fechar | — |
| 372 | `client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js` | `js/98-limpador-html.js` | logica | esc, fmt, linhasDaPagina, lerPdf | — |
| 373 | `client/public/ferramentas/mini-juridico/js/lib/ferr/meu-chat.js` | `js/98-meu-chat.js` | logica | abrir, req, loja, temFotos | — |
| 374 | `client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js` | `js/98-montador-html.js` | logica | — | — |
| 375 | `client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js` | `js/98-montador-padroes-html.js` | logica | esc, tipo, pedacos, forma | — |
| 376 | `client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js` | `js/98-navegador-sk.js` | logica | comTempo, pareceHtml, lerTexto, tradTexto | — |
| 377 | `client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js` | `js/98-perito-html.js` | logica | EMBUTIDO, esc, latin1, deLatin1 | — |
| 378 | `client/public/ferramentas/mini-juridico/js/lib/ferr/testar-ia_html.js` | `js/98-testar-ia-html.js` | logica | prov, pintarProv, passo, motivo | — |
| 379 | `client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js` | `js/98-token-pdpj-html.js` | logica | ler, gravar, noPC, formatarPem | — |
| 380 | `client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js` | `js/98-transcrever-html.js` | logica | chavesDoApp, lerLocal, gravarLocal, chave | — |
| 381 | `client/public/ferramentas/mini-juridico/js/lib/ferr/um-por-um_html.js` | `js/98-um-por-um-html.js` | logica | abrir, lerZip, importar, ghTok | — |
| 382 | `client/public/ferramentas/mini-juridico/js/lib/nuvem-neon.js` | `js/98-nuvem-neon.js` | logica | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o ende | — |
| 383 | `client/public/ferramentas/mini-juridico/js/lib/playground-replit.js` | `js/98-playground-replit.js` | logica | ESC, App, completo, limparDoc | App.tsx, main.tsx |
| 384 | `client/public/ferramentas/mini-juridico/js/lib/previa-viva.js` | `js/98-previa-viva.js` | logica | AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os ar | — |
| 385 | `client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js` | `js/98-receitas-guardar.js` | logica | 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico | — |
| 386 | `client/public/ferramentas/mini-juridico/js/lib/receitas-leitor.js` | `js/98-receitas-leitor.js` | logica | receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o . | — |
| 387 | `client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js` | `js/98-receitas-prontas.js` | logica | AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro | — |
| 388 | `client/public/ferramentas/mini-juridico/js/lib/reconhecer.js` | `js/98-reconhecer.js` | logica | ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Receb | — |
| 389 | `client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 390 | `client/public/ferramentas/mini-juridico/js/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 391 | `client/public/ferramentas/mini-juridico/js/lib/sk-backup.js` | `js/98-sk-backup.js` | logica | 💾 SK BACKUP + ♻️ RESTAURADOR (17/12) — o mesmo no Jurídico, no Mini SK e onde precisar •  | — |
| 392 | `client/public/ferramentas/mini-juridico/js/nuvem-embutida.js` | `js/98-nuvem-embutida.js` | logica | ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave | — |
| 393 | `client/public/ferramentas/mini-juridico/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 394 | `client/public/ferramentas/mini-juridico/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 395 | `client/public/ferramentas/mini-juridico/netlify/functions/datajud.js` | `js/98-datajud.js` | logica | 📡 Ponte do DataJud (CNJ) — a API pública não deixa ser chamada direto do navegador (CORS) | — |
| 396 | `client/public/plano-b.js` | `js/98-plano-b.js` | logica | 🧩 PLANO B do SK Jurídico (28/10 · 18/12: qualquer chave, ler PDF/Word, Word ABNT, DataJud | plano-b.js |
| 397 | `client/public/sk-porteiro.js` | `js/98-sk-porteiro.js` | logica | anotar, lerT, gravarT, lerO | — |
| 398 | `client/src/hooks/use-mobile.tsx` | `js/98-use-mobile.js` | logica | useIsMobile, onChange | — |
| 399 | `client/src/hooks/use-toast.ts` | `js/98-use-toast.js` | logica | genId, addToRemoveQueue, dispatch, toast | toast |
| 400 | `client/src/lib/chaves.ts` | `js/98-chaves.js` | logica | 🔑 Chave própria: reconhece QUALQUER chave pelo começo dela (prefixo). Se um dia mudarem o | — |
| 401 | `client/src/lib/legal-formatter.ts` | `js/98-legal-formatter.js` | logica | Converts AI-generated plain text (legal documents) to properly formatted HTML following AB | — |
| 402 | `client/src/lib/queryClient.ts` | `js/98-queryclient.js` | logica | resolveUrl, buscar, throwIfResNotOk, apiRequest | — |
| 403 | `client/src/lib/sync-storage.ts` | `js/98-sync-storage.js` | logica | SyncStorage — Persistência local robusta Usa IndexedDB como armazenamento primário e local | — |
| 404 | `client/src/lib/utils.ts` | `js/98-utils.js` | logica | — | — |
| 405 | `client/src/App.tsx` | `js/98-app.js` | tela | ErrorBoundary, PageLoader, Router, App | ferramentas, queryClient.ts, toaster, tooltip |
| 406 | `client/src/main.tsx` | css/app.css | logica | — | App.tsx |
| 407 | `drizzle.config.ts` | `js/98-drizzle-config.js` | logica | Cria as tabelas no seu banco (Neon ou Supabase): coloque o endereço em DATABASE_URL e rode | — |
| 408 | `electron/antigo-preload.js` | `js/98-antigo-preload.js` | logica | SK Jurídico — Preload Electron Expõe APIs seguras para o renderer via contextBridge | — |
| 409 | `electron/main-antigo-1.7.0.js` | `js/98-main-antigo-1-7-0.js` | logica | SK Jurídico IA — Electron Main Process Versão: 1.7.0 Inicia o backend Express e abre a jan | — |
| 410 | `electron/voz.cjs` | `js/98-voz.js` | logica | 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python).  | — |
| 411 | `electron/main.cjs` | css/app.css | logica | ⚖️ SK Jurídico 1.7 para PC (.exe) — o programa liga o MOTOR (servidor) SOZINHO, por dentro | voz.cjs |
| 412 | `ferramentas/permissoes-android.cjs` | `js/98-permissoes-android.js` | logica | 🔓 Coloca o KIT COMPLETO de autorizações no APK (o GitHub roda isto antes de montar). Fica | — |
| 413 | `ferramentas/voltar-android.cjs` | `js/98-voltar-android.js` | logica | ⬅ Botão VOLTAR do celular dentro do APK: volta a página DENTRO do app (como no navegador). | — |
| 414 | `iniciar.mjs` | `js/98-iniciar.js` | logica | ⚖️ npm run dev — liga o SK Jurídico inteiro com UM comando: o SERVIDOR (8080) e a TELA (51 | — |
| 415 | `shared/modelos-ia.ts` | `js/98-modelos-ia.js` | logica | 🤖 Nomes dos modelos de IA num lugar só (15/11). Quando o Google ou a Anthropic mudarem os | — |
| 416 | `vite.config.ts` | `js/98-vite-config.js` | logica | ⚖️ SK Jurídico 1.7.1 (versão simplificada) — a TELA. npm run tela   → abre em http://local | — |
| 417 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapa-rotas.js` | `js/98-mapa-rotas.js` | servidor | Ferramenta do Caça-Bug 2.30 (16/12) | — |
| 418 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-projetos.js` | `js/98-raiox-projetos.js` | servidor | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X  | importar, toolbar, chat |
| 419 | `client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html` | `js/98-mapa-rotas.js` | servidor | Mapa de Rotas — 🧭 Mapa de Rotas🌙 | jszip.min.js |
| 420 | `client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js` | `js/98-mapa-rotas-html.js` | servidor | pintaTema, limparSegredos, juntar, mostrarArqs | — |
| 421 | `server/app.ts` | css/app.css | servidor | — | index.js, logger.js, local-config.js, storage.js |
| 422 | `server/cacador-erros.ts` | `js/98-cacador-erros.js` | servidor | 🐞 Caçador de erros — lado do SERVIDOR (só observa; não muda o funcionamento) - guarda os  | — |
| 423 | `server/file-storage.ts` | `js/98-file-storage.js` | servidor | SK Jurídico — FileStorage: armazenamento local em arquivo JSON Ativado automaticamente qua | storage.js, db.ts, local-config.js |
| 424 | `server/gemini-ponte.ts` | `js/98-gemini-ponte.js` | servidor | Ponte do Gemini — chave nova "AQ." (e a antiga "AIza"). O Google trocou o formato das chav | modelos-ia.ts |
| 425 | `server/gemini-reserva.ts` | `js/98-gemini-reserva.js` | servidor | 🛟 Reserva do Gemini (15/11): se o Google tirar um modelo do ar (erro 404 / NOT_FOUND), te | modelos-ia.ts |
| 426 | `server/lib/logger.ts` | `js/98-logger.js` | servidor | — | — |
| 427 | `server/index.ts` | `js/98-server.js` | servidor | — | app.ts, logger.ts |
| 428 | `server/local-config.ts` | `js/98-local-config.js` | servidor | detectKeyProvider, readLocalConfig, writeLocalConfig, getLocalConfig | — |
| 429 | `server/middleware/jwt-auth.ts` | `js/98-jwt-auth.js` | servidor | getJwtSecret, signToken, verifyToken, extractToken | — |
| 430 | `server/routes/ai.ts` | `js/98-ai.js` | servidor | GoogleGenAI, sanitizeKey, autoDetectProvider, truncateChatHistory | modelos-ia.ts, gemini-reserva.ts, storage.js, local-config.js |
| 431 | `server/routes/assinatura.ts` | `js/98-assinatura.js` | servidor | Assinatura Digital — BirdID + VIDaaS + A1/A3 (ITI) BirdID é uma plataforma de certificado  | storage.js, db.ts |
| 432 | `server/routes/auth-jwt.ts` | `js/98-auth-jwt.js` | servidor | Auth JWT — Autenticação multi-usuário com JWT POST /api/auth/escritorio/registro — Cria es | storage.js, db.ts, jwt-auth.js |
| 433 | `server/routes/colaborativo.ts` | `js/98-colaborativo.js` | servidor | SK Jurídico v1.6.0 — Modo Colaborativo (SSE + REST) Permite que múltiplos advogados editem | — |
| 434 | `server/routes/compat.ts` | `js/98-compat.js` | servidor | 🔧 compat.ts — rotas que a TELA do 1.7 chama e que o servidor do 1.7 não tinha (achadas pe | storage.js, db.ts |
| 435 | `server/routes/crud.ts` | `js/98-crud.js` | servidor | — | storage.js, db.ts |
| 436 | `server/routes/drive-sync.ts` | `js/98-drive-sync.js` | servidor | Google Drive Sync — Sincronização completa de documentos POST /api/drive/upload            | storage.js, db.ts |
| 437 | `server/routes/extra.ts` | `js/98-extra.js` | servidor | Extra routes migrated from ZIP2/routes.ts Covers: JWT, DataJud queries, Corporativo, PDPJ, | modelos-ia.ts, gemini-reserva.ts, storage.js, db.ts |
| 438 | `server/routes/health.ts` | `js/98-health.js` | servidor | — | — |
| 439 | `server/routes/index.ts` | `js/98-routes.js` | servidor | — | health.js, status.js, ai.js, upload.js |
| 440 | `server/routes/integracoes.ts` | `js/98-integracoes.js` | servidor | Integrações com sistemas jurídicos externos: e-SAJ, PROJUDI, SEEU, Eproc, PJud, PDPJ, CNJ  | storage.js, local-config.js |
| 441 | `server/routes/jurisprudencia.ts` | `js/98-jurisprudencia.js` | servidor | — | modelos-ia.ts, gemini-reserva.ts, storage.js |
| 442 | `server/routes/ollama.ts` | `js/98-ollama.js` | servidor | 🦙 Ollama — IA grátis rodando no PRÓPRIO computador (ou no Termux do celular). O servidor  | — |
| 443 | `server/routes/pje.ts` | `js/98-pje.js` | servidor | PJe — Processo Judicial Eletrônico Consulta de processos via API pública e WebService SOAP | storage.js |
| 444 | `server/routes/prazos.ts` | `js/98-prazos.js` | servidor | Prazos processuais + Push Notifications FCM GET    /api/prazos              — Lista prazos | storage.js, db.ts |
| 445 | `server/routes/settings.ts` | `js/98-settings.js` | servidor | sanitizeKey, flushBlock, isSensitive, maskValue | storage.js, local-config.js |
| 446 | `server/routes/status.ts` | `js/98-status.js` | servidor | Status e Health Check Estendido GET /api/status           — Status completo de todos os se | storage.js, db.ts |
| 447 | `server/routes/upload.ts` | `js/98-upload.js` | servidor | cleanHtml, extractRtf, extractOdt, extractEpub | storage.js |
| 448 | `server/storage.ts` | `js/98-storage.js` | servidor | reconnectDb, DatabaseStorage, uid, MemoryStorage | db.ts, local-config.js, file-storage.js |
| 449 | `client/404.html` | `js/98-404.js` | tela | SK Jurídico — Assistente IA | sk-porteiro.js, plano-b.js, cacador-erros.js, manifest.json |
| 450 | `client/index.html` | `js/98-client.js` | tela | SK Jurídico — Assistente IA | sk-porteiro.js, plano-b.js, cacador-erros.js, manifest.json |
| 451 | `client/public/ferramentas/calculadora-sentenca.html` | `js/98-calculadora-sentenca.js` | tela | Calculadora da Sentença — Memória de cálculo | — |
| 452 | `client/public/ferramentas/colador.html` | `js/98-colador.js` | tela | Colador de Links — 🔗 Colador de Links | manifest.json |
| 453 | `client/public/ferramentas/colecionador.html` | `js/98-colecionador.js` | tela | Colecionador de Comandos | — |
| 454 | `client/public/ferramentas/comparador.html` | `js/98-comparador.js` | tela | Comparador de Versões — ⚖️ Comparador de Versões | — |
| 455 | `client/public/ferramentas/juntador.html` | `js/98-juntador.js` | tela | Juntador de Arquivos — 🧩 Juntador de Arquivos | — |
| 456 | `client/public/ferramentas/laboratorio.html` | `js/98-laboratorio.js` | tela | Laboratório HTML — Advocacia Previdenciária | — |
| 457 | `client/public/ferramentas/meu-chat/css/app.css` | css/app.css | estilo | 23/11: SEM "ESTICAR IGUAL CHICLETE" — o Android estica a tela quando passa da ponta (e às  | — |
| 458 | `client/public/ferramentas/meu-chat/index.html` | `js/98-meu-chat.js` | tela | Meu Chat | manifest.json, icon-192.png, app.css, 00-base.js |
| 459 | `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | jszip.min.js, segredos.js, pc-extras.js, pc-acoes.js |
| 460 | `client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html` | `js/98-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 461 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | jszip.min.js, segredos.js, pc-extras.js, pc-acoes.js |
| 462 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/css/app.css` | css/app.css | estilo | 23/11: SEM "ESTICAR IGUAL CHICLETE" — o Android estica a tela quando passa da ponta (e às  | — |
| 463 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/index.html` | `js/98-meu-chat.js` | tela | Meu Chat | manifest.json, icon-192.png, app.css, 00-base.js |
| 464 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/css/app.css` | css/app.css | estilo | Caça-Bug — aparência. Cores do Mini SK (escuro), letras legíveis no celular | — |
| 465 | `client/public/ferramentas/mini-juridico/ferramentas/cacabug/index.html` | `js/98-cacabug.js` | tela | Caça-Bug | manifest.json, icon-192.png, app.css, 00-core.js |
| 466 | `client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html` | `js/98-calculadora-sentenca.js` | tela | Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de  | — |
| 467 | `client/public/ferramentas/mini-juridico/ferramentas/colador.html` | `js/98-colador.js` | tela | Colador de Links — 🔗 Colador de Links | manifest.json |
| 468 | `client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html` | `js/98-comunicacoes.js` | tela | Comunicações Processuais — ⚖️ Comunicações Processuais | — |
| 469 | `client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html` | `js/98-conversor-indices.js` | tela | Conversor de Índices — Conversor de índices | — |
| 470 | `client/public/ferramentas/mini-juridico/ferramentas/datajud.html` | `js/98-datajud.js` | tela | Processos e Jurisprudência (CNJ) — Processos e jurisprudência | — |
| 471 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/css/estilo.css` | css/app.css | estilo | — | — |
| 472 | `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html` | `js/98-estudio-historias.js` | tela | Estúdio de Histórias | manifest.json, icone.svg, estilo.css, 00-base.js |
| 473 | `client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html` | `js/98-extrator-juridico.js` | tela | Extrator Jurídico — Maikon Caldeira OAB/MG 183712 | — |
| 474 | `client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html` | `js/98-extrator-regras.js` | tela | Extrator de Regras — 🧩 Extrator de Regras | jszip.min.js |
| 475 | `client/public/ferramentas/mini-juridico/ferramentas/extrator.html` | `js/98-extrator.js` | tela | Extrator de Sites — 🛠️ Extrator de Sites | — |
| 476 | `client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html` | `js/98-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 477 | `client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html` | `js/98-leitor-md.js` | tela | Leitor MD | jszip.min.js |
| 478 | `client/public/ferramentas/mini-juridico/ferramentas/limpador.html` | `js/98-limpador.js` | tela | Limpador de Processos — Limpador de Processos | — |
| 479 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/css/app.css` | css/app.css | estilo | 23/11: SEM "ESTICAR IGUAL CHICLETE" — o Android estica a tela quando passa da ponta (e às  | — |
| 480 | `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/index.html` | `js/98-meu-chat.js` | tela | Meu Chat | manifest.json, icon-192.png, app.css, 00-base.js |
| 481 | `client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html` | `js/98-montador-padroes.js` | tela | Montador de Padrões — 🧩 Montador de Padrões | — |
| 482 | `client/public/ferramentas/mini-juridico/ferramentas/montador.html` | `js/98-montador.js` | tela | Montador Universal — 🧩 Montador Universal | — |
| 483 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 484 | `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html` | `js/98-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 485 | `client/public/ferramentas/mini-juridico/ferramentas/perito.html` | `js/98-perito.js` | tela | Perito de Metadados — Perito de Metadados | — |
| 486 | `client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html` | `js/98-testar-ia.js` | tela | Testar chave de IA — 🔌 Testar chave de IA | — |
| 487 | `client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html` | `js/98-token-pdpj.js` | tela | Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM | — |
| 488 | `client/public/ferramentas/mini-juridico/ferramentas/transcrever.html` | `js/98-transcrever.js` | tela | Transcrever Áudio — 🎙 Transcrever Áudio | — |
| 489 | `client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html` | `js/98-um-por-um.js` | tela | SK Um por Um | , main.jsx |
| 490 | `client/public/ferramentas/mini-juridico/css/app.css` | css/app.css | estilo | 23/11: SEM "ESTICAR IGUAL CHICLETE" — o Android estica a tela quando passa da ponta (e às  | — |
| 491 | `client/public/ferramentas/mini-juridico/index.html` | `js/98-mini-juridico.js` | tela | SK Jurídico HTML | manifest.json, icon-192.png, app.css, jszip.min.js |
| 492 | `client/public/ferramentas/montador-universal.html` | `js/98-montador-universal.js` | tela | Montador Universal — 🧩 Montador Universal | — |
| 493 | `client/public/ferramentas/organizador.html` | `js/98-organizador.js` | tela | Organizador de Documentos — 📑 Organizador de Documentos | — |
| 494 | `client/public/ferramentas/verificador-citacoes.html` | `js/98-verificador-citacoes.js` | tela | Verificador de Citações | — |
| 495 | `client/public/ollama.html` | `js/98-ollama.js` | tela | 🦙 Ollama — SK Jurídico — 🦙 Ollama — IA grátis no seu aparelho | plano-b.js |
| 496 | `client/src/components/chave-ajuda.tsx` | `js/98-chave-ajuda.js` | tela | ChaveAjuda, escolher, ver | chaves |
| 497 | `client/src/components/ollama-card.tsx` | `js/98-ollama-card.js` | tela | 🦙 Ollama — IA grátis no próprio computador (ou no Termux do celular), sem chave e sem int | button, card, use-toast |
| 498 | `client/src/components/pwa-install.tsx` | `js/98-pwa-install.js` | tela | PwaInstallBanner, handler, handleInstall, handleDismiss | button |
| 499 | `client/src/components/theme-provider.tsx` | `js/98-theme-provider.js` | tela | ThemeProvider, toggleTheme, useTheme | — |
| 500 | `client/src/components/theme-toggle.tsx` | `js/98-theme-toggle.js` | tela | ThemeToggle | button, theme-provider |
| 501 | `client/src/components/tiptap-editor.tsx` | `js/98-tiptap-editor.js` | tela | parseExtraStyles, TipTapEditor | utils, button, toggle, dropdown-menu |
| 502 | `client/src/components/ui/accordion.tsx` | `js/98-accordion.js` | tela | — | utils |
| 503 | `client/src/components/ui/alert-dialog.tsx` | `js/98-alert-dialog.js` | tela | AlertDialogHeader, AlertDialogFooter | utils, button |
| 504 | `client/src/components/ui/alert.tsx` | `js/98-alert.js` | tela | — | utils |
| 505 | `client/src/components/ui/aspect-ratio.tsx` | `js/98-aspect-ratio.js` | tela | — | — |
| 506 | `client/src/components/ui/avatar.tsx` | `js/98-avatar.js` | tela | — | utils |
| 507 | `client/src/components/ui/badge.tsx` | `js/98-badge.js` | tela | Badge | utils |
| 508 | `client/src/components/ui/breadcrumb.tsx` | `js/98-breadcrumb.js` | tela | BreadcrumbSeparator, BreadcrumbEllipsis | utils |
| 509 | `client/src/components/ui/button-group.tsx` | `js/98-button-group.js` | tela | ButtonGroup, ButtonGroupText, ButtonGroupSeparator | utils, separator |
| 510 | `client/src/components/ui/button.tsx` | `js/98-button.js` | tela | — | utils |
| 511 | `client/src/components/ui/calendar.tsx` | `js/98-calendar.js` | tela | Calendar, CalendarDayButton | utils, button |
| 512 | `client/src/components/ui/card.tsx` | `js/98-card.js` | tela | — | utils |
| 513 | `client/src/components/ui/carousel.tsx` | `js/98-carousel.js` | tela | useCarousel | utils, button |
| 514 | `client/src/components/ui/chart.tsx` | `js/98-chart.js` | tela | useChart, ChartStyle, getPayloadConfigFromPayload | utils |
| 515 | `client/src/components/ui/checkbox.tsx` | `js/98-checkbox.js` | tela | — | utils |
| 516 | `client/src/components/ui/collapsible.tsx` | `js/98-collapsible.js` | tela | — | — |
| 517 | `client/src/components/ui/command.tsx` | `js/98-command.js` | tela | CommandDialog, CommandShortcut | utils, dialog |
| 518 | `client/src/components/ui/context-menu.tsx` | `js/98-context-menu.js` | tela | ContextMenuShortcut | utils |
| 519 | `client/src/components/ui/dialog.tsx` | `js/98-dialog.js` | tela | DialogHeader, DialogFooter | utils |
| 520 | `client/src/components/ui/drawer.tsx` | `js/98-drawer.js` | tela | Drawer, DrawerHeader, DrawerFooter | utils |
| 521 | `client/src/components/ui/dropdown-menu.tsx` | `js/98-dropdown-menu.js` | tela | DropdownMenuShortcut | utils |
| 522 | `client/src/components/ui/empty.tsx` | `js/98-empty.js` | tela | Empty, EmptyHeader, EmptyMedia, EmptyTitle | utils |
| 523 | `client/src/components/ui/field.tsx` | `js/98-field.js` | tela | FieldSet, FieldLegend, FieldGroup, Field | utils, label, separator |
| 524 | `client/src/components/ui/form.tsx` | `js/98-form.js` | tela | useFormField | utils, label |
| 525 | `client/src/components/ui/hover-card.tsx` | `js/98-hover-card.js` | tela | — | utils |
| 526 | `client/src/components/ui/input-group.tsx` | `js/98-input-group.js` | tela | InputGroup, InputGroupAddon, InputGroupButton, InputGroupText | utils, button, input, textarea |
| 527 | `client/src/components/ui/input-otp.tsx` | `js/98-input-otp.js` | tela | — | utils |
| 528 | `client/src/components/ui/input.tsx` | `js/98-input.js` | tela | — | utils |
| 529 | `client/src/components/ui/item.tsx` | `js/98-item.js` | tela | ItemGroup, ItemSeparator, Item, ItemMedia | utils, separator |
| 530 | `client/src/components/ui/kbd.tsx` | `js/98-kbd.js` | tela | Kbd, KbdGroup | utils |
| 531 | `client/src/components/ui/label.tsx` | `js/98-label.js` | tela | — | utils |
| 532 | `client/src/components/ui/menubar.tsx` | `js/98-menubar.js` | tela | MenubarMenu, MenubarGroup, MenubarPortal, MenubarRadioGroup | utils |
| 533 | `client/src/components/ui/navigation-menu.tsx` | `js/98-navigation-menu.js` | tela | — | utils |
| 534 | `client/src/components/ui/pagination.tsx` | `js/98-pagination.js` | tela | Pagination, PaginationLink, PaginationPrevious, PaginationNext | utils, button |
| 535 | `client/src/components/ui/popover.tsx` | `js/98-popover.js` | tela | — | utils |
| 536 | `client/src/components/ui/progress.tsx` | `js/98-progress.js` | tela | — | utils |
| 537 | `client/src/components/ui/radio-group.tsx` | `js/98-radio-group.js` | tela | — | utils |
| 538 | `client/src/components/ui/resizable.tsx` | `js/98-resizable.js` | tela | ResizablePanelGroup, ResizableHandle | utils |
| 539 | `client/src/components/ui/scroll-area.tsx` | `js/98-scroll-area.js` | tela | — | utils |
| 540 | `client/src/components/ui/select.tsx` | `js/98-select.js` | tela | — | utils |
| 541 | `client/src/components/ui/separator.tsx` | `js/98-separator.js` | tela | — | utils |
| 542 | `client/src/components/ui/sheet.tsx` | `js/98-sheet.js` | tela | SheetHeader, SheetFooter | utils |
| 543 | `client/src/components/ui/sidebar.tsx` | `js/98-sidebar.js` | tela | useSidebar, SidebarProvider, handleKeyDown, Sidebar | use-mobile, utils, button, input |
| 544 | `client/src/components/ui/skeleton.tsx` | `js/98-skeleton.js` | tela | Skeleton | utils |
| 545 | `client/src/components/ui/slider.tsx` | `js/98-slider.js` | tela | — | utils |
| 546 | `client/src/components/ui/sonner.tsx` | `js/98-sonner.js` | tela | Toaster | — |
| 547 | `client/src/components/ui/spinner.tsx` | `js/98-spinner.js` | tela | Spinner | utils |
| 548 | `client/src/components/ui/switch.tsx` | `js/98-switch.js` | tela | — | utils |
| 549 | `client/src/components/ui/table.tsx` | `js/98-table.js` | tela | — | utils |
| 550 | `client/src/components/ui/tabs.tsx` | `js/98-tabs.js` | tela | — | utils |
| 551 | `client/src/components/ui/textarea.tsx` | `js/98-textarea.js` | tela | — | utils |
| 552 | `client/src/components/ui/toast.tsx` | `js/98-toast.js` | tela | — | utils |
| 553 | `client/src/components/ui/toaster.tsx` | `js/98-toaster.js` | tela | Toaster | use-toast, toast |
| 554 | `client/src/components/ui/toggle-group.tsx` | `js/98-toggle-group.js` | tela | — | utils, toggle |
| 555 | `client/src/components/ui/toggle.tsx` | `js/98-toggle.js` | tela | — | utils |
| 556 | `client/src/components/ui/tooltip.tsx` | `js/98-tooltip.js` | tela | — | utils |
| 557 | `client/src/pages/admin.tsx` | `js/98-admin.js` | tela | AdminPage, loadAll, loadEnv, handleSetEnv | button, input, label, badge |
| 558 | `client/src/pages/assinatura.tsx` | `js/98-assinatura.js` | tela | AssinaturaPage, handleGerarHash, handleAutorizarBirdId, handleAssinarBirdId | button, input, label, card |
| 559 | `client/src/pages/auditoria-financeira.tsx` | `js/98-auditoria-financeira.js` | tela | AuditoriaFinanceira | button |
| 560 | `client/src/pages/codigo.tsx` | `js/98-codigo.js` | tela | detectProvider, CodeBlock, doCopy, RenderText | button, textarea, input, label |
| 561 | `client/src/pages/colaborativo.tsx` | `js/98-colaborativo.js` | tela | SK Jurídico v1.6.0 — Modo Colaborativo Múltiplos advogados editam o mesmo documento em tem | button, input, badge, card |
| 562 | `client/src/pages/comparador-juridico.tsx` | `js/98-comparador-juridico.js` | tela | ComparadorJuridico | button |
| 563 | `client/src/pages/comunicacoes-cnj.tsx` | `js/98-comunicacoes-cnj.js` | tela | parseItem, ComunicacoesCnj, buscar, toggleExpand | button, input, card, badge |
| 564 | `client/src/pages/configuracoes.tsx` | `js/98-configuracoes.js` | tela | Configuracoes, toggleShow, setField, handleSave | button, input, label, badge |
| 565 | `client/src/pages/consulta-corporativo.tsx` | `js/98-consulta-corporativo.js` | tela | ConsultaCorporativo, formatCpf, searchAdvogado, searchMagistrados | button, input, card, select |
| 566 | `client/src/pages/consulta-pdpj.tsx` | `js/98-consulta-pdpj.js` | tela | ConsultaPdpj, formatCpf, baseBody, testConnection | button, input, card, badge |
| 567 | `client/src/pages/consulta-processual.tsx` | `js/98-consulta-processual.js` | tela | formatDate, formatDateShort, formatProcessoNumber, ConsultaProcessual | button, input, card, select |
| 568 | `client/src/pages/ementas.tsx` | `js/98-ementas.js` | tela | Ementas, openNew, openEdit, handleSubmit | button, input, textarea, label |
| 569 | `client/src/pages/escritorio.tsx` | `js/98-escritorio.js` | tela | EscritorioPage, authHeaders, checkAuth, loadPerfil | button, input, label, card |
| 570 | `client/src/pages/ferramentas.tsx` | `js/98-ferramentas.js` | tela | base, Topo, FerramentasLista, FerramentaAberta | button |
| 571 | `client/src/pages/filtrador.tsx` | `js/98-filtrador.js` | tela | saveLS, loadLS, cleanMarkdownNoise, splitParagraphs | button, textarea, input, label |
| 572 | `client/src/pages/historico.tsx` | `js/98-historico.js` | tela | Historico, formatDate | button, input, badge, card |
| 573 | `client/src/pages/jurisprudencia.tsx` | `js/98-jurisprudencia.js` | tela | Jurisprudencia, updateFormat, handler, resetPromptTplForm | tiptap-editor, button, input, textarea |
| 574 | `client/src/pages/legal-assistant.tsx` | `js/98-legal-assistant.js` | tela | LegalAssistant, updateFormat, handler, iniciarDitado | chave-ajuda, chaves, tiptap-editor, button |
| 575 | `client/src/pages/login.tsx` | `js/98-login.js` | tela | LoginPage, handleSubmit | card, button, input, use-toast |
| 576 | `client/src/pages/not-found.tsx` | `js/98-not-found.js` | tela | NotFound | card, button |
| 577 | `client/src/pages/painel-processos.tsx` | `js/98-painel-processos.js` | tela | formatProcessoNumber, formatDate, formatDateTime, detectTribunal | button, input, card, badge |
| 578 | `client/src/pages/pje.tsx` | `js/98-pje.js` | tela | PjePage, handleBuscarNumero, handleBuscarPartes, handleCarregarMovimentos | button, input, label, card |
| 579 | `client/src/pages/playground.tsx` | `js/98-playground.js` | tela | lerLocais, gravarLocais, ehLocal, App | button, tabs, input, use-toast |
| 580 | `client/src/pages/prazos.tsx` | `js/98-prazos.js` | tela | diasRestantes, formatDate, PrazosPage, load | button, input, label, card |
| 581 | `client/src/pages/previdenciario.tsx` | `js/98-previdenciario.js` | tela | naturezaLabel, naturezaBadge, parseValorBR, fmtBR | use-toast, button, badge, theme-toggle |
| 582 | `client/src/pages/robo-djen.tsx` | `js/98-robo-djen.js` | tela | RoboDjenPage, gerarToken, copiarToken, buscarOAB | button, input, card, badge |
| 583 | `client/src/pages/status.tsx` | `js/98-status.js` | tela | StatusBadge, ConfigBadge, StatusPage, load | button, card, badge |
| 584 | `client/src/pages/templates-juridicos.tsx` | `js/98-templates-juridicos.js` | tela | TemplatesJuridicosPage, selecionarTemplate, copiarTemplate, usarNoEditor | button, input, badge, card |
| 585 | `client/src/pages/token-generator.tsx` | `js/98-token-generator.js` | tela | TokenGenerator, formatCpf, generateToken, copyToClipboard | button, input, card, badge |
| 586 | `client/src/pages/tramitacao.tsx` | `js/98-tramitacao.js` | tela | fmt, fmtPhone, TramitacaoPage, handleTestConnection | button, input, card, badge |
| 587 | `index.html` | `js/98-inicio.js` | tela | SK-Juridico-1-7-6-18-12-I — SK-Juridico-1-7-6-18-12-I | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |
| 588 | `client/src/index.css` | css/app.css | estilo | — | — |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "SK Jurídico — Assistente IA" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-schema.js` (era `shared/schema.ts`, 254 linhas)

```text
Crie js/10-schema.js. Ele é uma parte de dados do app.
O original usava as bibliotecas drizzle-orm, drizzle-zod, zod: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-db.js` (era `shared/db.ts`, 19 linhas)

```text
Crie js/15-db.js. Ele é uma parte de dados do app.
Ele usa o que já foi criado em: js/10-schema.js (pelo APP).
O original usava as bibliotecas drizzle-orm, pg: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-build-server.js` (era `build-server.mjs`, 132 linhas)

```text
Crie js/20-build-server.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: buildAll.
O original usava as bibliotecas node:module, node:path, node:url, esbuild, esbuild-plugin-pino, node:fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-capacitor-config.js` (era `capacitor.config.ts`, 89 linhas)

```text
Crie js/25-capacitor-config.js. Ele é uma parte de logica do app.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-cacador-erros.js` (era `client/public/cacador-erros.js`, 142 linhas)

```text
Crie js/30-cacador-erros.js. Ele faz: 🐞 CAÇADOR DE ERROS — só observa, não muda nada no Jurídico. Anota sozinho: - erros da página (vermelhos do console, falhas no código) - chamadas ao servidor que deram errado (/api…): o endereço, o código.
No app original ele tinha estas funções/partes: esconder, texto, anotar, explicar, buscarServidor, css, atualizarBotao, relatorio, esc, desenhar, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-base.js` (era `client/public/ferramentas/meu-chat/js/00-base.js`, 43 linhas)

```text
Crie js/35-base.js. Ele faz: Meu Chat — 00-base.js: peças comuns (MC).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-banco.js` (era `client/public/ferramentas/meu-chat/js/10-banco.js`, 26 linhas)

```text
Crie js/40-banco.js. Ele faz: Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fechar).
No app original ele tinha estas funções/partes: abrir, req, loja.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-online.js` (era `client/public/ferramentas/meu-chat/js/11-online.js`, 156 linhas)

```text
Crie js/45-online.js. Ele faz: Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho guardava uma CÓPIA de todas as conversas (o app crescia e a nuvem gastava baixando tudo). AGORA, com a conta do Supabase ligada: • a lista de conversas vem da nuvem só com o NOME (leve);.
No app original ele tinha estas funções/partes: temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-nuvem.js` (era `client/public/ferramentas/meu-chat/js/12-nuvem.js`, 440 linhas)

```text
Crie js/50-nuvem.js. Ele faz: Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM internet: tudo fica no aparelho (IndexedDB). - Com a nuvem ligada, ele COPIA para o Supabase e traz de volta em qualquer aparelho (celular, PC, outro celular) entrando com o mesmo e-mail e senha.
No app original ele tinha estas funções/partes: temEmb, secreta, cfg, salvarConfig, sessao, ehNeon, neonConn, logado, ligada, auth, traduzir, guardarSessao, token, tabDe, tipoDe, tituloDe, modoTabelas, restTabelas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-aovivo.js` (era `client/public/ferramentas/meu-chat/js/13-aovivo.js`, 50 linhas)

```text
Crie js/55-aovivo.js. Ele faz: Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no outro NA HORA (igual à Replit / WhatsApp), sem recarregar. Usa o "Realtime" do Supabase: o app fica com um fio ligado na nuvem e ela avisa quando algo muda. Não baixa nada a mais e não guarda nada no aparelho.
No app original ele tinha estas funções/partes: pode, mandar, ligar, chegou, parar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-entrada.js` (era `client/public/ferramentas/meu-chat/js/14-entrada.js`, 108 linhas)

```text
Crie js/60-entrada.js. Ele faz: Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu Chat em qualquer lugar (celular, PC, PWA, APK) → e-mail + senha → as conversas, a memória, os códigos guardados E as chaves de IA aparecem. Ninguém cola endereço. 19/11: aparece sempre que você ainda não entrou (sem precisar embutir): na 1ª vez, ⚙ cola a URL e a chave anon do Supabase ali mesmo e 📋 copia o comando que cria a tabela.
No app original ele tinha estas funções/partes: conferirEmail, dentro, dentroDeOutroApp, precisa, mostrar, msg, recuperacao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-ver-nuvem.js` (era `client/public/ferramentas/meu-chat/js/16-ver-nuvem.js`, 76 linhas)

```text
Crie js/65-ver-nuvem.js. Ele faz: Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está guardado no Supabase, sem ir no site: • o esquema (as colunas da tabela mc_itens); • quantas coisas tem de cada tipo (conversa, código, memória, configurações, cofre, jurídico);.
No app original ele tinha estas funções/partes: nomeTipo, data, abrir, resumo, linhas, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-provedores.js` (era `client/public/ferramentas/meu-chat/js/20-provedores.js`, 290 linhas)

```text
Crie js/70-provedores.js. Ele faz: Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Claude). - Várias chaves; quando uma acaba (limite/cota), passa sozinho para a próxima ("revezar"). - Busca a lista de modelos de verdade na hora de testar a chave (nada de nome velho chumbado). - As chaves ficam SÓ neste aparelho.
No app original ele tinha estas funções/partes: detectar, procurarOllama, chaves, salvarChaves, pontoGemini, listarModelos, pontoLivre, geracao, modeloDe, modelosMonica, testarChave, erroLegivel, buscarIA, corsAviso, ehLimite, cabAnthropic, lerSSE, estimar.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-memoria.js` (era `client/public/ferramentas/meu-chat/js/30-memoria.js`, 77 linhas)

```text
Crie js/75-memoria.js. Ele faz: Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha o que for importante escrevendo [[lembrar: …]] no fim da resposta (o app tira isso do texto, guarda e mostra "🧠 guardei"). [[esquecer: …]] apaga.
No app original ele tinha estas funções/partes: texto, salvar, lembrar, esquecer, aplicarMarcas, guiaParaPergunta, tamanhoTexto, sistema, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-contextos.js` (era `client/public/ferramentas/meu-chat/js/33-contextos.js`, 178 linhas)

```text
Crie js/80-contextos.js. Ele faz: Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. Diferente da 🧠 memória (que vale para sempre e vai em tudo): um contexto é o resumo de um assunto ou de uma conversa (por exemplo, o que você vinha fazendo com o Claude), para a IA não começar do zero. Ligado = vai junto em toda conversa. Desligado = fica guardado, sem gastar.
No app original ele tinha estas funções/partes: lista, gravar, semear, esconder, tokens, ligados, texto, pintarChip, pintar, novo, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-guia.js` (era `client/public/ferramentas/meu-chat/js/34-guia.js`, 39 linhas)

```text
Crie js/85-guia.js. Ele faz: 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a passo. 🔊 lê em voz alta (voz Francisco ou a do aparelho) · 🤖 Perguntar: o chat explica aquele app.
No app original ele tinha estas funções/partes: textoDe, pintar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-jeito.js` (era `client/public/ferramentas/meu-chat/js/35-jeito.js`, 56 linhas)

```text
Crie js/90-jeito.js. Ele faz: Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troca de IA: um jeito de conversar que vale para TODAS (parceiro, calmo, honesto) e, se quiser, um jeito só de uma (ex.: o Perplexity como pesquisador jurídico que sempre traz as fontes). Tudo editável em ⚙️ → 🎭 Jeito de cada IA.
No app original ele tinha estas funções/partes: geral, deUma, texto, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-gasto.js` (era `client/public/ferramentas/meu-chat/js/36-gasto.js`, 107 linhas)

```text
Crie js/91-gasto.js. Ele faz: Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resposta aparece quantos "tokens" foram e quanto custou, e o painel 💰 mostra o gasto de hoje, da semana e do mês, por IA. - "Entrada" = tudo que vai junto na pergunta: regras, memória, guia, contextos e o HISTÓRICO da conversa.
No app original ele tinha estas funções/partes: tabela, dolar, geminiPago, preco, custo, mil, reais, texto, dia, registrar, somar, pintar, linhaT, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-arquivos.js` (era `client/public/ferramentas/meu-chat/js/37-arquivos.js`, 100 linhas)

```text
Crie js/92-arquivos.js. Ele faz: Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer texto com os acentos certos: tenta UTF-8 e, se não for, Windows-1252/Latin-1 (era o "negócio de UTF-8" que fazia outros sites não lerem o arquivo). - 📦 Projeto .zip: abre AQUI DENTRO, mostra a árvore, deixa ver cada arquivo e você marca.
No app original ele tinha estas funções/partes: lerTexto, textoDoArquivo, tokens, mil, item, abrirZip, abrirRepo, api, raw, janela, conta, pintar.
Ele chamava estes endereços: https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-limpo.js` (era `client/public/ferramentas/meu-chat/js/37-limpo.js`, 67 linhas)

```text
Crie js/93-limpo.js. Ele faz: Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app colava sozinho na mensagem (regras, jeito, data, memória, guia, contextos e o resumo automático que gastava uma chamada a mais). Ligado = vai só o que VOCÊ escreveu em ⚙️ → Instruções, a conversa e o que você pediu (internet, anexo).
No app original ele tinha estas funções/partes: limpo, terminal, tok, noPC, PAC, embrulhar, folha, pintar, chip.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-codigos.js` (era `client/public/ferramentas/meu-chat/js/38-codigos.js`, 71 linhas)

```text
Crie js/94-codigos.js. Ele faz: Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico original: cada código que a IA fizer tem o botão 💾 Guardar. Ficam aqui, com nome, e vão para a nuvem (com o login, aparecem em qualquer aparelho). Abrir = abre no ▶ playground (ver funcionando e mexer). Nada some sem você confirmar.
No app original ele tinha estas funções/partes: todos, gravar, tituloDe, igual, guardar, pintar, clique, atualizar, abrir, playground.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-voz-conversa.js` (era `client/public/ferramentas/meu-chat/js/38-voz-conversa.js`, 26 linhas)

```text
Crie js/95-voz-conversa.js. Ele faz: Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat oficial. Usa as chaves daqui (com revezamento), as suas ⚙️ Instruções, a voz escolhida em ⚙️ → Voz, e mede o 💳 gasto.
No app original ele tinha estas funções/partes: atualizar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-qr.js` (era `client/public/ferramentas/meu-chat/js/39-qr.js`, 69 linhas)

```text
Crie js/96-qr.js. Ele faz: Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o texto do QR vai para a caixa de mensagem. Entende os QR em sequência do Colecionador ("1 de 5, 2 de 5…"): junta sozinho, em qualquer ordem.
No app original ele tinha estas funções/partes: carregar, descompactar, detector, parar, entregar, juntar, abrir, laco.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-voz.js` (era `client/public/ferramentas/meu-chat/js/40-voz.js`, 227 linhas)

```text
Crie js/97-voz.js. Ele faz: Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙️ → Voz): - 📱 "Voz do aparelho" (o padrão): funciona com QUALQUER IA (Gemini, Groq, Claude, Ollama…), grátis e sem limite. Você escolhe a voz (as ⭐ são as naturais), a velocidade e o tom.
No app original ele tinha estas funções/partes: podeOuvir, ouvir, parar, marcar, paraFala, pedacos, noPC, motor, temAndroid, temNavegador, natural, vozesAparelho, cfgVoz, falarFrase, enfileirar, verificarFim, pararAparelho, fluxo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-pronto.js` (era `client/public/ferramentas/meu-chat/js/41-pronto.js`, 57 linhas)

```text
Crie js/98-pronto.js. Ele faz: Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer IA lenta): você manda a pergunta, vai mexer em outra coisa, e quando a resposta termina o celular/PC APITA, VIBRA e mostra uma NOTIFICAÇÃO. 🔆 "Tela acesa": enquanto ela escreve, o aparelho não apaga a tela (assim o Android.
No app original ele tinha estas funções/partes: ligado, telaAcesa, pedirPermissao, apito, comecou, terminou.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-testar.js` (era `client/public/ferramentas/meu-chat/js/42-testar.js`, 75 linhas)

```text
Crie js/98-testar.js. Ele faz: Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = uma caixa FECHADA onde o código roda sem mexer em nada seu. - JavaScript: roda num "trabalhador" separado, com tempo máximo de 10 segundos (se travar num laço infinito, ele é desligado). Mostra o console.log e os erros.
No app original ele tinha estas funções/partes: ehJS, ehPy, podeTestar, trabalhadorJS, fmt, trabalhadorPy, rodar, testar, vai.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-links.js` (era `client/public/ferramentas/meu-chat/js/43-links.js`, 75 linhas)

```text
Crie js/98-links.js. Ele faz: Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui dentro, que NÃO gasta nada da IA: - guarde os seus links (versões dos apps, repositórios, sites de tribunal…); - 🌐 Abrir aqui: abre o site numa janela dentro do Meu Chat (alguns sites não deixam: aí use ↗ Abrir fora);.
No app original ele tinha estas funções/partes: todos, salvar, normal, pintar, navegador, atual, trazer, guardar, clique, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-docs.js` (era `client/public/ferramentas/meu-chat/js/44-docs.js`, 35 linhas)

```text
Crie js/98-docs.js. Ele faz: Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md completo (o que é, recursos, onde ficam os dados, regras e o MAPA dos arquivos). Aqui você escolhe um e ele entra na conversa SÓ AGORA — não vai em toda mensagem. Serve para a IA (qualquer uma, inclusive o Claude) entender o projeto sem ler o código inteiro.
No app original ele tinha estas funções/partes: ler, abrir.
Ele chamava estes endereços: docs/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-mesa.js` (era `client/public/ferramentas/meu-chat/js/45-mesa.js`, 133 linhas)

```text
Crie js/98-mesa.js. Ele faz: Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tablet deitado) No celular (20/11) a mesa abre por cima, na tela toda; o playground fica guardado; aba 🧰 com as ferramentas sem IA. O chat fica à esquerda, igual. À direita, uma MESA separada que NÃO gasta nada da IA: ▶ Playground  — o código que a IA fez vai para cá (botão ➡ Mesa nos blocos de código): mexa e veja funcionando.
No app original ele tinha estas funções/partes: LARGA, ligada, montar, guardarAtual, trocarAba, aplicar, cheia, alternar, carregarMontadas, abrirMontada, pintarFerr, rodar, receber, pintarLinks, urlBoa, pintarCodigos, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-internet.js` (era `client/public/ferramentas/meu-chat/js/50-internet.js`, 58 linhas)

```text
Crie js/98-internet.js. Ele faz: Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinhos (a busca vem embutida neles). - As outras IAs: usa a SUA chave de busca (Serper, Tavily ou Brave), se tiver, e manda os resultados junto. - Link na mensagem: o app lê a página (pelo leitor r.jina.ai, grátis) e manda o texto para a IA.
No app original ele tinha estas funções/partes: buscar, lerLink, preparar.
Ele chamava estes endereços: https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-previa.js` (era `client/public/ferramentas/meu-chat/js/60-previa.js`, 88 linhas)

```text
Crie js/98-previa.js. Ele faz: Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como ela é. - TSX / JSX (React): monta com React + Babel + Tailwind (pela internet) e mostra o componente. Os erros aparecem embaixo, em vermelho.
No app original ele tinha estas funções/partes: paginaHTML, paginaReact, falha, req, App, tipoDe, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-texto.js` (era `client/public/ferramentas/meu-chat/js/70-texto.js`, 48 linhas)

```text
Crie js/98-texto.js. Ele faz: Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos de código com 📋 copiar, ⤓ baixar e 👁 ver funcionando).
No app original ele tinha estas funções/partes: inline, render, ligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-chat.js` (era `client/public/ferramentas/meu-chat/js/80-chat.js`, 330 linhas)

```text
Crie js/98-chat.js. Ele faz: Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). Cada conversa fica guardada no aparelho. Vai para a IA: a memória + as últimas mensagens.
No app original ele tinha estas funções/partes: nova, abrirConversa, guardar, reduzir, tokFoto, anexar, pintarAnexos, carregar, juntarFotos, ocrFotos, htmlMsg, dedup, hora, pintar, mandar, responder, depois, comparar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-config.js` (era `client/public/ferramentas/meu-chat/js/85-config.js`, 117 linhas)

```text
Crie js/98-config.js. Ele faz: Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema.
No app original ele tinha estas funções/partes: opcoesVoz, pintar, clique, mudou, aplicarTema, abrir.
Ele chamava estes endereços: voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-cofre.js` (era `client/public/ferramentas/meu-chat/js/87-cofre.js`, 115 linhas)

```text
Crie js/98-cofre.js. Ele faz: Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) e leva SÓ as chaves para outro app/aparelho num arquivo trancado com senha — o mesmo arquivo do Mini SK (js/lib/cofre-arquivo.js).
No app original ele tinha estas funções/partes: todas, pintar, guardar, mandarNuvem, status, conteudo, baixar, trazer, selarTexto, trazerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-repo-terminal.js` (era `client/public/ferramentas/meu-chat/js/88-repo-terminal.js`, 217 linhas)

```text
Crie js/98-repo-terminal.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: pausa, pCaixa, b64, deB64, enc, mandarArq, carregarArvore, painelRepo, mostrar, listar, mandarCodigo, ligado, termOn, escrever, conectar, mandar, estado, barra.
Ele chamava estes endereços: https://api.github.com, http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-kits.js` (era `client/public/ferramentas/meu-chat/js/89-kits.js`, 167 linhas)

```text
Crie js/98-kits.js. Ele faz: Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do ⌨️ terminal (toca e já faz, sem digitar): 🗣 Ligar a voz Francisco (instala o edge-tts se faltar e liga o servidorzinho, sem prender o terminal) 🌐 Abrir projeto como site: escolhe o ZIP (ou HTML) → manda para o terminal → liga na porta 8080 → abre.
No app original ele tinha estas funções/partes: pausa, zipLib, escolher, arquivosDoProjeto, mandarProjetoPC, mandarProjeto, ver, pintar, partes, pCaixa, painel, botao.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-backup.js` (era `client/public/ferramentas/meu-chat/js/90-backup.js`, 44 linhas)

```text
Crie js/98-backup.js. Ele faz: Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM APAGAR NADA.
No app original ele tinha estas funções/partes: gerar, baixar, restaurar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-restaurar.js` (era `client/public/ferramentas/meu-chat/js/91-restaurar.js`, 53 linhas)

```text
Crie js/98-restaurar.js. Ele faz: Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora entende QUALQUER arquivo dos seus apps: backup do Meu Chat, do SK Jurídico, o ⬇ backup do 🗄 Banco/Neon (tabela mc_itens), o banco antigo do SK Jurídico 1.7… Reconhece sozinho, mostra o que achou, traz o que é do Meu Chat (junta, não apaga).
No app original ele tinha estas funções/partes: ler, trazerMeuChat, janela, abrirArquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-ponte-lab.js` (era `client/public/ferramentas/meu-chat/js/95-ponte-lab.js`, 20 linhas)

```text
Crie js/98-ponte-lab.js. Ele faz: 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o Laboratório pode mandar texto para a caixa de escrever (o plano do projeto, a memória, a comparação A × B). Só aceita mensagens da própria página (mesmo endereço).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-janela-pc.js` (era `client/public/ferramentas/meu-chat/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-cofre-arquivo.js` (era `client/public/ferramentas/meu-chat/js/lib/cofre-arquivo.js`, 61 linhas)

```text
Crie js/98-cofre-arquivo.js. Ele faz: 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier depois. Guarda SÓ as chaves (IA, GitHub, Expo, pesquisa e "Minhas chaves"), trancadas com uma senha sua (AES-GCM 256 + PBKDF2 com 250 mil voltas — sem a senha, o arquivo não abre). Assim dá para levar as chaves de um app/aparelho para outro sem passar pelo WhatsApp.
No app original ele tinha estas funções/partes: b64, deB64, chaveDaSenha, normal, selar, abrir, contar, mascara.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-ferramentas-lista.js` (era `client/public/ferramentas/meu-chat/js/lib/ferramentas-lista.js`, 3 linhas)

```text
Crie js/98-ferramentas-lista.js. Ele faz: lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-ferramentas-montadas.js` (era `client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js`, 5 linhas)

```text
Crie js/98-ferramentas-montadas.js. Ele faz: Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html solto e, no celular/APK, abria EM BRANCO. Agora vão aqui dentro e abrem por dentro do chat (srcdoc), igual as do Caça-Bug. Só carrega quando você abre o 🧰.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-guia-maikon.js` (era `client/public/ferramentas/meu-chat/js/lib/guia-maikon.js`, 118 linhas)

```text
Crie js/98-guia-maikon.js. Ele faz: 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto).
No app original ele tinha estas funções/partes: resumoParaClaude, esconder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-guia-versoes.js` (era `client/public/ferramentas/meu-chat/js/lib/guia-versoes.js`, 179 linhas)

```text
Crie js/98-guia-versoes.js. Ele faz: 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo a passo). Uma fonte só: o painel 🧭 do Meu Chat mostra isto para ele ler, e a IA recebe o mesmo texto (junto do guia-maikon.js) para saber explicar. Atualizado pelo Claude a cada versão nova.
No app original ele tinha estas funções/partes: texto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-kits-terminal.js` (era `client/public/ferramentas/meu-chat/js/lib/kits-terminal.js`, 3 linhas)

```text
Crie js/98-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-nuvem-neon.js` (era `client/public/ferramentas/meu-chat/js/lib/nuvem-neon.js`, 75 linhas)

```text
Crie js/98-nuvem-neon.js. Ele faz: 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA),.
No app original ele tinha estas funções/partes: traduzir, preparar, upsert, listar, conv, consulta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-playground-replit.js` (era `client/public/ferramentas/meu-chat/js/lib/playground-replit.js`, 198 linhas)

```text
Crie js/98-playground-replit.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, docReact, documento, doZip, pasta, junta, achar, abrir, aviso, guardarLocal, abas, info.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-reconhecer.js` (era `client/public/ferramentas/meu-chat/js/lib/reconhecer.js`, 126 linhas)

```text
Crie js/98-reconhecer.js. Ele faz: ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Recebe QUALQUER coisa que veio dos seus apps e diz sozinho O QUE É e PARA ONDE VAI: - backup do Meu Chat (.json) · backup do SK Jurídico HTML / Assistente Jurídico (.json) - o "⬇ backup" do 🗄 Banco (todas as tabelas) ou o próprio banco lido direto (Neon).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-saldo-comum.js` (era `client/public/ferramentas/meu-chat/js/lib/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-segredos.js` (era `client/public/ferramentas/meu-chat/js/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-voz-conversa.js` (era `client/public/ferramentas/meu-chat/js/lib/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-nuvem-embutida.js` (era `client/public/ferramentas/meu-chat/js/nuvem-embutida.js`, 11 linhas)

```text
Crie js/98-nuvem-embutida.js. Ele faz: ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave publishable) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-voz-francisco.js` (era `client/public/ferramentas/meu-chat/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-ais-tudo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ais-tudo.js`, 119 linhas)

```text
Crie js/98-ais-tudo.js. Ele faz: AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 Kits na barra do ⌨️ terminal: 🌐 Servir · 🔗 Juntar · ✂️ Dividir · 🗣 Voz · 🦙 Ollama · 🧹 Faxina · 🚀 Forçar abrir · 👁 portas (celular: Termux; computador: o terminal do programa).
No app original ele tinha estas funções/partes: $id, toast, pausa, PCX, NO_PC, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir, arquivo, mandarProjeto, ver, kitsNoTerminal.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-baixar-seguro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/baixar-seguro.js`, 29 linhas)

```text
Crie js/98-baixar-seguro.js. Ele faz: AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular aparece: ⬇ Baixar  ou  📤 Enviar/Salvar (Drive, WhatsApp, Arquivos) — o que funcionar no seu aparelho.
No app original ele tinha estas funções/partes: fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-celular-firme.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/celular-firme.js`, 61 linhas)

```text
Crie js/98-celular-firme.js. Ele faz: AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (👁 🎙 📚 ☁️ 💳) espremiam a faixa de rolar até ela ficar com largura ZERO — sumiam a IA, o modelo, o 💻 Projeto, o ⌨️ Terminal e o ⚙️. Agora, em tela estreita, o cabeçalho.
No app original ele tinha estas funções/partes: estreito, arrumar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-conversa-celular.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/conversa-celular.js`, 86 linhas)

```text
Crie js/98-conversa-celular.js. Ele faz: AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arquivo GRANDE na resposta chega FECHADO (um "módulo"): 📄 nome · N linhas · ▸ Abrir · 📋 Copiar · 💾 Baixar · ↗ Editor. 2) Mensagem sua muito comprida (arquivo colado) aparece encurtada: ▾ Ver tudo.
No app original ele tinha estas funções/partes: nomeDo, embrulhar, encurtar, botao, comecar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-economico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/economico.js`, 76 linhas)

```text
Crie js/98-economico.js. Ele faz: 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens de conversa antiga em CADA mensagem, 6 lembranças do cérebro e um resumo automático (que é mais uma chamada paga). Agora (uma vez só, sem mexer nas suas chaves): até 12 mil tokens por mensagem, 3 lembranças,.
No app original ele tinha estas funções/partes: limpo, aplicar, esc, tok, mostrar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-editor-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/editor-projeto.js`, 183 linhas)

```text
Crie js/98-editor-projeto.js. Ele faz: 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, não só com um arquivo: • 📦 Projeto: traz um zip, vários arquivos, uma pasta ou o projeto do Caça-Bug — CADA ARQUIVO VIRA UMA ABA com o caminho certo (css/estilo.css, js/app.js…), sem embolar. Projeto grande abre o 📑 índice para escolher.
No app original ele tinha estas funções/partes: toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC, indice, escolherFonte, temCB, lidar.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-ferramentas-extras.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ferramentas-extras.js`, 30 linhas)

```text
Crie js/98-ferramentas-extras.js. Ele faz: AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app. Abrem numa aba própria (tela cheia), sem janelinha.
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo, fmt.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-github-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/github-projeto.js`, 132 linhas)

```text
Crie js/98-github-projeto.js. Ele faz: AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 Projeto → 🐙 Do GitHub: aparece a lista dos seus repositórios (os 100 mais recentes); toca num → cada arquivo vira uma ABA (o projeto fica separado em partes, do jeito que está no repositório). Nada fica guardado no aparelho além das abas. • ▶ Rodar (já existe) abre na tela ou manda para o PC/Termux.
No app original ele tinha estas funções/partes: esc, token, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, trazer, mandar, b64, botao, titulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-juridico-motor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/juridico-motor.js`, 179 linhas)

```text
Crie js/98-juridico-motor.js. Ele faz: AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo da Oficina SK (ler PDF/Word + separar peças, limpar, datar, ordenar). Mesmo código da Oficina, com um "OF" mínimo.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-kits-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/kits-terminal.js`, 3 linhas)

```text
Crie js/98-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-md-vivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/md-vivo.js`, 45 linhas)

```text
Crie js/98-md-vivo.js. Ele faz: 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de comando ganham ⌨️ Terminal: aperta e vai para o terminal (PC ou Termux); Python roda mesmo sem terminal.
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, terminal, toast.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-modo-juridico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/modo-juridico.js`, 277 linhas)

```text
Crie js/98-modo-juridico.js. Ele faz: AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (importar → rodar → IA), só que para PROCESSO: 📥 Entrada  — PDF (um ou vários), Word, .txt, imagens, .zip, ou do 🐙 repositório. Páginas que são FOTO: 📷 OCR (lê a imagem) aqui mesmo.
No app original ele tinha estas funções/partes: $id, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, doRepositorio, temT, noPC, ehCel, ondeT, ligadoT, esperar, ligarT, PASTA, gravarNoTerminal.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-pacotes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pacotes.js`, 110 linhas)

```text
Crie js/98-pacotes.js. Ele faz: AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligados = não vai nada, não gasta): 🖥 Terminal — a IA já sabe escrever os comandos do jeito que o app roda (Windows no PC, Termux no celular). 📦 Montar projeto — a IA separa o projeto em arquivos, cada um com o nome, pronto para 🧩 Juntar e ▶ Rodar.
No app original ele tinha estas funções/partes: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-partes-juntar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/partes-juntar.js`, 108 linhas)

```text
Crie js/98-partes-juntar.js. Ele faz: AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a 🧰 Ferramentas (que abria páginas HTML separadas e ficava branca). Tudo aqui é JS do próprio AI Studio — abre em qualquer lugar. ✂️ Dividir: texto/arquivo grande → partes do tamanho que você escolhe →.
No app original ele tinha estas funções/partes: toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-pc-acoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-acoes.js`, 116 linhas)

```text
Crie js/98-pc-acoes.js. Ele faz: AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do Laboratório, dentro do AI Studio: 📱 Celular (Termux): 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🗣 Voz Francisco · 🧹 Faxina do celular · 📦 Kits 💻 PC: 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🩺 Saúde do PC · 🧹 Limpar temporários / cache do npm · 📦 Kits.
No app original ele tinha estas funções/partes: $id, toast, pausa, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-pc-extras.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/pc-extras.js`, 389 linhas)

```text
Crie js/98-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-ponte-pai.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/ponte-pai.js`, 28 linhas)

```text
Crie js/98-ponte-pai.js. Ele faz: 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do Meu Chat: avisa {labChatPronto:true} quando abre e recebe {labMsg:{texto, juntar}} para pôr o texto na caixa. Também recebe {aisTexto:'...'}.
No app original ele tinha estas funções/partes: colar, avisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-previa-viva.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/previa-viva.js`, 128 linhas)

```text
Crie js/98-previa-viva.js. Ele faz: AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os arquivos do projeto e monta UMA página que roda sozinha: - CSS (com imagens/fontes de dentro), scripts normais, na ordem do index; - módulos (import/export) que chamam outros módulos — inclusive .ts/.tsx/.jsx;.
No app original ele tinha estas funções/partes: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, bin.
Ele chamava estes endereços: dados/x.json. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-receitas-guardar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-guardar.js`, 128 linhas)

```text
Crie js/98-receitas-guardar.js. Ele faz: 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico (15/12) ☁️ Nuvem: um arquivo só (receitas/minhas-receitas.json) no SEU repositório PRIVADO do GitHub (sk-dados), o mesmo do "☁️ Repositório" dos apps. Qualquer app puxa as mesmas receitas. Mandar e puxar SOMAM: nada some. 📋 Copiar · 📤 Compartilhar · ⬇ Baixar: para quando o celular não deixa baixar.
No app original ele tinha estas funções/partes: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho, baixar, compartilhar, painel, nomeArq.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-receitas-leitor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-leitor.js`, 113 linhas)

```text
Crie js/98-receitas-leitor.js. Ele faz: receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o .json do AI Studio · JSON "torto" da Monica/Claude (com ```json, comentários, vírgula sobrando, aspas curvas, {"receitas":[…]}, "script"/ "codigo"/"content" no lugar de "code") · texto com vários ```python ··· ```.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-receitas-prontas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas-prontas.js`, 12 linhas)

```text
Crie js/98-receitas-prontas.js. Ele faz: AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pedir_chave, http, escolher_modelo, perguntar_ia, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-receitas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/receitas.js`, 431 linhas)

```text
Crie js/98-receitas.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa, linhaInstalar, comandoDe, caixaSaida.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-repo-ais.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/repo-ais.js`, 26 linhas)

```text
Crie js/98-repo-ais.js. Ele faz: AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o backup (conversas, memória, abas de código, ajustes — SEM as chaves); 📋 mostra só a lista; ⬇ traz o que você escolher e junta aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-rodar-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/rodar-projeto.js`, 261 linhas)

```text
Crie js/98-rodar-projeto.js. Ele faz: ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o código MODULAR (um .zip, vários arquivos ou uma pasta) e: • ▶ SERVIR (abrir rodando, como na Replit): - no PC: os arquivos vão para C:\Mini-SK\NOME e abrem pelo próprio programa (não precisa de Python);.
No app original ele tinha estas funções/partes: toast, pausa, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar, dataUri, cssCom, servirPC, servirTermux.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: kits/servir.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-saldo-comum.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-sk-repo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-tela-compacta.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/tela-compacta.js`, 26 linhas)

```text
Crie js/98-tela-compacta.js. Ele faz: AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a linha de opções (🌐 Web · 🔊 Ler · 🔀 Proxy · 🌡 criatividade · 📏 tamanho) fica escondida atrás do botão ⚙️ ao lado do ✂️ (toca e aparece; toca de novo e some). Lembra a escolha.
No app original ele tinha estas funções/partes: aberto, aplicar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-terminal-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-chat.js`, 72 linhas)

```text
Crie js/98-terminal-chat.js. Ele faz: AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o terminal (Termux no celular / cmd no PC) abre embaixo do chat e cada código de comando que a IA mandar ganha o botão ▶ Rodar no terminal. Depois, ↩ Saída manda o que apareceu no terminal de volta para a caixa do chat.
No app original ele tinha estas funções/partes: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-terminal-claro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/terminal-claro.js`, 23 linhas)

```text
Crie js/98-terminal-claro.js. Ele faz: AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fica claro também (antes era sempre preto). 2) Botão ⤢ no terminal: tela cheia / metade (no celular, a metade era pouco).
No app original ele tinha estas funções/partes: botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-voz-ais.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-ais.js`, 21 linhas)

```text
Crie js/98-voz-ais.js. Ele faz: AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA escolhida aqui, o SEU System prompt, a voz do ⏱ (Francisco/Francisca) e mede o 💳 gasto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 87 — `js/98-zip-indice.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/js/zip-indice.js`, 50 linhas)

```text
Crie js/98-zip-indice.js. Ele faz: 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a lista dos arquivos com o tamanho (em tokens) e você marca só o que precisa. Mandar menos = gastar menos. Também dá para mandar só o índice (a árvore) e pedir os arquivos depois.
No app original ele tinha estas funções/partes: tok, visiveis, total, pintar, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 88 — `js/98-juntar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/juntar.py`, 67 linhas)

```text
Crie js/98-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 89 — `js/98-organizar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/organizar.py`, 466 linhas)

```text
Crie js/98-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 90 — `js/98-servir.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/servir.py`, 119 linhas)

```text
Crie js/98-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 91 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 92 — `js/98-segredos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 93 — `js/98-ais-tudo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js`, 119 linhas)

```text
Crie js/98-ais-tudo.js. Ele faz: AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 Kits na barra do ⌨️ terminal: 🌐 Servir · 🔗 Juntar · ✂️ Dividir · 🗣 Voz · 🦙 Ollama · 🧹 Faxina · 🚀 Forçar abrir · 👁 portas (celular: Termux; computador: o terminal do programa).
No app original ele tinha estas funções/partes: $id, toast, pausa, PCX, NO_PC, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir, arquivo, mandarProjeto, ver, kitsNoTerminal.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 94 — `js/98-baixar-seguro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/baixar-seguro.js`, 29 linhas)

```text
Crie js/98-baixar-seguro.js. Ele faz: AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular aparece: ⬇ Baixar  ou  📤 Enviar/Salvar (Drive, WhatsApp, Arquivos) — o que funcionar no seu aparelho.
No app original ele tinha estas funções/partes: fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 95 — `js/98-celular-firme.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/celular-firme.js`, 61 linhas)

```text
Crie js/98-celular-firme.js. Ele faz: AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (👁 🎙 📚 ☁️ 💳) espremiam a faixa de rolar até ela ficar com largura ZERO — sumiam a IA, o modelo, o 💻 Projeto, o ⌨️ Terminal e o ⚙️. Agora, em tela estreita, o cabeçalho.
No app original ele tinha estas funções/partes: estreito, arrumar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 96 — `js/98-conversa-celular.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/conversa-celular.js`, 86 linhas)

```text
Crie js/98-conversa-celular.js. Ele faz: AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arquivo GRANDE na resposta chega FECHADO (um "módulo"): 📄 nome · N linhas · ▸ Abrir · 📋 Copiar · 💾 Baixar · ↗ Editor. 2) Mensagem sua muito comprida (arquivo colado) aparece encurtada: ▾ Ver tudo.
No app original ele tinha estas funções/partes: nomeDo, embrulhar, encurtar, botao, comecar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 97 — `js/98-economico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/economico.js`, 76 linhas)

```text
Crie js/98-economico.js. Ele faz: 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens de conversa antiga em CADA mensagem, 6 lembranças do cérebro e um resumo automático (que é mais uma chamada paga). Agora (uma vez só, sem mexer nas suas chaves): até 12 mil tokens por mensagem, 3 lembranças,.
No app original ele tinha estas funções/partes: limpo, aplicar, esc, tok, mostrar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 98 — `js/98-editor-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/editor-projeto.js`, 183 linhas)

```text
Crie js/98-editor-projeto.js. Ele faz: 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, não só com um arquivo: • 📦 Projeto: traz um zip, vários arquivos, uma pasta ou o projeto do Caça-Bug — CADA ARQUIVO VIRA UMA ABA com o caminho certo (css/estilo.css, js/app.js…), sem embolar. Projeto grande abre o 📑 índice para escolher.
No app original ele tinha estas funções/partes: toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC, indice, escolherFonte, temCB, lidar.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 99 — `js/98-ferramentas-extras.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js`, 30 linhas)

```text
Crie js/98-ferramentas-extras.js. Ele faz: AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app. Abrem numa aba própria (tela cheia), sem janelinha.
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo, fmt.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 100 — `js/98-github-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js`, 132 linhas)

```text
Crie js/98-github-projeto.js. Ele faz: AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 Projeto → 🐙 Do GitHub: aparece a lista dos seus repositórios (os 100 mais recentes); toca num → cada arquivo vira uma ABA (o projeto fica separado em partes, do jeito que está no repositório). Nada fica guardado no aparelho além das abas. • ▶ Rodar (já existe) abre na tela ou manda para o PC/Termux.
No app original ele tinha estas funções/partes: esc, token, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, trazer, mandar, b64, botao, titulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 101 — `js/98-juridico-motor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js`, 179 linhas)

```text
Crie js/98-juridico-motor.js. Ele faz: AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo da Oficina SK (ler PDF/Word + separar peças, limpar, datar, ordenar). Mesmo código da Oficina, com um "OF" mínimo.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 102 — `js/98-kits-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js`, 3 linhas)

```text
Crie js/98-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 103 — `js/98-md-vivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/md-vivo.js`, 45 linhas)

```text
Crie js/98-md-vivo.js. Ele faz: 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de comando ganham ⌨️ Terminal: aperta e vai para o terminal (PC ou Termux); Python roda mesmo sem terminal.
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, terminal, toast.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 104 — `js/98-modo-juridico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js`, 277 linhas)

```text
Crie js/98-modo-juridico.js. Ele faz: AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (importar → rodar → IA), só que para PROCESSO: 📥 Entrada  — PDF (um ou vários), Word, .txt, imagens, .zip, ou do 🐙 repositório. Páginas que são FOTO: 📷 OCR (lê a imagem) aqui mesmo.
No app original ele tinha estas funções/partes: $id, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, doRepositorio, temT, noPC, ehCel, ondeT, ligadoT, esperar, ligarT, PASTA, gravarNoTerminal.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 105 — `js/98-pacotes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pacotes.js`, 110 linhas)

```text
Crie js/98-pacotes.js. Ele faz: AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligados = não vai nada, não gasta): 🖥 Terminal — a IA já sabe escrever os comandos do jeito que o app roda (Windows no PC, Termux no celular). 📦 Montar projeto — a IA separa o projeto em arquivos, cada um com o nome, pronto para 🧩 Juntar e ▶ Rodar.
No app original ele tinha estas funções/partes: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 106 — `js/98-partes-juntar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/partes-juntar.js`, 108 linhas)

```text
Crie js/98-partes-juntar.js. Ele faz: AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a 🧰 Ferramentas (que abria páginas HTML separadas e ficava branca). Tudo aqui é JS do próprio AI Studio — abre em qualquer lugar. ✂️ Dividir: texto/arquivo grande → partes do tamanho que você escolhe →.
No app original ele tinha estas funções/partes: toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 107 — `js/98-pc-acoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js`, 116 linhas)

```text
Crie js/98-pc-acoes.js. Ele faz: AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do Laboratório, dentro do AI Studio: 📱 Celular (Termux): 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🗣 Voz Francisco · 🧹 Faxina do celular · 📦 Kits 💻 PC: 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🩺 Saúde do PC · 🧹 Limpar temporários / cache do npm · 📦 Kits.
No app original ele tinha estas funções/partes: $id, toast, pausa, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 108 — `js/98-pc-extras.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js`, 389 linhas)

```text
Crie js/98-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 109 — `js/98-ponte-pai.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/ponte-pai.js`, 28 linhas)

```text
Crie js/98-ponte-pai.js. Ele faz: 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do Meu Chat: avisa {labChatPronto:true} quando abre e recebe {labMsg:{texto, juntar}} para pôr o texto na caixa. Também recebe {aisTexto:'...'}.
No app original ele tinha estas funções/partes: colar, avisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 110 — `js/98-previa-viva.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/previa-viva.js`, 128 linhas)

```text
Crie js/98-previa-viva.js. Ele faz: AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os arquivos do projeto e monta UMA página que roda sozinha: - CSS (com imagens/fontes de dentro), scripts normais, na ordem do index; - módulos (import/export) que chamam outros módulos — inclusive .ts/.tsx/.jsx;.
No app original ele tinha estas funções/partes: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, bin.
Ele chamava estes endereços: dados/x.json. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 111 — `js/98-receitas-guardar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js`, 128 linhas)

```text
Crie js/98-receitas-guardar.js. Ele faz: 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico (15/12) ☁️ Nuvem: um arquivo só (receitas/minhas-receitas.json) no SEU repositório PRIVADO do GitHub (sk-dados), o mesmo do "☁️ Repositório" dos apps. Qualquer app puxa as mesmas receitas. Mandar e puxar SOMAM: nada some. 📋 Copiar · 📤 Compartilhar · ⬇ Baixar: para quando o celular não deixa baixar.
No app original ele tinha estas funções/partes: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho, baixar, compartilhar, painel, nomeArq.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 112 — `js/98-receitas-leitor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-leitor.js`, 113 linhas)

```text
Crie js/98-receitas-leitor.js. Ele faz: receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o .json do AI Studio · JSON "torto" da Monica/Claude (com ```json, comentários, vírgula sobrando, aspas curvas, {"receitas":[…]}, "script"/ "codigo"/"content" no lugar de "code") · texto com vários ```python ··· ```.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 113 — `js/98-receitas-prontas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js`, 12 linhas)

```text
Crie js/98-receitas-prontas.js. Ele faz: AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pedir_chave, http, escolher_modelo, perguntar_ia, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 114 — `js/98-receitas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js`, 431 linhas)

```text
Crie js/98-receitas.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa, linhaInstalar, comandoDe, caixaSaida.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 115 — `js/98-repo-ais.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/repo-ais.js`, 26 linhas)

```text
Crie js/98-repo-ais.js. Ele faz: AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o backup (conversas, memória, abas de código, ajustes — SEM as chaves); 📋 mostra só a lista; ⬇ traz o que você escolher e junta aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 116 — `js/98-rodar-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js`, 261 linhas)

```text
Crie js/98-rodar-projeto.js. Ele faz: ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o código MODULAR (um .zip, vários arquivos ou uma pasta) e: • ▶ SERVIR (abrir rodando, como na Replit): - no PC: os arquivos vão para C:\Mini-SK\NOME e abrem pelo próprio programa (não precisa de Python);.
No app original ele tinha estas funções/partes: toast, pausa, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar, dataUri, cssCom, servirPC, servirTermux.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: kits/servir.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 117 — `js/98-saldo-comum.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 118 — `js/98-sk-repo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 119 — `js/98-tela-compacta.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/tela-compacta.js`, 26 linhas)

```text
Crie js/98-tela-compacta.js. Ele faz: AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a linha de opções (🌐 Web · 🔊 Ler · 🔀 Proxy · 🌡 criatividade · 📏 tamanho) fica escondida atrás do botão ⚙️ ao lado do ✂️ (toca e aparece; toca de novo e some). Lembra a escolha.
No app original ele tinha estas funções/partes: aberto, aplicar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 120 — `js/98-terminal-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-chat.js`, 72 linhas)

```text
Crie js/98-terminal-chat.js. Ele faz: AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o terminal (Termux no celular / cmd no PC) abre embaixo do chat e cada código de comando que a IA mandar ganha o botão ▶ Rodar no terminal. Depois, ↩ Saída manda o que apareceu no terminal de volta para a caixa do chat.
No app original ele tinha estas funções/partes: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 121 — `js/98-terminal-claro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-claro.js`, 23 linhas)

```text
Crie js/98-terminal-claro.js. Ele faz: AI Studio — terminal-claro.js (18/12-U) 1) No tema CLARO o terminal fica claro também (antes era sempre preto). 2) Botão ⤢ no terminal: tela cheia / metade (no celular, a metade era pouco).
No app original ele tinha estas funções/partes: botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 122 — `js/98-voz-ais.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-ais.js`, 21 linhas)

```text
Crie js/98-voz-ais.js. Ele faz: AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA escolhida aqui, o SEU System prompt, a voz do ⏱ (Francisco/Francisca) e mede o 💳 gasto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 123 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 124 — `js/98-zip-indice.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/js/zip-indice.js`, 50 linhas)

```text
Crie js/98-zip-indice.js. Ele faz: 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a lista dos arquivos com o tamanho (em tokens) e você marca só o que precisa. Mandar menos = gastar menos. Também dá para mandar só o índice (a árvore) e pedir os arquivos depois.
No app original ele tinha estas funções/partes: tok, visiveis, total, pintar, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 125 — `js/98-juntar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/juntar.py`, 67 linhas)

```text
Crie js/98-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 126 — `js/98-organizar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/organizar.py`, 466 linhas)

```text
Crie js/98-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 127 — `js/98-servir.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/servir.py`, 119 linhas)

```text
Crie js/98-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 128 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 129 — `js/98-segredos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 130 — `js/98-analisador-corretor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-corretor.js`, 3 linhas)

```text
Crie js/98-analisador-corretor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).html.
No app original ele tinha estas funções/partes: exemplo, inputs, escolhe.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${this.aiKey}, https://api.openai.com/v1/chat/completions, https://api.groq.com/openai/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 131 — `js/98-analisador-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-projeto.js`, 3 linhas)

```text
Crie js/98-analisador-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: AnalisadorProjeto-1.html.
No app original ele tinha estas funções/partes: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps, getScripts, getObservations, copyEl.
Ele chamava estes endereços: https://registry.npmjs.org/${pkg}/latest. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 132 — `js/98-analisador-universal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/analisador-universal.js`, 3 linhas)

```text
Crie js/98-analisador-universal.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile, closeTab, renderTabs, renderEditor.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 133 — `js/98-banco-neon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/banco-neon.js`, 3 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 134 — `js/98-caca-sql.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/caca-sql.js`, 3 linhas)

```text
Crie js/98-caca-sql.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sql.html.
No app original ele tinha estas funções/partes: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 135 — `js/98-catalogador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/catalogador.js`, 3 linhas)

```text
Crie js/98-catalogador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalogador-de-Codigos.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 136 — `js/98-chaves.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/chaves.js`, 3 linhas)

```text
Crie js/98-chaves.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar, inputs, escolhe.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 137 — `js/98-cirurgiao-juridico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js`, 3 linhas)

```text
Crie js/98-cirurgiao-juridico.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 138 — `js/98-cirurgiao.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/cirurgiao.js`, 3 linhas)

```text
Crie js/98-cirurgiao.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC, crc32, escreverZip, baixar, copiar, status.
Ele chamava estes endereços: ${c.base}/models/${encodeURIComponent(c.modelo)}:generateContent, ${c.base}/messages, ${c.base}/chat/completions, https://registry.npmjs.org/, https://registry.npmjs.org/-/v1/search?size=20&text=, https://pypi.org/pypi/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 139 — `js/98-colecionador-receitas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/colecionador-receitas.js`, 3 linhas)

```text
Crie js/98-colecionador-receitas.js. Ele faz: Ferramenta do Caça-Bug 2.22.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe, trazer, pintar, escolhidas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 140 — `js/98-comparador-versoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/comparador-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-versoes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 141 — `js/98-corretor-auto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/corretor-auto.js`, 3 linhas)

```text
Crie js/98-corretor-auto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Corretor Autom#U00e1tico .html.
No app original ele tinha estas funções/partes: handleFile, generateFixes, generateJSFixes, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes, displayApplyResults, downloadCorrectedFiles, downloadCorrectionReport, previewFile.
Ele chamava estes endereços: /api/data. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 142 — `js/98-dependencias.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dependencias.js`, 3 linhas)

```text
Crie js/98-dependencias.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 143 — `js/98-desembrulhar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/desembrulhar.js`, 3 linhas)

```text
Crie js/98-desembrulhar.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, andar, procurar, rec, desembrulhar, add, tela, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 144 — `js/98-destravar-html.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/destravar-html.js`, 3 linhas)

```text
Crie js/98-destravar-html.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 145 — `js/98-dissecador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dissecador.js`, 3 linhas)

```text
Crie js/98-dissecador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dissecador.html.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 146 — `js/98-dividir-juntar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/dividir-juntar.js`, 3 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir-juntar.html.
No app original ele tinha estas funções/partes: baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 147 — `js/98-gerador-eas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/gerador-eas.js`, 3 linhas)

```text
Crie js/98-gerador-eas.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 148 — `js/98-imagem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/imagem.js`, 3 linhas)

```text
Crie js/98-imagem.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 149 — `js/98-juntador-plus.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/juntador-plus.js`, 3 linhas)

```text
Crie js/98-juntador-plus.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir, semChiclete, diagnosticar, embutirPagina, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 150 — `js/98-leitor-backup.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-backup.js`, 3 linhas)

```text
Crie js/98-leitor-backup.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 151 — `js/98-leitor-md.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor-md.js`, 3 linhas)

```text
Crie js/98-leitor-md.js. Ele faz: Ferramenta do Caça-Bug 2.31 (17/12).
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, mostrar, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 152 — `js/98-leitor.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/leitor.js`, 3 linhas)

```text
Crie js/98-leitor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor-universal.html.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 153 — `js/98-limpa-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/limpa-projeto.js`, 3 linhas)

```text
Crie js/98-limpa-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, pausa, indiceZip, u64, bytesDe, analisar, resolver, tentar, pintar, soma.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 154 — `js/98-mapeador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapeador.js`, 3 linhas)

```text
Crie js/98-mapeador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeador.html.
No app original ele tinha estas funções/partes: redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo, montar, arrumar, aplicarFiltro, listar, chipLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 155 — `js/98-markdown.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/markdown.js`, 3 linhas)

```text
Crie js/98-markdown.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 156 — `js/98-base.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/00-base.js`, 43 linhas)

```text
Crie js/98-base.js. Ele faz: Meu Chat — 00-base.js: peças comuns (MC).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 157 — `js/98-banco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/10-banco.js`, 26 linhas)

```text
Crie js/98-banco.js. Ele faz: Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fechar).
No app original ele tinha estas funções/partes: abrir, req, loja.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 158 — `js/98-online.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/11-online.js`, 156 linhas)

```text
Crie js/98-online.js. Ele faz: Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho guardava uma CÓPIA de todas as conversas (o app crescia e a nuvem gastava baixando tudo). AGORA, com a conta do Supabase ligada: • a lista de conversas vem da nuvem só com o NOME (leve);.
No app original ele tinha estas funções/partes: temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 159 — `js/98-nuvem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/12-nuvem.js`, 440 linhas)

```text
Crie js/98-nuvem.js. Ele faz: Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM internet: tudo fica no aparelho (IndexedDB). - Com a nuvem ligada, ele COPIA para o Supabase e traz de volta em qualquer aparelho (celular, PC, outro celular) entrando com o mesmo e-mail e senha.
No app original ele tinha estas funções/partes: temEmb, secreta, cfg, salvarConfig, sessao, ehNeon, neonConn, logado, ligada, auth, traduzir, guardarSessao, token, tabDe, tipoDe, tituloDe, modoTabelas, restTabelas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 160 — `js/98-aovivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/13-aovivo.js`, 50 linhas)

```text
Crie js/98-aovivo.js. Ele faz: Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no outro NA HORA (igual à Replit / WhatsApp), sem recarregar. Usa o "Realtime" do Supabase: o app fica com um fio ligado na nuvem e ela avisa quando algo muda. Não baixa nada a mais e não guarda nada no aparelho.
No app original ele tinha estas funções/partes: pode, mandar, ligar, chegou, parar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 161 — `js/98-entrada.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/14-entrada.js`, 108 linhas)

```text
Crie js/98-entrada.js. Ele faz: Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu Chat em qualquer lugar (celular, PC, PWA, APK) → e-mail + senha → as conversas, a memória, os códigos guardados E as chaves de IA aparecem. Ninguém cola endereço. 19/11: aparece sempre que você ainda não entrou (sem precisar embutir): na 1ª vez, ⚙ cola a URL e a chave anon do Supabase ali mesmo e 📋 copia o comando que cria a tabela.
No app original ele tinha estas funções/partes: conferirEmail, dentro, dentroDeOutroApp, precisa, mostrar, msg, recuperacao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 162 — `js/98-ver-nuvem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/16-ver-nuvem.js`, 76 linhas)

```text
Crie js/98-ver-nuvem.js. Ele faz: Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está guardado no Supabase, sem ir no site: • o esquema (as colunas da tabela mc_itens); • quantas coisas tem de cada tipo (conversa, código, memória, configurações, cofre, jurídico);.
No app original ele tinha estas funções/partes: nomeTipo, data, abrir, resumo, linhas, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 163 — `js/98-provedores.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/20-provedores.js`, 290 linhas)

```text
Crie js/98-provedores.js. Ele faz: Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Claude). - Várias chaves; quando uma acaba (limite/cota), passa sozinho para a próxima ("revezar"). - Busca a lista de modelos de verdade na hora de testar a chave (nada de nome velho chumbado). - As chaves ficam SÓ neste aparelho.
No app original ele tinha estas funções/partes: detectar, procurarOllama, chaves, salvarChaves, pontoGemini, listarModelos, pontoLivre, geracao, modeloDe, modelosMonica, testarChave, erroLegivel, buscarIA, corsAviso, ehLimite, cabAnthropic, lerSSE, estimar.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 164 — `js/98-memoria.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/30-memoria.js`, 77 linhas)

```text
Crie js/98-memoria.js. Ele faz: Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha o que for importante escrevendo [[lembrar: …]] no fim da resposta (o app tira isso do texto, guarda e mostra "🧠 guardei"). [[esquecer: …]] apaga.
No app original ele tinha estas funções/partes: texto, salvar, lembrar, esquecer, aplicarMarcas, guiaParaPergunta, tamanhoTexto, sistema, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 165 — `js/98-contextos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/33-contextos.js`, 178 linhas)

```text
Crie js/98-contextos.js. Ele faz: Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. Diferente da 🧠 memória (que vale para sempre e vai em tudo): um contexto é o resumo de um assunto ou de uma conversa (por exemplo, o que você vinha fazendo com o Claude), para a IA não começar do zero. Ligado = vai junto em toda conversa. Desligado = fica guardado, sem gastar.
No app original ele tinha estas funções/partes: lista, gravar, semear, esconder, tokens, ligados, texto, pintarChip, pintar, novo, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 166 — `js/98-guia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/34-guia.js`, 39 linhas)

```text
Crie js/98-guia.js. Ele faz: 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a passo. 🔊 lê em voz alta (voz Francisco ou a do aparelho) · 🤖 Perguntar: o chat explica aquele app.
No app original ele tinha estas funções/partes: textoDe, pintar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 167 — `js/98-jeito.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/35-jeito.js`, 56 linhas)

```text
Crie js/98-jeito.js. Ele faz: Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troca de IA: um jeito de conversar que vale para TODAS (parceiro, calmo, honesto) e, se quiser, um jeito só de uma (ex.: o Perplexity como pesquisador jurídico que sempre traz as fontes). Tudo editável em ⚙️ → 🎭 Jeito de cada IA.
No app original ele tinha estas funções/partes: geral, deUma, texto, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 168 — `js/98-gasto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/36-gasto.js`, 107 linhas)

```text
Crie js/98-gasto.js. Ele faz: Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resposta aparece quantos "tokens" foram e quanto custou, e o painel 💰 mostra o gasto de hoje, da semana e do mês, por IA. - "Entrada" = tudo que vai junto na pergunta: regras, memória, guia, contextos e o HISTÓRICO da conversa.
No app original ele tinha estas funções/partes: tabela, dolar, geminiPago, preco, custo, mil, reais, texto, dia, registrar, somar, pintar, linhaT, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 169 — `js/98-arquivos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-arquivos.js`, 100 linhas)

```text
Crie js/98-arquivos.js. Ele faz: Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer texto com os acentos certos: tenta UTF-8 e, se não for, Windows-1252/Latin-1 (era o "negócio de UTF-8" que fazia outros sites não lerem o arquivo). - 📦 Projeto .zip: abre AQUI DENTRO, mostra a árvore, deixa ver cada arquivo e você marca.
No app original ele tinha estas funções/partes: lerTexto, textoDoArquivo, tokens, mil, item, abrirZip, abrirRepo, api, raw, janela, conta, pintar.
Ele chamava estes endereços: https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 170 — `js/98-limpo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/37-limpo.js`, 67 linhas)

```text
Crie js/98-limpo.js. Ele faz: Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app colava sozinho na mensagem (regras, jeito, data, memória, guia, contextos e o resumo automático que gastava uma chamada a mais). Ligado = vai só o que VOCÊ escreveu em ⚙️ → Instruções, a conversa e o que você pediu (internet, anexo).
No app original ele tinha estas funções/partes: limpo, terminal, tok, noPC, PAC, embrulhar, folha, pintar, chip.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 171 — `js/98-codigos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-codigos.js`, 71 linhas)

```text
Crie js/98-codigos.js. Ele faz: Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico original: cada código que a IA fizer tem o botão 💾 Guardar. Ficam aqui, com nome, e vão para a nuvem (com o login, aparecem em qualquer aparelho). Abrir = abre no ▶ playground (ver funcionando e mexer). Nada some sem você confirmar.
No app original ele tinha estas funções/partes: todos, gravar, tituloDe, igual, guardar, pintar, clique, atualizar, abrir, playground.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 172 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/38-voz-conversa.js`, 26 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat oficial. Usa as chaves daqui (com revezamento), as suas ⚙️ Instruções, a voz escolhida em ⚙️ → Voz, e mede o 💳 gasto.
No app original ele tinha estas funções/partes: atualizar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 173 — `js/98-qr.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/39-qr.js`, 69 linhas)

```text
Crie js/98-qr.js. Ele faz: Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o texto do QR vai para a caixa de mensagem. Entende os QR em sequência do Colecionador ("1 de 5, 2 de 5…"): junta sozinho, em qualquer ordem.
No app original ele tinha estas funções/partes: carregar, descompactar, detector, parar, entregar, juntar, abrir, laco.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 174 — `js/98-voz.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/40-voz.js`, 227 linhas)

```text
Crie js/98-voz.js. Ele faz: Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙️ → Voz): - 📱 "Voz do aparelho" (o padrão): funciona com QUALQUER IA (Gemini, Groq, Claude, Ollama…), grátis e sem limite. Você escolhe a voz (as ⭐ são as naturais), a velocidade e o tom.
No app original ele tinha estas funções/partes: podeOuvir, ouvir, parar, marcar, paraFala, pedacos, noPC, motor, temAndroid, temNavegador, natural, vozesAparelho, cfgVoz, falarFrase, enfileirar, verificarFim, pararAparelho, fluxo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 175 — `js/98-pronto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/41-pronto.js`, 57 linhas)

```text
Crie js/98-pronto.js. Ele faz: Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer IA lenta): você manda a pergunta, vai mexer em outra coisa, e quando a resposta termina o celular/PC APITA, VIBRA e mostra uma NOTIFICAÇÃO. 🔆 "Tela acesa": enquanto ela escreve, o aparelho não apaga a tela (assim o Android.
No app original ele tinha estas funções/partes: ligado, telaAcesa, pedirPermissao, apito, comecou, terminou.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 176 — `js/98-testar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/42-testar.js`, 75 linhas)

```text
Crie js/98-testar.js. Ele faz: Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = uma caixa FECHADA onde o código roda sem mexer em nada seu. - JavaScript: roda num "trabalhador" separado, com tempo máximo de 10 segundos (se travar num laço infinito, ele é desligado). Mostra o console.log e os erros.
No app original ele tinha estas funções/partes: ehJS, ehPy, podeTestar, trabalhadorJS, fmt, trabalhadorPy, rodar, testar, vai.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 177 — `js/98-links.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/43-links.js`, 75 linhas)

```text
Crie js/98-links.js. Ele faz: Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui dentro, que NÃO gasta nada da IA: - guarde os seus links (versões dos apps, repositórios, sites de tribunal…); - 🌐 Abrir aqui: abre o site numa janela dentro do Meu Chat (alguns sites não deixam: aí use ↗ Abrir fora);.
No app original ele tinha estas funções/partes: todos, salvar, normal, pintar, navegador, atual, trazer, guardar, clique, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 178 — `js/98-docs.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/44-docs.js`, 35 linhas)

```text
Crie js/98-docs.js. Ele faz: Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md completo (o que é, recursos, onde ficam os dados, regras e o MAPA dos arquivos). Aqui você escolhe um e ele entra na conversa SÓ AGORA — não vai em toda mensagem. Serve para a IA (qualquer uma, inclusive o Claude) entender o projeto sem ler o código inteiro.
No app original ele tinha estas funções/partes: ler, abrir.
Ele chamava estes endereços: docs/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 179 — `js/98-mesa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/45-mesa.js`, 133 linhas)

```text
Crie js/98-mesa.js. Ele faz: Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tablet deitado) No celular (20/11) a mesa abre por cima, na tela toda; o playground fica guardado; aba 🧰 com as ferramentas sem IA. O chat fica à esquerda, igual. À direita, uma MESA separada que NÃO gasta nada da IA: ▶ Playground  — o código que a IA fez vai para cá (botão ➡ Mesa nos blocos de código): mexa e veja funcionando.
No app original ele tinha estas funções/partes: LARGA, ligada, montar, guardarAtual, trocarAba, aplicar, cheia, alternar, carregarMontadas, abrirMontada, pintarFerr, rodar, receber, pintarLinks, urlBoa, pintarCodigos, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 180 — `js/98-internet.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/50-internet.js`, 58 linhas)

```text
Crie js/98-internet.js. Ele faz: Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinhos (a busca vem embutida neles). - As outras IAs: usa a SUA chave de busca (Serper, Tavily ou Brave), se tiver, e manda os resultados junto. - Link na mensagem: o app lê a página (pelo leitor r.jina.ai, grátis) e manda o texto para a IA.
No app original ele tinha estas funções/partes: buscar, lerLink, preparar.
Ele chamava estes endereços: https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 181 — `js/98-previa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/60-previa.js`, 88 linhas)

```text
Crie js/98-previa.js. Ele faz: Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como ela é. - TSX / JSX (React): monta com React + Babel + Tailwind (pela internet) e mostra o componente. Os erros aparecem embaixo, em vermelho.
No app original ele tinha estas funções/partes: paginaHTML, paginaReact, falha, req, App, tipoDe, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 182 — `js/98-texto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/70-texto.js`, 48 linhas)

```text
Crie js/98-texto.js. Ele faz: Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos de código com 📋 copiar, ⤓ baixar e 👁 ver funcionando).
No app original ele tinha estas funções/partes: inline, render, ligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 183 — `js/98-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/80-chat.js`, 330 linhas)

```text
Crie js/98-chat.js. Ele faz: Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). Cada conversa fica guardada no aparelho. Vai para a IA: a memória + as últimas mensagens.
No app original ele tinha estas funções/partes: nova, abrirConversa, guardar, reduzir, tokFoto, anexar, pintarAnexos, carregar, juntarFotos, ocrFotos, htmlMsg, dedup, hora, pintar, mandar, responder, depois, comparar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 184 — `js/98-config.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/85-config.js`, 117 linhas)

```text
Crie js/98-config.js. Ele faz: Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema.
No app original ele tinha estas funções/partes: opcoesVoz, pintar, clique, mudou, aplicarTema, abrir.
Ele chamava estes endereços: voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 185 — `js/98-cofre.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/87-cofre.js`, 115 linhas)

```text
Crie js/98-cofre.js. Ele faz: Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) e leva SÓ as chaves para outro app/aparelho num arquivo trancado com senha — o mesmo arquivo do Mini SK (js/lib/cofre-arquivo.js).
No app original ele tinha estas funções/partes: todas, pintar, guardar, mandarNuvem, status, conteudo, baixar, trazer, selarTexto, trazerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 186 — `js/98-repo-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/88-repo-terminal.js`, 217 linhas)

```text
Crie js/98-repo-terminal.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: pausa, pCaixa, b64, deB64, enc, mandarArq, carregarArvore, painelRepo, mostrar, listar, mandarCodigo, ligado, termOn, escrever, conectar, mandar, estado, barra.
Ele chamava estes endereços: https://api.github.com, http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 187 — `js/98-kits.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/89-kits.js`, 167 linhas)

```text
Crie js/98-kits.js. Ele faz: Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do ⌨️ terminal (toca e já faz, sem digitar): 🗣 Ligar a voz Francisco (instala o edge-tts se faltar e liga o servidorzinho, sem prender o terminal) 🌐 Abrir projeto como site: escolhe o ZIP (ou HTML) → manda para o terminal → liga na porta 8080 → abre.
No app original ele tinha estas funções/partes: pausa, zipLib, escolher, arquivosDoProjeto, mandarProjetoPC, mandarProjeto, ver, pintar, partes, pCaixa, painel, botao.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 188 — `js/98-backup.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/90-backup.js`, 44 linhas)

```text
Crie js/98-backup.js. Ele faz: Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM APAGAR NADA.
No app original ele tinha estas funções/partes: gerar, baixar, restaurar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 189 — `js/98-restaurar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/91-restaurar.js`, 53 linhas)

```text
Crie js/98-restaurar.js. Ele faz: Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora entende QUALQUER arquivo dos seus apps: backup do Meu Chat, do SK Jurídico, o ⬇ backup do 🗄 Banco/Neon (tabela mc_itens), o banco antigo do SK Jurídico 1.7… Reconhece sozinho, mostra o que achou, traz o que é do Meu Chat (junta, não apaga).
No app original ele tinha estas funções/partes: ler, trazerMeuChat, janela, abrirArquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 190 — `js/98-ponte-lab.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/95-ponte-lab.js`, 20 linhas)

```text
Crie js/98-ponte-lab.js. Ele faz: 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o Laboratório pode mandar texto para a caixa de escrever (o plano do projeto, a memória, a comparação A × B). Só aceita mensagens da própria página (mesmo endereço).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 191 — `js/98-janela-pc.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 192 — `js/98-cofre-arquivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/cofre-arquivo.js`, 61 linhas)

```text
Crie js/98-cofre-arquivo.js. Ele faz: 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier depois. Guarda SÓ as chaves (IA, GitHub, Expo, pesquisa e "Minhas chaves"), trancadas com uma senha sua (AES-GCM 256 + PBKDF2 com 250 mil voltas — sem a senha, o arquivo não abre). Assim dá para levar as chaves de um app/aparelho para outro sem passar pelo WhatsApp.
No app original ele tinha estas funções/partes: b64, deB64, chaveDaSenha, normal, selar, abrir, contar, mascara.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 193 — `js/98-ferramentas-lista.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-lista.js`, 3 linhas)

```text
Crie js/98-ferramentas-lista.js. Ele faz: lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 194 — `js/98-ferramentas-montadas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/ferramentas-montadas.js`, 5 linhas)

```text
Crie js/98-ferramentas-montadas.js. Ele faz: Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html solto e, no celular/APK, abria EM BRANCO. Agora vão aqui dentro e abrem por dentro do chat (srcdoc), igual as do Caça-Bug. Só carrega quando você abre o 🧰.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 195 — `js/98-guia-maikon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-maikon.js`, 118 linhas)

```text
Crie js/98-guia-maikon.js. Ele faz: 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto).
No app original ele tinha estas funções/partes: resumoParaClaude, esconder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 196 — `js/98-guia-versoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/guia-versoes.js`, 179 linhas)

```text
Crie js/98-guia-versoes.js. Ele faz: 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo a passo). Uma fonte só: o painel 🧭 do Meu Chat mostra isto para ele ler, e a IA recebe o mesmo texto (junto do guia-maikon.js) para saber explicar. Atualizado pelo Claude a cada versão nova.
No app original ele tinha estas funções/partes: texto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 197 — `js/98-kits-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/kits-terminal.js`, 3 linhas)

```text
Crie js/98-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 198 — `js/98-nuvem-neon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/nuvem-neon.js`, 75 linhas)

```text
Crie js/98-nuvem-neon.js. Ele faz: 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA),.
No app original ele tinha estas funções/partes: traduzir, preparar, upsert, listar, conv, consulta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 199 — `js/98-playground-replit.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/playground-replit.js`, 198 linhas)

```text
Crie js/98-playground-replit.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, docReact, documento, doZip, pasta, junta, achar, abrir, aviso, guardarLocal, abas, info.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 200 — `js/98-reconhecer.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/reconhecer.js`, 126 linhas)

```text
Crie js/98-reconhecer.js. Ele faz: ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Recebe QUALQUER coisa que veio dos seus apps e diz sozinho O QUE É e PARA ONDE VAI: - backup do Meu Chat (.json) · backup do SK Jurídico HTML / Assistente Jurídico (.json) - o "⬇ backup" do 🗄 Banco (todas as tabelas) ou o próprio banco lido direto (Neon).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 201 — `js/98-saldo-comum.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 202 — `js/98-segredos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 203 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/lib/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 204 — `js/98-nuvem-embutida.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/js/nuvem-embutida.js`, 11 linhas)

```text
Crie js/98-nuvem-embutida.js. Ele faz: ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave publishable) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 205 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 206 — `js/98-monta-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/monta-projeto.js`, 3 linhas)

```text
Crie js/98-monta-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64, dataUrl, embutir, abrirPagina, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 207 — `js/98-montar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/montar.py`, 81 linhas)

```text
Crie js/98-montar.js. Ele faz: Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: python3 montar.py   (os originais ficam em /home/claude/cacabug-fontes e /home/claude).
No app original ele tinha estas funções/partes: fim_body, inserir_antes, libs_locais, importFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 208 — `js/98-oficina-v4.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/oficina-v4.js`, 3 linhas)

```text
Crie js/98-oficina-v4.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.html.
No app original ele tinha estas funções/partes: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab, renderExtractorOverview, renderExtractorScripts, renderExtractorText.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 209 — `js/98-playground.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/playground.js`, 3 linhas)

```text
Crie js/98-playground.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playground 10.html.
No app original ele tinha estas funções/partes: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto, autoSave, getSnippets, setSnippets.
Ele chamava estes endereços: https://api.openai.com/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 210 — `js/98-preparador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/preparador.js`, 3 linhas)

```text
Crie js/98-preparador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: preparador.html.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 211 — `js/98-procurar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/procurar.js`, 3 linhas)

```text
Crie js/98-procurar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procurar-substituir.html.
No app original ele tinha estas funções/partes: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 212 — `js/98-projeto-lab.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/projeto-lab.js`, 3 linhas)

```text
Crie js/98-projeto-lab.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, tick, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder, parseLenientJSON, langOf, sniff, zipEntries, parsePax.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 213 — `js/98-pwa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/pwa.js`, 3 linhas)

```text
Crie js/98-pwa.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 (1).html.
No app original ele tinha estas funções/partes: mostrarToast, mudarAba, mostrarHistorico, fecharModal, API, Auth, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico, renderizarHistorico.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 214 — `js/98-raio-x-pasta.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raio-x-pasta.js`, 3 linhas)

```text
Crie js/98-raio-x-pasta.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, pausa, indiceZip, u64, bytesDe, SUSPEITO, montar, somar, linhaArq, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 215 — `js/98-raiox-pacotes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-pacotes.js`, 3 linhas)

```text
Crie js/98-raiox-pacotes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 216 — `js/98-raiox-zip.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-zip.js`, 3 linhas)

```text
Crie js/98-raiox-zip.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x-zip-v25-11-A.html.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 217 — `js/98-raiox.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox.js`, 3 linhas)

```text
Crie js/98-raiox.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: mascara, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 218 — `js/98-restaurador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/restaurador.js`, 3 linhas)

```text
Crie js/98-restaurador.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 219 — `js/98-scanner-pro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/scanner-pro.js`, 3 linhas)

```text
Crie js/98-scanner-pro.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 220 — `js/98-sem-chiclete.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/sem-chiclete.js`, 3 linhas)

```text
Crie js/98-sem-chiclete.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: rola, esc, analisar, consertar, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 221 — `js/98-triagem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/triagem.js`, 3 linhas)

```text
Crie js/98-triagem.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, extOf, normPath, findPaths, compatible, sniffType, looksWindows, extForType, fnNames, computeSig, jaccard, speakerOf.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 222 — `js/98-tsx-para-html.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/tsx-para-html.js`, 3 linhas)

```text
Crie js/98-tsx-para-html.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 223 — `js/98-um-por-um.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/um-por-um.js`, 3 linhas)

```text
Crie js/98-um-por-um.js. Ele faz: Ferramenta do Caça-Bug 2.32 (17/12).
No app original ele tinha estas funções/partes: abrir, lerZip, importar, ghTok, b64txt, importarRepo, pega, ligarGH, grupo, desenhar, dir, juntarCaminho, achar, resolver, aliasesDe, calcular, fatiar, cfg.
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 224 — `js/98-zip.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/20-zip.js`, 120 linhas)

```text
Crie js/98-zip.js. Ele faz: Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream).
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 225 — `js/98-projeto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/30-projeto.js`, 215 linhas)

```text
Crie js/98-projeto.js. Ele faz: Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no aparelho, escolher o projeto ativo e fazer o DIAGNÓSTICO RÁPIDO: - que tipo de projeto é (Replit, Vite/React, Expo, Capacitor, servidor, PWA);.
No app original ele tinha estas funções/partes: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem, consertarCaminhos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 226 — `js/98-ferramentas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/40-ferramentas.js`, 188 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo);.
No app original ele tinha estas funções/partes: REG, baixar, tenta, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, baixou, parecidaDe, montarLista, cartao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 227 — `js/98-organizar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/45-organizar.js`, 54 linhas)

```text
Crie js/98-organizar.js. Ele faz: Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolada") e devolve tudo separado — usa js/lib/organizar-core.js.
No app original ele tinha estas funções/partes: montar, analisar, num, zipar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 228 — `js/98-limpo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/46-limpo.js`, 92 linhas)

```text
Crie js/98-limpo.js. Ele faz: Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo: node_modules, .git, .cache, .local, .upm, restos da Replit, logs… e às vezes senhas (.env). Aqui você escolhe o que tirar e o Caça-Bug guarda uma CÓPIA limpa. O original NUNCA muda.
No app original ele tinha estas funções/partes: raizDe, medir, abrir, marcados, conta, gerar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 229 — `js/98-abrir-github.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/47-abrir-github.js`, 220 linhas)

```text
Crie js/98-abrir-github.js. Ele faz: Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, como o jurídico) aqui dentro, sem servidor: os arquivos vão para um "disco de mentira" que o service worker entrega (vfs/<projeto>/...). Funciona no celular (página/APK) e no PC.
No app original ele tinha estas funções/partes: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, slug, formGithub, fim, guardarGithub, passo, trabalhar, u8de64, trazerGithub, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 230 — `js/98-repo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/48-repo.js`, 19 linhas)

```text
Crie js/98-repo.js. Ele faz: Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o PROJETO EM USO (.zip, sem senhas .env); 📋 só a lista; ⬇ traz o que escolher e vira projeto aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 231 — `js/98-relatorios.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/50-relatorios.js`, 50 linhas)

```text
Crie js/98-relatorios.js. Ele faz: Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho, com data, ferramenta e projeto. Não some quando você sai da ferramenta. Abrir · copiar · baixar · mandar (Drive/WhatsApp) · apagar.
No app original ele tinha estas funções/partes: guardar, listar, nomeArq, cabecalho, montar, zipTodos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 232 — `js/98-comparar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/60-comparar.js`, 244 linhas)

```text
Crie js/98-comparar.js. Ele faz: Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja - a tabela de RECURSOS por versão (IA, voz, PDF, Word, DJEN…) ✓ / — - arquivos: só numa, só na outra, mudaram, iguais.
No app original ele tinha estas funções/partes: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 233 — `js/98-ia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/70-ia.js`, 116 linhas)

```text
Crie js/98-ia.js. Ele faz: Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado (no PC ou no Termux), voz, internet e fotos. Os botões 📎 colocam na caixa do chat o DIAGNÓSTICO, o PLANO, um RELATÓRIO.
No app original ele tinha estas funções/partes: quadro, mandar, esconderChaves, colar, precisaProjeto, CHAT_URL, carregarQuadro, por, trocarChat, acao, escolher, pintar, ajustarAltura, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 234 — `js/98-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/80-terminal.js`, 505 linhas)

```text
Crie js/98-terminal.js. Ele faz: Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? + 🔎 Análise (git log/diff, achar lixo, arquivos grandes, pacotes sem uso) e 🧼 Zip limpo.
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ferramentas/ai-studio/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 235 — `js/98-janela-pc.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 236 — `js/98-chat-eco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-eco.js`, 4 linhas)

```text
Crie js/98-chat-eco.js. Ele faz: gerado por embutir.py: o app "eco" inteiro num texto, para abrir com srcdoc (funciona fora de um site).
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar, normMemory.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search, http://127.0.0.1:7790/falar, kits/, dados/x.json, kits/servir.py, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 237 — `js/98-chat-oficial.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/chat-oficial.js`, 4 linhas)

```text
Crie js/98-chat-oficial.js. Ele faz: gerado por embutir.py: o app "oficial" inteiro num texto, para abrir com srcdoc (funciona fora de um site).
No app original ele tinha estas funções/partes: abrir, req, loja, temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar, papelJwt, achar, tampar, ehSecreta, traduzir, preparar.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/, docs/, https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/, http://127.0.0.1:, https://api.github.com, voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 238 — `js/98-expo-core.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/expo-core.js`, 192 linhas)

```text
Crie js/98-expo-core.js. Ele faz: expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só.
No app original ele tinha estas funções/partes: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base.
O original usava as bibliotecas fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 239 — `js/98-kits-embutidos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/kits-embutidos.js`, 3 linhas)

```text
Crie js/98-kits-embutidos.js. Ele faz: Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como arquivo.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message, juntar, ler, css, img, tipo_de, humano, onde, prioridade, ler_log.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 240 — `js/98-organizar-core.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/organizar-core.js`, 347 linhas)

```text
Crie js/98-organizar-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar, add, analisar, relatorio.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 241 — `js/98-plano-core.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/plano-core.js`, 171 linhas)

```text
Crie js/98-plano-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 242 — `js/98-sk-repo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/lib/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 243 — `js/98-tema.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 244 — `js/98-base.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/00-base.js`, 95 linhas)

```text
Crie js/98-base.js. Ele faz: Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 245 — `js/98-ia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/10-ia.js`, 73 linhas)

```text
Crie js/98-ia.js. Ele faz: Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatível).
No app original ele tinha estas funções/partes: buscar.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 246 — `js/98-caso.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/20-caso.js`, 181 linhas)

```text
Crie js/98-caso.js. Ele faz: Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir o roteiro à IA.
No app original ele tinha estas funções/partes: parar, sistema, roteiroModelo, passo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 247 — `js/98-roteiro.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/30-roteiro.js`, 57 linhas)

```text
Crie js/98-roteiro.js. Ele faz: Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro.
No app original ele tinha estas funções/partes: pintar, textoRoteiro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 248 — `js/98-voz.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js`, 386 linhas)

```text
Crie js/98-voz.js. Ele faz: Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz (gravada no teleprompter e melhorada sozinha) · 🤖 voz da IA (Gemini) · 💻 vozes da Microsoft · 📂 áudio pronto.
No app original ele tinha estas funções/partes: limparUrls, modo, receita, autoMelhorar, porAudio, melhorarCena, voltarOriginal, painel, statusFrancisco, pintar, pararFluxo, tipoAudio, gravar, escolherArquivos, vozBoa, previa, lerGemini, gerarCena.
Ele chamava estes endereços: voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 249 — `js/98-som.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/42-som.js`, 146 linhas)

```text
Crie js/98-som.js. Ele faz: Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tudo no aparelho, sem internet). Passos: tira o ruído de fundo (aprende o chiado nos trechos mais baixos), corta os silêncios das pontas, equaliza (corpo, tira o "abafado", dá presença e brilho), comprime, iguala o volume e, se quiser, põe uma sala leve.
No app original ele tinha estas funções/partes: fft, tirarRuido, aparar, salaImpulso.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 250 — `js/98-voz-ia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js`, 203 linhas)

```text
Crie js/98-voz-ia.js. Ele faz: Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz da IA do Google (Gemini TTS, direto no app, com a sua chave do Gemini) 💻 Vozes da Microsoft (Antonio, Francisca, Thalita) por um programinha no PC ou no Termux (edge-tts, grátis).
No app original ele tinha estas funções/partes: cfg, gerar, Ponte, cabecalhos, do_OPTIONS, do_GET, do_POST, log_message, pasta_saida, main.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 251 — `js/98-musica.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/46-musica.js`, 96 linhas)

```text
Crie js/98-musica.js. Ele faz: Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, conforme o clima da história. É gerada na hora (sintetizador): não tem direitos autorais, pode usar no YouTube sem problema.
No app original ele tinha estas funções/partes: nota, sala, tom, piano.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 252 — `js/98-voz-clonada.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/47-voz-clonada.js`, 102 linhas)

```text
Crie js/98-voz-clonada.js. Ele faz: Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (no PC, com o voz-clonada.py). 1) grava uma amostra de ~40 s lendo o texto da tela; 2) o app limpa o ruído; 3) manda para o programa do PC; 4) qualquer cena sai com a sua voz, em português.
No app original ele tinha estas funções/partes: status.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 253 — `js/98-imagens.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/50-imagens.js`, 104 linhas)

```text
Crie js/98-imagens.js. Ele faz: Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA ou escolhida por você).
No app original ele tinha estas funções/partes: painel, pintar, reduzir, porImagem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 254 — `js/98-imagens-ia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/52-imagens-ia.js`, 64 linhas)

```text
Crie js/98-imagens-ia.js. Ele faz: Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso de cada cena. 🎨 Pollinations (grátis, sem chave) ou 🍌 Gemini (com a sua chave do Gemini).
No app original ele tinha estas funções/partes: cfg, promptDaCena.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 255 — `js/98-video.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/60-video.js`, 255 linhas)

```text
Crie js/98-video.js. Ele faz: Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o vídeo (no próprio aparelho).
No app original ele tinha estas funções/partes: palavras, durSemVoz, resumo, opcoesMusica, climaEscolhido, pedacosLegenda, tokensEnfase, desenharLegenda, desenharImagem, escurecerBaixo, desenharTitulo, tipoVideo, aviso, quadro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 256 — `js/98-config.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/70-config.js`, 92 linhas)

```text
Crie js/98-config.js. Ele faz: Estúdio de Histórias — 70-config.js: chave da IA e projeto.
No app original ele tinha estas funções/partes: mostrar, baseOllama, mostrarOllama, gravar, pinta, add, ping.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 257 — `js/98-arrumar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/75-arrumar.js`, 45 linhas)

```text
Crie js/98-arrumar.js. Ele faz: Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC (programa do Estúdio): abre uma janela preta que roda tudo. Celular: manda o programinha para o Termux (ttyd, porta 7681) e mostra a saída aqui.
No app original ele tinha estas funções/partes: msg, rodar, ensina, manda, espera.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 258 — `js/98-inicio.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/90-inicio.js`, 37 linhas)

```text
Crie js/98-inicio.js. Ele faz: Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas.
No app original ele tinha estas funções/partes: lista, abrir, novo, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 259 — `js/98-voz-clonada.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-clonada.py`, 140 linhas)

```text
Crie js/98-voz-clonada.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: carregar, partes, falar, Voz, cab, json, do_OPTIONS, do_GET, do_POST, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 260 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 261 — `js/98-base.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/00-base.js`, 43 linhas)

```text
Crie js/98-base.js. Ele faz: Meu Chat — 00-base.js: peças comuns (MC).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 262 — `js/98-banco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/10-banco.js`, 26 linhas)

```text
Crie js/98-banco.js. Ele faz: Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não some ao fechar).
No app original ele tinha estas funções/partes: abrir, req, loja.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 263 — `js/98-online.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/11-online.js`, 156 linhas)

```text
Crie js/98-online.js. Ele faz: Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Antes: cada aparelho guardava uma CÓPIA de todas as conversas (o app crescia e a nuvem gastava baixando tudo). AGORA, com a conta do Supabase ligada: • a lista de conversas vem da nuvem só com o NOME (leve);.
No app original ele tinha estas funções/partes: temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 264 — `js/98-nuvem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/12-nuvem.js`, 440 linhas)

```text
Crie js/98-nuvem.js. Ele faz: Meu Chat — 12-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM internet: tudo fica no aparelho (IndexedDB). - Com a nuvem ligada, ele COPIA para o Supabase e traz de volta em qualquer aparelho (celular, PC, outro celular) entrando com o mesmo e-mail e senha.
No app original ele tinha estas funções/partes: temEmb, secreta, cfg, salvarConfig, sessao, ehNeon, neonConn, logado, ligada, auth, traduzir, guardarSessao, token, tabDe, tipoDe, tituloDe, modoTabelas, restTabelas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 265 — `js/98-aovivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/13-aovivo.js`, 50 linhas)

```text
Crie js/98-aovivo.js. Ele faz: Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11) O que você escreve num aparelho aparece no outro NA HORA (igual à Replit / WhatsApp), sem recarregar. Usa o "Realtime" do Supabase: o app fica com um fio ligado na nuvem e ela avisa quando algo muda. Não baixa nada a mais e não guarda nada no aparelho.
No app original ele tinha estas funções/partes: pode, mandar, ligar, chegou, parar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 266 — `js/98-entrada.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/14-entrada.js`, 108 linhas)

```text
Crie js/98-entrada.js. Ele faz: Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu Chat em qualquer lugar (celular, PC, PWA, APK) → e-mail + senha → as conversas, a memória, os códigos guardados E as chaves de IA aparecem. Ninguém cola endereço. 19/11: aparece sempre que você ainda não entrou (sem precisar embutir): na 1ª vez, ⚙ cola a URL e a chave anon do Supabase ali mesmo e 📋 copia o comando que cria a tabela.
No app original ele tinha estas funções/partes: conferirEmail, dentro, dentroDeOutroApp, precisa, mostrar, msg, recuperacao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 267 — `js/98-ver-nuvem.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/16-ver-nuvem.js`, 76 linhas)

```text
Crie js/98-ver-nuvem.js. Ele faz: Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11) Uma janela para CONFERIR o que está guardado no Supabase, sem ir no site: • o esquema (as colunas da tabela mc_itens); • quantas coisas tem de cada tipo (conversa, código, memória, configurações, cofre, jurídico);.
No app original ele tinha estas funções/partes: nomeTipo, data, abrir, resumo, linhas, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 268 — `js/98-provedores.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/20-provedores.js`, 297 linhas)

```text
Crie js/98-provedores.js. Ele faz: Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Claude). - Várias chaves; quando uma acaba (limite/cota), passa sozinho para a próxima ("revezar"). - Busca a lista de modelos de verdade na hora de testar a chave (nada de nome velho chumbado). - As chaves ficam SÓ neste aparelho.
No app original ele tinha estas funções/partes: detectar, procurarOllama, chaves, salvarChaves, pontoGemini, listarModelos, pontoLivre, geracao, modeloDe, modelosMonica, testarChave, erroLegivel, buscarIA, corsAviso, ehLimite, cabAnthropic, lerSSE, estimar.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 269 — `js/98-memoria.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/30-memoria.js`, 77 linhas)

```text
Crie js/98-memoria.js. Ele faz: Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha o que for importante escrevendo [[lembrar: …]] no fim da resposta (o app tira isso do texto, guarda e mostra "🧠 guardei"). [[esquecer: …]] apaga.
No app original ele tinha estas funções/partes: texto, salvar, lembrar, esquecer, aplicarMarcas, guiaParaPergunta, tamanhoTexto, sistema, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 270 — `js/98-contextos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/33-contextos.js`, 178 linhas)

```text
Crie js/98-contextos.js. Ele faz: Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. Diferente da 🧠 memória (que vale para sempre e vai em tudo): um contexto é o resumo de um assunto ou de uma conversa (por exemplo, o que você vinha fazendo com o Claude), para a IA não começar do zero. Ligado = vai junto em toda conversa. Desligado = fica guardado, sem gastar.
No app original ele tinha estas funções/partes: lista, gravar, semear, esconder, tokens, ligados, texto, pintarChip, pintar, novo, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 271 — `js/98-guia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/34-guia.js`, 39 linhas)

```text
Crie js/98-guia.js. Ele faz: 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a passo. 🔊 lê em voz alta (voz Francisco ou a do aparelho) · 🤖 Perguntar: o chat explica aquele app.
No app original ele tinha estas funções/partes: textoDe, pintar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 272 — `js/98-jeito.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/35-jeito.js`, 56 linhas)

```text
Crie js/98-jeito.js. Ele faz: Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troca de IA: um jeito de conversar que vale para TODAS (parceiro, calmo, honesto) e, se quiser, um jeito só de uma (ex.: o Perplexity como pesquisador jurídico que sempre traz as fontes). Tudo editável em ⚙️ → 🎭 Jeito de cada IA.
No app original ele tinha estas funções/partes: geral, deUma, texto, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 273 — `js/98-gasto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/36-gasto.js`, 107 linhas)

```text
Crie js/98-gasto.js. Ele faz: Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resposta aparece quantos "tokens" foram e quanto custou, e o painel 💰 mostra o gasto de hoje, da semana e do mês, por IA. - "Entrada" = tudo que vai junto na pergunta: regras, memória, guia, contextos e o HISTÓRICO da conversa.
No app original ele tinha estas funções/partes: tabela, dolar, geminiPago, preco, custo, mil, reais, texto, dia, registrar, somar, pintar, linhaT, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 274 — `js/98-arquivos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-arquivos.js`, 100 linhas)

```text
Crie js/98-arquivos.js. Ele faz: Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer texto com os acentos certos: tenta UTF-8 e, se não for, Windows-1252/Latin-1 (era o "negócio de UTF-8" que fazia outros sites não lerem o arquivo). - 📦 Projeto .zip: abre AQUI DENTRO, mostra a árvore, deixa ver cada arquivo e você marca.
No app original ele tinha estas funções/partes: lerTexto, textoDoArquivo, tokens, mil, item, abrirZip, abrirRepo, api, raw, janela, conta, pintar.
Ele chamava estes endereços: https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 275 — `js/98-limpo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/37-limpo.js`, 67 linhas)

```text
Crie js/98-limpo.js. Ele faz: Meu Chat — 37-limpo.js (05/12) 🧹 SEM COMANDO INTERNO: um toque desliga tudo que o app colava sozinho na mensagem (regras, jeito, data, memória, guia, contextos e o resumo automático que gastava uma chamada a mais). Ligado = vai só o que VOCÊ escreveu em ⚙️ → Instruções, a conversa e o que você pediu (internet, anexo).
No app original ele tinha estas funções/partes: limpo, terminal, tok, noPC, PAC, embrulhar, folha, pintar, chip.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 276 — `js/98-codigos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-codigos.js`, 71 linhas)

```text
Crie js/98-codigos.js. Ele faz: Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico original: cada código que a IA fizer tem o botão 💾 Guardar. Ficam aqui, com nome, e vão para a nuvem (com o login, aparecem em qualquer aparelho). Abrir = abre no ▶ playground (ver funcionando e mexer). Nada some sem você confirmar.
No app original ele tinha estas funções/partes: todos, gravar, tituloDe, igual, guardar, pintar, clique, atualizar, abrir, playground.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 277 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/38-voz-conversa.js`, 26 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no 💬 Chat oficial. Usa as chaves daqui (com revezamento), as suas ⚙️ Instruções, a voz escolhida em ⚙️ → Voz, e mede o 💳 gasto.
No app original ele tinha estas funções/partes: atualizar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 278 — `js/98-qr.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/39-qr.js`, 69 linhas)

```text
Crie js/98-qr.js. Ele faz: Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o texto do QR vai para a caixa de mensagem. Entende os QR em sequência do Colecionador ("1 de 5, 2 de 5…"): junta sozinho, em qualquer ordem.
No app original ele tinha estas funções/partes: carregar, descompactar, detector, parar, entregar, juntar, abrir, laco.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 279 — `js/98-voz.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/40-voz.js`, 227 linhas)

```text
Crie js/98-voz.js. Ele faz: Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙️ → Voz): - 📱 "Voz do aparelho" (o padrão): funciona com QUALQUER IA (Gemini, Groq, Claude, Ollama…), grátis e sem limite. Você escolhe a voz (as ⭐ são as naturais), a velocidade e o tom.
No app original ele tinha estas funções/partes: podeOuvir, ouvir, parar, marcar, paraFala, pedacos, noPC, motor, temAndroid, temNavegador, natural, vozesAparelho, cfgVoz, falarFrase, enfileirar, verificarFim, pararAparelho, fluxo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 280 — `js/98-pronto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/41-pronto.js`, 57 linhas)

```text
Crie js/98-pronto.js. Ele faz: Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer IA lenta): você manda a pergunta, vai mexer em outra coisa, e quando a resposta termina o celular/PC APITA, VIBRA e mostra uma NOTIFICAÇÃO. 🔆 "Tela acesa": enquanto ela escreve, o aparelho não apaga a tela (assim o Android.
No app original ele tinha estas funções/partes: ligado, telaAcesa, pedirPermissao, apito, comecou, terminou.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 281 — `js/98-testar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/42-testar.js`, 75 linhas)

```text
Crie js/98-testar.js. Ele faz: Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = uma caixa FECHADA onde o código roda sem mexer em nada seu. - JavaScript: roda num "trabalhador" separado, com tempo máximo de 10 segundos (se travar num laço infinito, ele é desligado). Mostra o console.log e os erros.
No app original ele tinha estas funções/partes: ehJS, ehPy, podeTestar, trabalhadorJS, fmt, trabalhadorPy, rodar, testar, vai.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 282 — `js/98-links.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/43-links.js`, 75 linhas)

```text
Crie js/98-links.js. Ele faz: Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui dentro, que NÃO gasta nada da IA: - guarde os seus links (versões dos apps, repositórios, sites de tribunal…); - 🌐 Abrir aqui: abre o site numa janela dentro do Meu Chat (alguns sites não deixam: aí use ↗ Abrir fora);.
No app original ele tinha estas funções/partes: todos, salvar, normal, pintar, navegador, atual, trazer, guardar, clique, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 283 — `js/98-docs.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/44-docs.js`, 35 linhas)

```text
Crie js/98-docs.js. Ele faz: Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md completo (o que é, recursos, onde ficam os dados, regras e o MAPA dos arquivos). Aqui você escolhe um e ele entra na conversa SÓ AGORA — não vai em toda mensagem. Serve para a IA (qualquer uma, inclusive o Claude) entender o projeto sem ler o código inteiro.
No app original ele tinha estas funções/partes: ler, abrir.
Ele chamava estes endereços: docs/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 284 — `js/98-mesa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/45-mesa.js`, 135 linhas)

```text
Crie js/98-mesa.js. Ele faz: Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador, .exe, tablet deitado) No celular (20/11) a mesa abre por cima, na tela toda; o playground fica guardado; aba 🧰 com as ferramentas sem IA. O chat fica à esquerda, igual. À direita, uma MESA separada que NÃO gasta nada da IA: ▶ Playground  — o código que a IA fez vai para cá (botão ➡ Mesa nos blocos de código): mexa e veja funcionando.
No app original ele tinha estas funções/partes: LARGA, ligada, montar, guardarAtual, trocarAba, aplicar, cheia, alternar, carregarMontadas, abrirMontada, pintarFerr, rodar, receber, pintarLinks, urlBoa, pintarCodigos, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 285 — `js/98-mesa-kits.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/46-mesa-kits.js`, 31 linhas)

```text
Crie js/98-mesa-kits.js. Ele faz: Meu Chat — 46-mesa-kits.js (10/12): 🧰 os KITS dentro da mesa (a "caixinha"). No celular a mesa abre por cima, só ela (toque no 🧰 do topo); no PC fica do lado. Lá dentro: Servir, Juntar, Dividir, Voz, Ollama, Faxina/organizar, Forçar abrir, 💾 Backup e ♻️ Restaurar — e, quando o chat está dentro do SK Jurídico, os atalhos do jurídico (🔐 Token PEM, 🧹 Limpador, 🧩 Montador, 🔍 Extrator).
No app original ele tinha estas funções/partes: juridico, encaixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 286 — `js/98-internet.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/50-internet.js`, 58 linhas)

```text
Crie js/98-internet.js. Ele faz: Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinhos (a busca vem embutida neles). - As outras IAs: usa a SUA chave de busca (Serper, Tavily ou Brave), se tiver, e manda os resultados junto. - Link na mensagem: o app lê a página (pelo leitor r.jina.ai, grátis) e manda o texto para a IA.
No app original ele tinha estas funções/partes: buscar, lerLink, preparar.
Ele chamava estes endereços: https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 287 — `js/98-previa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/60-previa.js`, 88 linhas)

```text
Crie js/98-previa.js. Ele faz: Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora. - HTML: abre a página como ela é. - TSX / JSX (React): monta com React + Babel + Tailwind (pela internet) e mostra o componente. Os erros aparecem embaixo, em vermelho.
No app original ele tinha estas funções/partes: paginaHTML, paginaReact, falha, req, App, tipoDe, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 288 — `js/98-texto.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/70-texto.js`, 48 linhas)

```text
Crie js/98-texto.js. Ele faz: Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, links, blocos de código com 📋 copiar, ⤓ baixar e 👁 ver funcionando).
No app original ele tinha estas funções/partes: inline, render, ligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 289 — `js/98-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/80-chat.js`, 330 linhas)

```text
Crie js/98-chat.js. Ele faz: Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de conversas). Cada conversa fica guardada no aparelho. Vai para a IA: a memória + as últimas mensagens.
No app original ele tinha estas funções/partes: nova, abrirConversa, guardar, reduzir, tokFoto, anexar, pintarAnexos, carregar, juntarFotos, ocrFotos, htmlMsg, dedup, hora, pintar, mandar, responder, depois, comparar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 290 — `js/98-config.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/85-config.js`, 117 linhas)

```text
Crie js/98-config.js. Ele faz: Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema.
No app original ele tinha estas funções/partes: opcoesVoz, pintar, clique, mudou, aplicarTema, abrir.
Ele chamava estes endereços: voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 291 — `js/98-cofre.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/87-cofre.js`, 115 linhas)

```text
Crie js/98-cofre.js. Ele faz: Meu Chat — 87-cofre.js: 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) e leva SÓ as chaves para outro app/aparelho num arquivo trancado com senha — o mesmo arquivo do Mini SK (js/lib/cofre-arquivo.js).
No app original ele tinha estas funções/partes: todas, pintar, guardar, mandarNuvem, status, conteudo, baixar, trazer, selarTexto, trazerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 292 — `js/98-repo-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/88-repo-terminal.js`, 218 linhas)

```text
Crie js/98-repo-terminal.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: pausa, pCaixa, b64, deB64, enc, mandarArq, carregarArvore, painelRepo, mostrar, listar, mandarCodigo, ligado, termOn, escrever, conectar, mandar, estado, barra.
Ele chamava estes endereços: https://api.github.com, http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 293 — `js/98-kits.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/89-kits.js`, 167 linhas)

```text
Crie js/98-kits.js. Ele faz: Meu Chat — 89-kits.js (08/12-B) · 🧰 KITS NO TERMINAL + ✂️ DIVIDIR / 🔗 JUNTAR Na barra do ⌨️ terminal (toca e já faz, sem digitar): 🗣 Ligar a voz Francisco (instala o edge-tts se faltar e liga o servidorzinho, sem prender o terminal) 🌐 Abrir projeto como site: escolhe o ZIP (ou HTML) → manda para o terminal → liga na porta 8080 → abre.
No app original ele tinha estas funções/partes: pausa, zipLib, escolher, arquivosDoProjeto, mandarProjetoPC, mandarProjeto, ver, pintar, partes, pCaixa, painel, botao.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 294 — `js/98-backup.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/90-backup.js`, 44 linhas)

```text
Crie js/98-backup.js. Ele faz: Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM APAGAR NADA.
No app original ele tinha estas funções/partes: gerar, baixar, restaurar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 295 — `js/98-restaurar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/91-restaurar.js`, 53 linhas)

```text
Crie js/98-restaurar.js. Ele faz: Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) O ⤒ Restaurar agora entende QUALQUER arquivo dos seus apps: backup do Meu Chat, do SK Jurídico, o ⬇ backup do 🗄 Banco/Neon (tabela mc_itens), o banco antigo do SK Jurídico 1.7… Reconhece sozinho, mostra o que achou, traz o que é do Meu Chat (junta, não apaga).
No app original ele tinha estas funções/partes: ler, trazerMeuChat, janela, abrirArquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 296 — `js/98-ponte-lab.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/95-ponte-lab.js`, 20 linhas)

```text
Crie js/98-ponte-lab.js. Ele faz: 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o Laboratório pode mandar texto para a caixa de escrever (o plano do projeto, a memória, a comparação A × B). Só aceita mensagens da própria página (mesmo endereço).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 297 — `js/98-janela-pc.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 298 — `js/98-cofre-arquivo.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/cofre-arquivo.js`, 61 linhas)

```text
Crie js/98-cofre-arquivo.js. Ele faz: 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier depois. Guarda SÓ as chaves (IA, GitHub, Expo, pesquisa e "Minhas chaves"), trancadas com uma senha sua (AES-GCM 256 + PBKDF2 com 250 mil voltas — sem a senha, o arquivo não abre). Assim dá para levar as chaves de um app/aparelho para outro sem passar pelo WhatsApp.
No app original ele tinha estas funções/partes: b64, deB64, chaveDaSenha, normal, selar, abrir, contar, mascara.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 299 — `js/98-ferramentas-lista.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-lista.js`, 3 linhas)

```text
Crie js/98-ferramentas-lista.js. Ele faz: lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 300 — `js/98-ferramentas-montadas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/ferramentas-montadas.js`, 5 linhas)

```text
Crie js/98-ferramentas-montadas.js. Ele faz: Meu Chat — ferramentas MONTADAS (04/12, Caça-Bug 2.9) Antes cada ferramenta era um .html solto e, no celular/APK, abria EM BRANCO. Agora vão aqui dentro e abrem por dentro do chat (srcdoc), igual as do Caça-Bug. Só carrega quando você abre o 🧰.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 301 — `js/98-guia-maikon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-maikon.js`, 118 linhas)

```text
Crie js/98-guia-maikon.js. Ele faz: 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto).
No app original ele tinha estas funções/partes: resumoParaClaude, esconder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 302 — `js/98-guia-versoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/guia-versoes.js`, 179 linhas)

```text
Crie js/98-guia-versoes.js. Ele faz: 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo a passo). Uma fonte só: o painel 🧭 do Meu Chat mostra isto para ele ler, e a IA recebe o mesmo texto (junto do guia-maikon.js) para saber explicar. Atualizado pelo Claude a cada versão nova.
No app original ele tinha estas funções/partes: texto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 303 — `js/98-kits-terminal.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/kits-terminal.js`, 3 linhas)

```text
Crie js/98-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 304 — `js/98-nuvem-neon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/nuvem-neon.js`, 75 linhas)

```text
Crie js/98-nuvem-neon.js. Ele faz: 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA),.
No app original ele tinha estas funções/partes: traduzir, preparar, upsert, listar, conv, consulta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 305 — `js/98-playground-replit.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/playground-replit.js`, 198 linhas)

```text
Crie js/98-playground-replit.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, docReact, documento, doZip, pasta, junta, achar, abrir, aviso, guardarLocal, abas, info.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 306 — `js/98-reconhecer.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/reconhecer.js`, 126 linhas)

```text
Crie js/98-reconhecer.js. Ele faz: ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Recebe QUALQUER coisa que veio dos seus apps e diz sozinho O QUE É e PARA ONDE VAI: - backup do Meu Chat (.json) · backup do SK Jurídico HTML / Assistente Jurídico (.json) - o "⬇ backup" do 🗄 Banco (todas as tabelas) ou o próprio banco lido direto (Neon).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 307 — `js/98-saldo-comum.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 308 — `js/98-segredos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service" + "_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service" + "_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 309 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/lib/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 310 — `js/98-nuvem-embutida.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/js/nuvem-embutida.js`, 11 linhas)

```text
Crie js/98-nuvem-embutida.js. Ele faz: ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave publishable) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 311 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 312 — `js/98-base.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/98-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 313 — `js/98-busca.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/98-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 314 — `js/98-traducao.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/98-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 315 — `js/98-leitura.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/98-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 316 — `js/98-pagina.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/98-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 317 — `js/98-guardar.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/98-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 318 — `js/98-inicio.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/98-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 319 — `js/98-tema.js` (era `client/public/ferramentas/mini-juridico/js/02-tema.js`, 17 linhas)

```text
Crie js/98-tema.js. Ele faz: 15/12: 🌙/☀️ TROCAR COR — escuro (padrão) ou claro. Fica guardado neste aparelho. Só os dois temas simples.
No app original ele tinha estas funções/partes: pintar, trocar, ligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 320 — `js/98-ia.js` (era `client/public/ferramentas/mini-juridico/js/10-ia.js`, 278 linhas)

```text
Crie js/98-ia.js. Ele faz: Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (chave grátis, AIza… ou AQ.…). Reserva: Groq (grátis, chave gsk_…) — se o Gemini der "limite", troca sozinho. O modelo antigo (gemini-1.5-flash) foi desligado pelo Google: era um dos.
No app original ele tinha estas funções/partes: cfg, salvar, sistemaBase, textoDeErro, gFetch, corpoGemini, gemini, groq, ollamaPedir, ollama, ollamaInfo, compat, claude, modelosOpenRouter, temChaveDe, gerar, gerarUm, modelos.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?, https://api.anthropic.com/v1/messages, https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 321 — `js/98-saldo.js` (era `client/public/ferramentas/mini-juridico/js/11-saldo.js`, 47 linhas)

```text
Crie js/98-saldo.js. Ele faz: Assistente Jurídico — 11-saldo.js (05/12) 💳 QUANTO CUSTOU E QUANTO RESTA: toda vez que a IA responde (peça, resumo, conversa…), desconta do crédito que você pôs (💳 lá em cima). O mesmo cofrinho do 💬 Chat (AI Studio). Conta aproximada: o valor certo é sempre o do site da IA.
No app original ele tinha estas funções/partes: modeloDe, tok, chip.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 322 — `js/98-online.js` (era `client/public/ferramentas/mini-juridico/js/12-online.js`, 123 linhas)

```text
Crie js/98-online.js. Ele faz: SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Com a nuvem ligada (Supabase com login OU o seu Neon), os documentos, modelos, ementas, conversas, regras e códigos ficam SÓ na nuvem — o aparelho (PWA/APK) não enche, e não existe mais "enviar e puxar": abriu em outro aparelho, está lá.
No app original ele tinha estas funções/partes: conta, ligado, neon, conn, limpaCache, nLista, nPega, nGrava, linhaDe, pendente, subirPendentes, liberar, subirOQueSoTemAqui, ocupa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 323 — `js/98-voz.js` (era `client/public/ferramentas/mini-juridico/js/12-voz.js`, 228 linhas)

```text
Crie js/98-voz.js. Ele faz: Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 leitura em voz NATURAL. A voz é a do Gemini (gente de verdade, não robô) — usa a mesma chave grátis. Voz "de robô" do aparelho NUNCA é usada. No navegador Edge, as vozes.
No app original ele tinha estas funções/partes: noPC, cfg, audioFrancisco, francisco, limpar, pedacos, wav, audioGemini, parar, vozesNaturais, nat, falar, fim, usarGravador, transcrever, ditarGravando, nivel, umaFala.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 324 — `js/98-nuvem.js` (era `client/public/ferramentas/mini-juridico/js/13-nuvem.js`, 393 linhas)

```text
Crie js/98-nuvem.js. Ele faz: SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO LOGIN e o MESMO Supabase do 💬 Meu Chat (entrou num, entrou no outro). - Tudo continua no aparelho (funciona sem internet); a nuvem COPIA e leva para o celular, o PC, outro aparelho.
No app original ele tinha estas funções/partes: MCK, lerMC, gravarMC, SQL_TABELAS, sqlCerto, temEmb, secreta, cfg, sessao, tipoNuvem, neonConn, ehNeon, logado, ligada, traduzir, auth, guardarSessao, token.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 325 — `js/98-entrada.js` (era `client/public/ferramentas/mini-juridico/js/14-entrada.js`, 143 linhas)

```text
Crie js/98-entrada.js. Ele faz: SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o app em qualquer aparelho (celular, PC, PWA, APK) → e-mail + senha → os seus processos aparecem. Ninguém cola endereço nenhum. 19/11: aparece sempre que você ainda não entrou (sem embutir nada): na 1ª vez.
No app original ele tinha estas funções/partes: conferirEmail, dentro, comConta, precisa, mostrar, msg, campos, recuperacao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 326 — `js/98-importar.js` (era `client/public/ferramentas/mini-juridico/js/15-importar.js`, 60 linhas)

```text
Crie js/98-importar.js. Ele faz: Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), TXT, MD, RTF, HTML. PDF e Word usam bibliotecas que vêm da internet só na 1ª vez. Foto/escaneado (precisa de OCR): use a ferramenta 🧹 Limpador.
No app original ele tinha estas funções/partes: pdf, docx, rtf, htmlParaTexto, lerArquivo, escolher.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 327 — `js/98-internet.js` (era `client/public/ferramentas/mini-juridico/js/16-internet.js`, 51 linhas)

```text
Crie js/98-internet.js. Ele faz: Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUALQUER IA (Ollama, Groq, Claude, OpenAI…). O Gemini pesquisa sozinho. As outras usam a SUA chave de busca (Serper, Tavily ou Brave, todas com uso grátis) e recebem os resultados junto.
No app original ele tinha estas funções/partes: cfg, buscar, lerLink, preparar.
Ele chamava estes endereços: https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 328 — `js/98-banco.js` (era `client/public/ferramentas/mini-juridico/js/17-banco.js`, 127 linhas)

```text
Crie js/98-banco.js. Ele faz: SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do Neon Abre por ⚙️ Config → ☁️ Nuvem → 🗄 Banco. Mostra, sem ir no site do Supabase: • 📐 o ESQUEMA: cada tabela, para que serve e as colunas; • 🔎 CONFERIR: quais tabelas existem e quais faltam, e quantas linhas cada uma tem;.
No app original ele tinha estas funções/partes: data, tabelas, linkSql, abrir, conferir, verLinhas, verConteudo, perguntar, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 329 — `js/98-texto.js` (era `client/public/ferramentas/mini-juridico/js/18-texto.js`, 77 linhas)

```text
Crie js/98-texto.js. Ele faz: Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve (com ##, **negrito**, listas) em texto formatado de verdade — para mostrar na tela e para o Editor/Word.
No app original ele tinha estas funções/partes: inline, mdParaHtml, cel, htmlParaTexto, limparHtml, andar, textoParaHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 330 — `js/98-bd.js` (era `client/public/ferramentas/mini-juridico/js/19-bd.js`, 319 linhas)

```text
Crie js/98-bd.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: masc, conn, ligado, criarTabelas, fila, porFila, aplicar, mandar, esvaziar, normal, clientesLocais, acharCliente, djen, datajud, b64, deB64, chaveDe, trancar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 331 — `js/98-processar.js` (era `client/public/ferramentas/mini-juridico/js/20-processar.js`, 156 linhas)

```text
Crie js/98-processar.js. Ele faz: Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto do processo → escolha o que fazer → resultado formatado → Editor, Word, ouvir, salvar ou conversar sobre ele. As ações vieram do "Assistente Jurídico Pro" antigo (mesmos pedidos).
No app original ele tinha estas funções/partes: montar, pintarAcoes, conta, receber, tentar, executar, andamento, podar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 332 — `js/98-motor.js` (era `client/public/ferramentas/mini-juridico/js/21-motor.js`, 72 linhas)

```text
Crie js/98-motor.js. Ele faz: SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os textos abaixo vieram PALAVRA POR PALAVRA do servidor do SK Jurídico 1.7.x (server/routes/ai.ts: SYSTEM_PROMPT_BASE, ACTION_PROMPTS e os níveis de esforço). Agora rodam aqui no aparelho, sem servidor: o texto vai direto para a IA que você escolheu.
No app original ele tinha estas funções/partes: editado, atual, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 333 — `js/98-drive.js` (era `client/public/ferramentas/mini-juridico/js/22-drive.js`, 87 linhas)

```text
Crie js/98-drive.js. Ele faz: Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busca arquivos na SUA conta do Drive, numa pasta "Assistente Jurídico", sem precisar do app do Drive. Precisa de um "ID do cliente" (Client ID) do Google — é de graça, faz uma.
No app original ele tinha estas funções/partes: cfg, salvar, configurado, conectar, api, pasta, enviar, listar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 334 — `js/98-processar-abas.js` (era `client/public/ferramentas/mini-juridico/js/23-processar-abas.js`, 132 linhas)

```text
Crie js/98-processar-abas.js. Ele faz: Assistente Jurídico — 23-processar-abas.js (17/12-AP) ⚡ PROCESSAR EM ABAS (igual o CodeLens): em vez de tudo empilhado numa tela comprida, uma faixa de abas em cima: 📄 Processo · 📝 Resultado · 💬 Conversa · 📁 Arquivos · ⌨️ Terminal · ▦ Tudo.
No app original ele tinha estas funções/partes: agrupar, tem, recados, hospedar, grudar, contar, montar, ligarTerminal, comecar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 335 — `js/98-regras.js` (era `client/public/ferramentas/mini-juridico/js/25-regras.js`, 160 linhas)

```text
Crie js/98-regras.js. Ele faz: Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, que cresce com o tempo, SEM mexer no código: - Regras: como a IA deve escrever e processar (cole quantas quiser; liga/desliga). - Memória: o que a IA deve saber (dados do escritório, preferências, casos).
No app original ele tinha estas funções/partes: adicionarPacote, tirarRepetidas, carregar, paraIA, textoMotor, eEditado, ligarMotor, pintarSel, mostrar, montar, exportar, pintar, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 336 — `js/98-editor.js` (era `client/public/ferramentas/mini-juridico/js/30-editor.js`, 133 linhas)

```text
Crie js/98-editor.js. Ele faz: Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (folha A4, padrão ABNT): negrito, itálico, sublinhado, títulos, citação recuada, alinhamento, recuo da 1ª linha, listas, fonte e tamanho. Baixa em Word (.docx) de verdade.
No app original ele tinha estas funções/partes: montar, voltarSelecao, estilizar, marcarMudou, html, texto, nomeArquivo, paginaHtml, abrir, salvar, iaNaSelecao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 337 — `js/98-docx.js` (era `client/public/ferramentas/mini-juridico/js/35-docx.js`, 196 linhas)

```text
Crie js/98-docx.js. Ele faz: Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui no aparelho, sem internet. Folha A4, margens ABNT (3/3/2/2 cm), Times 12, espaçamento 1,5, recuo de 2,5 cm na 1ª linha, citação recuada 4 cm em 10 pt,.
No app original ele tinha estas funções/partes: tamanhoMeioPonto, run, runs, paragrafo, alinhamento, corpo, bloco, filhos, despeja, timbrados, gerarComModelo, gerar, parTimbre, escolher, baixar, importarModelo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 338 — `js/98-conversa.js` (era `client/public/ferramentas/mini-juridico/js/40-conversa.js`, 166 linhas)

```text
Crie js/98-conversa.js. Ele faz: Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso — por texto ou por VOZ. 📎 Contexto: o documento do Editor, o texto do Processar ou um arquivo. 🔁 Modo voz: você fala → a IA responde em voz natural → escuta de novo.
No app original ele tinha estas funções/partes: nova, montar, pintarAssunto, definirContexto, pintarContexto, listar, pintar, guardar, enviar, escutar, alternarModoVoz, pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 339 — `js/98-voz-conversa.js` (era `client/public/ferramentas/mini-juridico/js/42-voz-conversa.js`, 218 linhas)

```text
Crie js/98-voz-conversa.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ACOES_MOTOR, regrasAcoes, cfgConv, salvarCfg, contexto, sistema, abrir, pintarVozes, mostrarVoz, mini, fechar, mudar, bolha, tocou, pararRec, ouvir, enviarAgora, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 340 — `js/98-clientes.js` (era `client/public/ferramentas/mini-juridico/js/45-clientes.js`, 183 linhas)

```text
Crie js/98-clientes.js. Ele faz: Assistente Jurídico — 45-clientes.js  (02/12) 👥 Cadastro de clientes + documentos prontos (procuração, declaração de hipossuficiência, contrato de honorários). Cadastrou uma vez → gera o documento com os dados preenchidos, abre no ✏️ Editor ou baixa em Word.
No app original ele tinha estas funções/partes: abrirDB, req, todos, guardar, apagar, modelos, adv, dataExtenso, preencher, emHtml, montar, carregar, pintarLista, abrirFicha, lerFicha, salvarFicha, gerarDoc, ligarModelos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 341 — `js/98-documentos.js` (era `client/public/ferramentas/mini-juridico/js/50-documentos.js`, 86 linhas)

```text
Crie js/98-documentos.js. Ele faz: Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelho + 🕐 histórico do que a IA fez. Abrir no Editor, baixar em Word, mandar ao Drive, duplicar, apagar. 💾 Backup de tudo num arquivo só (e restaurar em outro aparelho).
No app original ele tinha estas funções/partes: nomeArq, montar, casa, pintar, item, acao, backup, restaurar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 342 — `js/98-github.js` (era `client/public/ferramentas/mini-juridico/js/52-github.js`, 113 linhas)

```text
Crie js/98-github.js. Ele faz: Assistente Jurídico — 52-github.js  (04/12) ☁️ GITHUB COMO "NUVEM" — sem banco de dados, sem conta nova: • Mandar: faz o backup de tudo (documentos, modelos, ementas, conversas, clientes, regras) e guarda num repositório SEU e PRIVADO, com data e hora.
No app original ele tinha estas funções/partes: b64, explicar, pedir, fim, repoPronto, guardarArquivo, enviar, puxar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 343 — `js/98-biblioteca.js` (era `client/public/ferramentas/mini-juridico/js/55-biblioteca.js`, 87 linhas)

```text
Crie js/98-biblioteca.js. Ele faz: Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [CAMPOS]) e 📚 Ementas (jurisprudência que VOCÊ guarda — a IA só usa as que você marcar; nada inventado). 🪄 Preencher modelo com o caso: a IA completa os [CAMPOS] com o texto do ⚡ Processar.
No app original ele tinha estas funções/partes: montar, pintarModelos, pintarEmentas, acao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 344 — `js/98-restaurar.js` (era `client/public/ferramentas/mini-juridico/js/56-restaurar.js`, 55 linhas)

```text
Crie js/98-restaurar.js. Ele faz: SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) Escolha QUALQUER arquivo dos seus apps (backup do SK Jurídico, do Meu Chat, o ⬇ backup do 🗄 Banco/Neon, o banco antigo do SK Jurídico 1.7 da Replit…). Ele RECONHECE sozinho o formato, mostra o que achou e traz para o lugar certo. Sempre JUNTA (não apaga nada do que já está aqui).
No app original ele tinha estas funções/partes: lerArquivo, janela, abrirArquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 345 — `js/98-codigos.js` (era `client/public/ferramentas/mini-juridico/js/60-codigos.js`, 135 linhas)

```text
Crie js/98-codigos.js. Ele faz: Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GUARDA. Para os seus códigos jurídicos (calculadoras, modelos em HTML, ferramentas antigas…). Cole ou importe (vários de uma vez, inclusive .zip), rode ao vivo.
No app original ele tinha estas funções/partes: humano, tipoDe, chaveDe, jaTem, tirarRepetidos, ant, playground, montar, guarda, carregar, pintar, abrir, modo, rodar, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 346 — `js/98-ferramentas.js` (era `client/public/ferramentas/mini-juridico/js/70-ferramentas.js`, 218 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funcionam, cada uma no seu arquivo (ferramentas/), abertas aqui dentro. Ficam "vivas": trocar de aba não apaga o que estava sendo feito nelas.
No app original ele tinha estas funções/partes: montar, meus, abre, nuvem, paraHTML, idx, lerTexto, pintarMeus, abrirMeu, injetar, nota, paraTerminal, passarChave, tenta, carregarJS, por, abrir, mandarAIStudio.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 347 — `js/98-terminal-pc.js` (era `client/public/ferramentas/mini-juridico/js/72-terminal-pc.js`, 268 linhas)

```text
Crie js/98-terminal-pc.js. Ele faz: Assistente Jurídico — 72-terminal-pc.js (15/12) ⌨️ TERMINAL DO COMPUTADOR dentro do ⚡ Processar (sem AI Studio, sem Termux). Só aparece no programa do PC (SK-Juridico-PC.py → http://127.0.0.1:7720), que já liga o terminal. • 📤 manda o texto / os arquivos do processo para a pasta sk\processo do computador.
No app original ele tinha estas funções/partes: token, lerMinhas, gravarMinhas, ligado, win, pausa, sep, status, gravar, escrever, pintarStatus, conectar, fim, garantir, mandar, comando, prontas, tipoDe.
Ele chamava estes endereços: http://127.0.0.1:, /sk-status, /pc/gravar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 348 — `js/98-config.js` (era `client/public/ferramentas/mini-juridico/js/80-config.js`, 321 linhas)

```text
Crie js/98-config.js. Ele faz: Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Groq de reserva), voz, seus dados e regras do escritório (a IA segue sempre). Tudo fica só neste aparelho.
No app original ele tinha estas funções/partes: montar, pintarOutra, salvarO, pintarProv, salvarDr, preencherOl, olMsg, mostra, pega, rodarProg, msg, ensina, manda, espera, bindCp, pintarCat, guardarChave, linkBusca.
Ele chamava estes endereços: ollama/, ollama/faxina-termux.sh, ollama/faxina-pc.bat, ollama/arrumar-tudo-termux.sh, ollama/arrumar-tudo-pc.bat, ollama/consertar-ollama-termux.sh, ollama/consertar-ollama-pc.bat, kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 349 — `js/98-conta-neon-embutida.js` (era `client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js`, 16 linhas)

```text
Crie js/98-conta-neon-embutida.js. Ele faz: 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer aparelho → e-mail + senha → tudo lá. O que vai aqui é o endereço do SEU banco Neon com um usuário LIMITADO ("sk_app"). Esse usuário NÃO lê nem apaga tabela nenhuma: ele só consegue chamar as funções sk_… (entrar, listar e gravar SÓ as coisas da conta que entrou com e-mail e senha). É público de propósito, como a chave "publishable".
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 350 — `js/98-janela-pc.js` (era `client/public/ferramentas/mini-juridico/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 351 — `js/98-conta-neon.js` (era `client/public/ferramentas/mini-juridico/js/lib/conta-neon.js`, 246 linhas)

```text
Crie js/98-conta-neon.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ativa, conn, sessao, guardarSessao, traduzir, sk_, chamar, token, lista, pega, grava, trazerPrefs, mandarPrefs, b64, deB64, cadeado, trazerChaves, mandarChaves.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 352 — `js/98-ai-studio.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/ai-studio.js`, 3 linhas)

```text
Crie js/98-ai-studio.js. Ele é uma parte de logica do app.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search, http://127.0.0.1:7790/falar, kits/, dados/x.json, kits/servir.py, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 353 — `js/98-banco-neon-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js`, 3 linhas)

```text
Crie js/98-banco-neon-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 354 — `js/98-calculadora-sentenca-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js`, 3 linhas)

```text
Crie js/98-calculadora-sentenca-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: setClock, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths, ymToLabel, mesNome, numU, anoU, lerTabelaMeses, lerColunasPorMes, tipoTabela, buscarSerie.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 355 — `js/98-colador-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js`, 3 linhas)

```text
Crie js/98-colador-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar, pintarListas, caixaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 356 — `js/98-comunicacoes-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js`, 3 linhas)

```text
Crie js/98-comunicacoes-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, sessao, soDig, lerClientes, cols, contaCli, clienteDo, aviso, blocoRobo, chave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 357 — `js/98-conversor-indices-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js`, 3 linhas)

```text
Crie js/98-conversor-indices-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: num, ano, mesDe, chave, fmtMes, ler, pos, lerColunasPorMes, proxMes, tipoAuto, converter, saida, grafico, calcular, render, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 358 — `js/98-datajud-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js`, 3 linhas)

```text
Crie js/98-datajud-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: esc, ler, gravar, mascara, tribunal, chamar, dataBR, render, ultimaMov, paraBanco, consultar, lista.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/api_publica_. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 359 — `js/98-estudio-historias.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js`, 3 linhas)

```text
Crie js/98-estudio-historias.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: buscar, parar, sistema, roteiroModelo, passo, pintar, textoRoteiro, fft, tirarRuido, aparar, salaImpulso, cfg, gerar, Ponte, cabecalhos, do_OPTIONS, do_GET, do_POST.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?, https://generativelanguage.googleapis.com/v1beta/models/, voz-francisco.py, kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 360 — `js/98-extrator-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js`, 3 linhas)

```text
Crie js/98-extrator-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: esc, LEITOR, hist, salvarHist, renderHist, status, buscar, absoluto, analisar, addRec, extrair, realce, conteudoAba, mostrar, copiar, baixar, nomeBase, CRC.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 361 — `js/98-extrator-juridico-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js`, 3 linhas)

```text
Crie js/98-extrator-juridico-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: qsa, esc, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider, detectProvider, saveKey, updateKeyHint, iaJuridico, usarJur, callAI, toggleAI, clearAI, openKeyModal, closeKeyModal, addMsg.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model||, ${base}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 362 — `js/98-extrator-regras-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js`, 3 linhas)

```text
Crie js/98-extrator-regras-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 363 — `js/98-gerenciador-chaves-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js`, 3 linhas)

```text
Crie js/98-gerenciador-chaves-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 364 — `js/98-leitor-md-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/leitor-md_html.js`, 3 linhas)

```text
Crie js/98-leitor-md-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, mostrar, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 365 — `js/98-limpador-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js`, 3 linhas)

```text
Crie js/98-limpador-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, regrasAtivas, minhasRegras, normLinha, acharRepetidas, nivelLinha, nucleo, desembolar, limparPagina, indexarPecas, montarPecas, textoIndice.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 366 — `js/98-meu-chat.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/meu-chat.js`, 3 linhas)

```text
Crie js/98-meu-chat.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: abrir, req, loja, temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar, papelJwt, achar, tampar, ehSecreta, traduzir, preparar.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/, docs/, https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/, http://127.0.0.1:, https://api.github.com, voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 367 — `js/98-montador-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js`, 3 linhas)

```text
Crie js/98-montador-html.js. Ele é uma parte de logica do app.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 368 — `js/98-montador-padroes-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js`, 3 linhas)

```text
Crie js/98-montador-padroes-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal, linhasDoPadrao, montar, fmt, num, saida, modelos, gravarModelos, pintarModelos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 369 — `js/98-navegador-sk.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js`, 3 linhas)

```text
Crie js/98-navegador-sk.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto, tradTexto, limpa, modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar, favs, pintarFavs, textoAtual, titulo, precisa, pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 370 — `js/98-perito-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js`, 3 linhas)

```text
Crie js/98-perito-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: EMBUTIDO, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, mkData, dataPdf, dataExif, dataIso, difTxt, num.
Ele chamava estes endereços: https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 371 — `js/98-testar-ia-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/testar-ia_html.js`, 3 linhas)

```text
Crie js/98-testar-ia-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: prov, pintarProv, passo, motivo, chamar.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 372 — `js/98-token-pdpj-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js`, 3 linhas)

```text
Crie js/98-token-pdpj-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ler, gravar, noPC, formatarPem, derLen, der, pkcs1para8, bytesDaChave, hasAlgOid, b64u, txt64, chave, gerarToken, copiar, pintarAba, endereco, buscar.
Ele chamava estes endereços: /proxy/pdpj. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 373 — `js/98-transcrever-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js`, 3 linhas)

```text
Crie js/98-transcrever-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao, tipoDe, pintar, transcrever, groq, gemini, texto, baixar.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 374 — `js/98-um-por-um-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/um-por-um_html.js`, 3 linhas)

```text
Crie js/98-um-por-um-html.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: abrir, lerZip, importar, ghTok, b64txt, importarRepo, pega, ligarGH, grupo, desenhar, dir, juntarCaminho, achar, resolver, aliasesDe, calcular, fatiar, cfg.
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 375 — `js/98-nuvem-neon.js` (era `client/public/ferramentas/mini-juridico/js/lib/nuvem-neon.js`, 75 linhas)

```text
Crie js/98-nuvem-neon.js. Ele faz: 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA),.
No app original ele tinha estas funções/partes: traduzir, preparar, upsert, listar, conv, consulta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 376 — `js/98-playground-replit.js` (era `client/public/ferramentas/mini-juridico/js/lib/playground-replit.js`, 251 linhas)

```text
Crie js/98-playground-replit.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, docReact, mdHtml, inl, fechar, docReactViva, documento, doZip, pasta, junta, achar, abrir.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 377 — `js/98-previa-viva.js` (era `client/public/ferramentas/mini-juridico/js/lib/previa-viva.js`, 128 linhas)

```text
Crie js/98-previa-viva.js. Ele faz: AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os arquivos do projeto e monta UMA página que roda sozinha: - CSS (com imagens/fontes de dentro), scripts normais, na ordem do index; - módulos (import/export) que chamam outros módulos — inclusive .ts/.tsx/.jsx;.
No app original ele tinha estas funções/partes: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, bin.
Ele chamava estes endereços: dados/x.json. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 378 — `js/98-receitas-guardar.js` (era `client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js`, 128 linhas)

```text
Crie js/98-receitas-guardar.js. Ele faz: 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico (15/12) ☁️ Nuvem: um arquivo só (receitas/minhas-receitas.json) no SEU repositório PRIVADO do GitHub (sk-dados), o mesmo do "☁️ Repositório" dos apps. Qualquer app puxa as mesmas receitas. Mandar e puxar SOMAM: nada some. 📋 Copiar · 📤 Compartilhar · ⬇ Baixar: para quando o celular não deixa baixar.
No app original ele tinha estas funções/partes: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho, baixar, compartilhar, painel, nomeArq.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 379 — `js/98-receitas-leitor.js` (era `client/public/ferramentas/mini-juridico/js/lib/receitas-leitor.js`, 113 linhas)

```text
Crie js/98-receitas-leitor.js. Ele faz: receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o .json do AI Studio · JSON "torto" da Monica/Claude (com ```json, comentários, vírgula sobrando, aspas curvas, {"receitas":[…]}, "script"/ "codigo"/"content" no lugar de "code") · texto com vários ```python ··· ```.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 380 — `js/98-receitas-prontas.js` (era `client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js`, 12 linhas)

```text
Crie js/98-receitas-prontas.js. Ele faz: AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pedir_chave, http, escolher_modelo, perguntar_ia, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 381 — `js/98-reconhecer.js` (era `client/public/ferramentas/mini-juridico/js/lib/reconhecer.js`, 126 linhas)

```text
Crie js/98-reconhecer.js. Ele faz: ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Recebe QUALQUER coisa que veio dos seus apps e diz sozinho O QUE É e PARA ONDE VAI: - backup do Meu Chat (.json) · backup do SK Jurídico HTML / Assistente Jurídico (.json) - o "⬇ backup" do 🗄 Banco (todas as tabelas) ou o próprio banco lido direto (Neon).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 382 — `js/98-saldo-comum.js` (era `client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 383 — `js/98-segredos.js` (era `client/public/ferramentas/mini-juridico/js/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service" + "_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service" + "_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 384 — `js/98-sk-backup.js` (era `client/public/ferramentas/mini-juridico/js/lib/sk-backup.js`, 192 linhas)

```text
Crie js/98-sk-backup.js. Ele faz: 💾 SK BACKUP + ♻️ RESTAURADOR (17/12) — o mesmo no Jurídico, no Mini SK e onde precisar • 💾 Guardar: escolha arquivos (do celular ou do PC) → vão num .zip para o SEU GitHub PRIVADO (repositório sk-dados, pasta backups/). Não enche o aparelho. Arquivo grande vai em partes. • ☁️ Meus backups: lista o que está guardado → 👁 ver → ⬇ baixar tudo ou só um arquivo.
No app original ele tinha estas funções/partes: cfg, salvarCfg, esc, tam, b64, unb64, repo, porArquivo, pegarArquivo, guardar, listar, abrirBackup, arquivosDoJSON, ext, visita, reconhecer, montar, pintaTk.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 385 — `js/98-nuvem-embutida.js` (era `client/public/ferramentas/mini-juridico/js/nuvem-embutida.js`, 11 linhas)

```text
Crie js/98-nuvem-embutida.js. Ele faz: ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave publishable) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 386 — `js/98-tema.js` (era `client/public/ferramentas/mini-juridico/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 387 — `js/98-voz-francisco.js` (era `client/public/ferramentas/mini-juridico/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 388 — `js/98-datajud.js` (era `client/public/ferramentas/mini-juridico/netlify/functions/datajud.js`, 14 linhas)

```text
Crie js/98-datajud.js. Ele faz: 📡 Ponte do DataJud (CNJ) — a API pública não deixa ser chamada direto do navegador (CORS); esta função do Netlify chama por você. Chave PÚBLICA do CNJ (a mesma para todo mundo, divulgada na página da API Pública). Se o CNJ trocar, defina DATAJUD_KEY no Netlify.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/api_publica_. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 389 — `js/98-plano-b.js` (era `client/public/plano-b.js`, 347 linhas)

```text
Crie js/98-plano-b.js. Ele faz: 🧩 PLANO B do SK Jurídico (28/10 · 18/12: qualquer chave, ler PDF/Word, Word ABNT, DataJud) — feito pelo Mini SK / Claude. Quando o SERVIDOR do jurídico não responde (APK, PWA, abrir pelo index, ou o servidor desligou), a própria tela responde: • guarda tudo NO APARELHO (IndexedDB "sk-juridico-plano-b");.
No app original ele tinha estas funções/partes: banco, ler, gravar, json, uid, neonUrl, neonSql, tabela, garantir, neonCrud, lerColecao, provedorDa, todasChaves, escolherIA, streamIA, chaveGemini, sistema, ementasTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 390 — `js/98-sk-porteiro.js` (era `client/public/sk-porteiro.js`, 316 linhas)

```text
Crie js/98-sk-porteiro.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 391 — `js/98-use-mobile.js` (era `client/src/hooks/use-mobile.tsx`, 20 linhas)

```text
Crie js/98-use-mobile.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: useIsMobile, onChange.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 392 — `js/98-use-toast.js` (era `client/src/hooks/use-toast.ts`, 192 linhas)

```text
Crie js/98-use-toast.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: genId, addToRemoveQueue, dispatch, toast, update, dismiss, useToast.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 393 — `js/98-chaves.js` (era `client/src/lib/chaves.ts`, 65 linhas)

```text
Crie js/98-chaves.js. Ele faz: 🔑 Chave própria: reconhece QUALQUER chave pelo começo dela (prefixo). Se um dia mudarem o começo das chaves (igual o Claude mudou), cadastre o novo prefixo na tela (🔑 → ✏️ Prefixos) — fica guardado no aparelho, sem mexer no código.
No app original ele tinha estas funções/partes: lerExtras, gravarExtras, extrasParaTexto, textoParaExtras, detectar, aplicarChave, listarModelos, migrar.
O original usava as bibliotecas @shared/modelos-ia: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models?pageSize=200. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 394 — `js/98-legal-formatter.js` (era `client/src/lib/legal-formatter.ts`, 131 linhas)

```text
Crie js/98-legal-formatter.js. Ele faz: Converts AI-generated plain text (legal documents) to properly formatted HTML following ABNT standards for legal documents. BUG FIX #4 & #5: The original app set plain text directly into TipTap which would make it all one block. This function properly converts each paragraph.
No app original ele tinha estas funções/partes: properly, plainTextToLegalHtml, escapeHtml, StreamingLegalFormatter.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 395 — `js/98-queryclient.js` (era `client/src/lib/queryClient.ts`, 76 linhas)

```text
Crie js/98-queryclient.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: resolveUrl, buscar, throwIfResNotOk, apiRequest.
O original usava as bibliotecas @tanstack/react-query: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 396 — `js/98-sync-storage.js` (era `client/src/lib/sync-storage.ts`, 271 linhas)

```text
Crie js/98-sync-storage.js. Ele faz: SyncStorage — Persistência local robusta Usa IndexedDB como armazenamento primário e localStorage como fallback. Garante que nenhum dado é perdido mesmo sem conexão.
No app original ele tinha estas funções/partes: openDb, initSyncStorage.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 397 — `js/98-utils.js` (era `client/src/lib/utils.ts`, 7 linhas)

```text
Crie js/98-utils.js. Ele é uma parte de logica do app.
O original usava as bibliotecas clsx, tailwind-merge: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 398 — `js/98-app.js` (era `client/src/App.tsx`, 181 linhas)

```text
Crie js/98-app.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ErrorBoundary, PageLoader, Router, App.
Ele usa o que já foi criado em: js/98-queryclient.js (pelo APP).
O original usava as bibliotecas react, wouter, @tanstack/react-query, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/auth/check. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 399 — `js/98-drizzle-config.js` (era `drizzle.config.ts`, 9 linhas)

```text
Crie js/98-drizzle-config.js. Ele faz: Cria as tabelas no seu banco (Neon ou Supabase): coloque o endereço em DATABASE_URL e rode  npm run banco (ou só cole o endereço em Configurações → Banco de dados, dentro do app).
O original usava as bibliotecas drizzle-kit, fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 400 — `js/98-antigo-preload.js` (era `electron/antigo-preload.js`, 61 linhas)

```text
Crie js/98-antigo-preload.js. Ele faz: SK Jurídico — Preload Electron Expõe APIs seguras para o renderer via contextBridge.
O original usava as bibliotecas electron, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 401 — `js/98-main-antigo-1-7-0.js` (era `electron/main-antigo-1.7.0.js`, 335 linhas)

```text
Crie js/98-main-antigo-1-7-0.js. Ele faz: SK Jurídico IA — Electron Main Process Versão: 1.7.0 Inicia o backend Express e abre a janela do app. Funciona 100% offline — sem dependência de Replit ou internet (exceto para a IA).
No app original ele tinha estas funções/partes: getResourcePath, startApiServer, waitForApi, check, createWindow, buildMenu, showAbout, createTray.
O original usava as bibliotecas electron, electron-updater, path, child_process, http, fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 402 — `js/98-voz.js` (era `electron/voz.cjs`, 85 linhas)

```text
Crie js/98-voz.js. Ele faz: 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python). Liga sozinha junto com o programa, em http://127.0.0.1:7790 — o mesmo endereço do voz-francisco.py, então os apps (Meu Chat, Assistente Jurídico…) usam igualzinho: ⚙️ → Voz → 🗣 Francisco. Usa a voz do Microsoft Edge (pacote msedge-tts). Precisa de internet. Só aceita pedidos deste PC.
No app original ele tinha estas funções/partes: umAudio, falar, vozes, cabecalhos, json, ligar.
O original usava as bibliotecas http, msedge-tts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 403 — `js/98-permissoes-android.js` (era `ferramentas/permissoes-android.cjs`, 27 linhas)

```text
Crie js/98-permissoes-android.js. Ele faz: 🔓 Coloca o KIT COMPLETO de autorizações no APK (o GitHub roda isto antes de montar). Ficam de fora só SMS, ligações e contatos: com elas o Play Protect bloqueia o APK.
O original usava as bibliotecas fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 404 — `js/98-voltar-android.js` (era `ferramentas/voltar-android.cjs`, 33 linhas)

```text
Crie js/98-voltar-android.js. Ele faz: ⬅ Botão VOLTAR do celular dentro do APK: volta a página DENTRO do app (como no navegador). Na primeira página, em vez de fechar e perder tudo, o app só vai para o fundo (continua do mesmo jeito quando você volta). O GitHub roda isto depois do "npx cap add android".
No app original ele tinha estas funções/partes: achar, MainActivity.
O original usava as bibliotecas fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 405 — `js/98-iniciar.js` (era `iniciar.mjs`, 32 linhas)

```text
Crie js/98-iniciar.js. Ele faz: ⚖️ npm run dev — liga o SK Jurídico inteiro com UM comando: o SERVIDOR (8080) e a TELA (5173), juntos. Abra http://localhost:5173 Sem banco, salva no arquivo sk-juridico-local-data.json (aqui na pasta).
No app original ele tinha estas funções/partes: ligar, escrever, responde, parar.
O original usava as bibliotecas child_process, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 406 — `js/98-modelos-ia.js` (era `shared/modelos-ia.ts`, 39 linhas)

```text
Crie js/98-modelos-ia.js. Ele faz: 🤖 Nomes dos modelos de IA num lugar só (15/11). Quando o Google ou a Anthropic mudarem os nomes, troque AQUI (ou na tela: 🔑 Chave própria → 🔄 Ver modelos). No servidor também dá para trocar sem mexer no código: arquivo dados/.env  →  GEMINI_RAPIDO=... / GEMINI_FORTE=... / CLAUDE_MODELO=.
No app original ele tinha estas funções/partes: detectarChave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 407 — `js/98-vite-config.js` (era `vite.config.ts`, 43 linhas)

```text
Crie js/98-vite-config.js. Ele faz: ⚖️ SK Jurídico 1.7.1 (versão simplificada) — a TELA. npm run tela   → abre em http://localhost:5173 (as chamadas /api vão para o servidor na 8080) npm run build  → dist/public (servida pelo próprio servidor).
O original usava as bibliotecas vite, @vitejs/plugin-react, @tailwindcss/vite, path, vite-plugin-singlefile: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 408 — `js/98-mapa-rotas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/mapa-rotas.js`, 3 linhas)

```text
Crie js/98-mapa-rotas.js. Ele faz: Ferramenta do Caça-Bug 2.30 (16/12).
No app original ele tinha estas funções/partes: pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar.
No original isto era SERVIDOR com as rotas GET /api/x. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 409 — `js/98-raiox-projetos.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/raiox-projetos.js`, 3 linhas)

```text
Crie js/98-raiox-projetos.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X de Projetos (1).html.
No app original ele tinha estas funções/partes: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret, stripJsonComments, parseJsonLoose, dirOf.
O original usava as bibliotecas @neondatabase/serverless, express, @workspace/db, mammoth, react, vite, path, @replit/vite-plugin-runtime-error-modal: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /api/ementas, POST /api/ementas, POST /api/documentos, POST /api/importar, POST /api/ai/stream. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: /api/documentos, /api/ementas/${id}, /api/export/docx, /api/ai/stream. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 410 — `js/98-mapa-rotas.js` (era `client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html`, 220 linhas)

```text
Crie js/98-mapa-rotas.js. Ele faz: Mapa de Rotas — 🧭 Mapa de Rotas🌙.
No app original ele tinha estas funções/partes: pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar.
No original isto era SERVIDOR com as rotas GET /api/x, POST /api/x. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: /api/x. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 411 — `js/98-mapa-rotas-html.js` (era `client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js`, 3 linhas)

```text
Crie js/98-mapa-rotas-html.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar.
No original isto era SERVIDOR com as rotas GET /api/x. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 412 — `js/98-cacador-erros.js` (era `server/cacador-erros.ts`, 62 linhas)

```text
Crie js/98-cacador-erros.js. Ele faz: 🐞 Caçador de erros — lado do SERVIDOR (só observa; não muda o funcionamento) - guarda os últimos erros do servidor (com a ROTA e o MOTIVO de verdade) - também grava em erros-servidor.log (na pasta de onde o servidor roda) - GET /api/_erros → a tela (botão 🐞) mostra junto com os erros dela.
No app original ele tinha estas funções/partes: esconder, texto, anotarErro, ligarCacador.
O original usava as bibliotecas async_hooks, fs, path, express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /api/_erros, DELETE /api/_erros. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 413 — `js/98-file-storage.js` (era `server/file-storage.ts`, 328 linhas)

```text
Crie js/98-file-storage.js. Ele faz: SK Jurídico — FileStorage: armazenamento local em arquivo JSON Ativado automaticamente quando DATABASE_URL não está configurado ou quando ELECTRON_MODE=1 ou LOCAL_MODE=1. Persiste todos os dados em ./sk-juridico-local-data.json — sem PostgreSQL,.
No app original ele tinha estas funções/partes: getDataFilePath, FileStorage.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas fs, path, crypto: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 414 — `js/98-gemini-ponte.js` (era `server/gemini-ponte.ts`, 140 linhas)

```text
Crie js/98-gemini-ponte.js. Ele faz: Ponte do Gemini — chave nova "AQ." (e a antiga "AIza"). O Google trocou o formato das chaves (2026): as novas começam com "AQ." e são RECUSADAS no caminho "compatível com OpenAI" (…/v1beta/openai/…) quando vão como "Authorization: Bearer". No caminho próprio do Gemini elas funcionam.
No app original ele tinha estas funções/partes: partes, corpoNativo, erroOpenAI, chat, pedaco, modelos.
Ele usa o que já foi criado em: js/98-modelos-ia.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 415 — `js/98-gemini-reserva.js` (era `server/gemini-reserva.ts`, 37 linhas)

```text
Crie js/98-gemini-reserva.js. Ele faz: 🛟 Reserva do Gemini (15/11): se o Google tirar um modelo do ar (erro 404 / NOT_FOUND), tenta o próximo nome da lista GEMINI_RESERVA e GUARDA o que funcionou para as próximas vezes. Assim o jurídico não para de funcionar quando o Google muda os nomes.
No app original ele tinha estas funções/partes: sumiu, comReserva.
Ele usa o que já foi criado em: js/98-modelos-ia.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 416 — `js/98-logger.js` (era `server/lib/logger.ts`, 21 linhas)

```text
Crie js/98-logger.js. Ele é uma parte de servidor do app.
O original usava as bibliotecas pino: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 417 — `js/98-server.js` (era `server/index.ts`, 20 linhas)

```text
Crie js/98-server.js. Ele é uma parte de servidor do app.
Ele usa o que já foi criado em: js/98-logger.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 418 — `js/98-local-config.js` (era `server/local-config.ts`, 176 linhas)

```text
Crie js/98-local-config.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: detectKeyProvider, readLocalConfig, writeLocalConfig, getLocalConfig, setLocalConfig, isConfigKey, applyLocalConfigToEnv.
O original usava as bibliotecas fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 419 — `js/98-jwt-auth.js` (era `server/middleware/jwt-auth.ts`, 64 linhas)

```text
Crie js/98-jwt-auth.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: getJwtSecret, signToken, verifyToken, extractToken, requireJwt, optionalJwt, requireAdmin.
O original usava as bibliotecas express, jsonwebtoken: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 420 — `js/98-ai.js` (era `server/routes/ai.ts`, 834 linhas)

```text
Crie js/98-ai.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: GoogleGenAI, sanitizeKey, autoDetectProvider, truncateChatHistory, geminiStreamWithKey, geminiStreamMessagesWithKey, openAiCompatStream, getGeminiCredentials, getUserGeminiKey.
Ele usa o que já foi criado em: js/98-modelos-ia.js, js/98-gemini-reserva.js (pelo APP).
O original usava as bibliotecas express, @google/genai, openai: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /ai/process, POST /ai/refine, POST /code-assistant, POST /voice-chat, POST /demo-key-test, POST /ai-usage-credit. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: ${url.replace(/\/chat\/completions\/?$/, , https://api.perplexity.ai/chat/completions, ${cUrl.replace(/\/$/, , ${testUrl}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 421 — `js/98-assinatura.js` (era `server/routes/assinatura.ts`, 277 linhas)

```text
Crie js/98-assinatura.js. Ele faz: Assinatura Digital — BirdID + VIDaaS + A1/A3 (ITI) BirdID é uma plataforma de certificado digital em nuvem do grupo Soluti. Documentação: https://birdid.com.br/desenvolvedores POST /api/assinatura/birdid/token        — Autoriza usuário BirdID (OAuth2).
No app original ele tinha estas funções/partes: getBirdIdConfig, getVidaasConfig, sha256.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, crypto, drizzle-orm: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /assinatura/hash, POST /assinatura/birdid/authorize, POST /assinatura/birdid/token, GET /assinatura/birdid/certificado, POST /assinatura/birdid/assinar, POST /assinatura/vidaas/authorize, GET /assinatura/lista, POST /assinatura/verificar, GET /assinatura/config/status. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: ${BIRDID_BASE}/oauth/token, ${BIRDID_BASE}/certificate, ${BIRDID_BASE}/sign/hash. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 422 — `js/98-auth-jwt.js` (era `server/routes/auth-jwt.ts`, 232 linhas)

```text
Crie js/98-auth-jwt.js. Ele faz: Auth JWT — Autenticação multi-usuário com JWT POST /api/auth/escritorio/registro — Cria escritório + admin POST /api/auth/escritorio/login   — Login com username/senha → JWT POST /api/auth/escritorio/usuario — Adiciona usuário ao escritório (admin only).
No app original ele tinha estas funções/partes: hashPassword, verifyPassword, sanitize.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, crypto, util, drizzle-orm: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /auth/escritorio/registro, POST /auth/escritorio/login, POST /auth/escritorio/refresh, POST /auth/escritorio/logout, GET /auth/escritorio/perfil, PUT /auth/escritorio/perfil, GET /auth/escritorio/usuarios, POST /auth/escritorio/usuario, DELETE /auth/escritorio/usuario/:id, GET /auth/escritorio/check. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 423 — `js/98-colaborativo.js` (era `server/routes/colaborativo.ts`, 262 linhas)

```text
Crie js/98-colaborativo.js. Ele faz: SK Jurídico v1.6.0 — Modo Colaborativo (SSE + REST) Permite que múltiplos advogados editem o mesmo documento em tempo real. Usa Server-Sent Events (SSE) para push de atualizações sem WebSocket. Rotas:.
No app original ele tinha estas funções/partes: broadcast, roomToPublic.
O original usava as bibliotecas express, crypto: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /collab/rooms, POST /collab/rooms, GET /collab/rooms/:id, POST /collab/rooms/:id/join, POST /collab/rooms/:id/update, POST /collab/rooms/:id/cursor, GET /collab/rooms/:id/events, GET /collab/rooms/:id/history, DELETE /collab/rooms/:id/leave. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 424 — `js/98-compat.js` (era `server/routes/compat.ts`, 252 linhas)

```text
Crie js/98-compat.js. Ele faz: 🔧 compat.ts — rotas que a TELA do 1.7 chama e que o servidor do 1.7 não tinha (achadas pelo 🧭 Mapa de Rotas do Mini SK, 28/10). Trazidas da versão consertada que funcionava (Jurídico COMPLETO / Mini SK, 20/10). - /processos            → o Painel de Processos chama assim; o servidor só tinha.
No app original ele tinha estas funções/partes: lerLista, gravarLista, getDjenConfig, saveDjenConfig, gerarTokenJwt, obterToken, buscarPublicacoesDJEN, parseData, fmt, extrairDadosSessao, normalizarProcesso, dadosSimulados, addLog, salvarExec.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, crypto, jsonwebtoken: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /processos, GET /processos/:id, POST /processos, PATCH /processos/:id, DELETE /processos/:id, GET /djen/config, PUT /djen/config, POST /djen/gerar-token, GET /djen/clientes, POST /djen/clientes, DELETE /djen/clientes/:id, GET /djen/publicacoes, GET /djen/execucoes, POST /djen/executar, POST /tramitacao/sync-publicacoes. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: ${DJEN_URL}?pagina=${pagina}&itensPorPagina=20, ${TRAMITACAO_BASE}${ep}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 425 — `js/98-crud.js` (era `server/routes/crud.ts`, 247 linhas)

```text
Crie js/98-crud.js. Ele é uma parte de servidor do app.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /snippets, GET /snippets/:id, POST /snippets, PATCH /snippets/:id, DELETE /snippets/:id, GET /custom-actions, POST /custom-actions, PATCH /custom-actions/:id, DELETE /custom-actions/:id, GET /ementas, POST /ementas, PATCH /ementas/:id, DELETE /ementas/:id, GET /ai-history, POST /ai-history, DELETE /ai-history/:id, DELETE /ai-history, GET /prompt-templates, POST /prompt-templates, PATCH /prompt-templates/:id, DELETE /prompt-templates/:id, GET /doc-templates, POST /doc-templates, PATCH /doc-templates/:id, DELETE /doc-templates/:id, GET /processos-monitorados, POST /processos-monitorados, PATCH /processos-monitorados/:id, DELETE /processos-monitorados/:id, POST /share/parecer. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 426 — `js/98-drive-sync.js` (era `server/routes/drive-sync.ts`, 274 linhas)

```text
Crie js/98-drive-sync.js. Ele faz: Google Drive Sync — Sincronização completa de documentos POST /api/drive/upload           — Upload documento para Drive GET  /api/drive/listar           — Lista arquivos na pasta configurada GET  /api/drive/download/:fileId — Baixa conteúdo do arquivo.
No app original ele tinha estas funções/partes: getDriveConfig, refreshAccessToken, driveRequest.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, crypto, drizzle-orm: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /drive/upload, GET /drive/listar, GET /drive/download/:fileId, DELETE /drive/arquivo/:fileId, POST /drive/sync/push, POST /drive/oauth/refresh, GET /drive/sync/status, GET /drive/config/status. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: ${req.protocol}://${req.get(. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 427 — `js/98-extra.js` (era `server/routes/extra.ts`, 1154 linhas)

```text
Crie js/98-extra.js. Ele faz: Extra routes migrated from ZIP2/routes.ts Covers: JWT, DataJud queries, Corporativo, PDPJ, CNJ, code/run, previdenciario, pesquisa/oab, djen, export/word, export/word-with-template, doc-templates/upload-docx, tramitacao proxy, settings/:key.
No app original ele tinha estas funções/partes: detectTribunalFromNumber, formatPemKey, generatePdpjToken, pdpjFetch, tentar, parseInlineRuns, htmlToDocxParagraphs, substituiVariaveis, pad, tramFetch.
Ele usa o que já foi criado em: js/98-modelos-ia.js, js/98-gemini-reserva.js, js/15-db.js (pelo APP).
O original usava as bibliotecas express, jsonwebtoken, multer, mammoth, docx, child_process, fs, path, os, util, @google/genai, jsdom, adm-zip: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /jwt/generate, GET /jwt/status, GET /datajud/tribunais, POST /datajud/consulta, POST /datajud/consulta-oab, GET /corporativo/advogado/cpf/:cpf, GET /corporativo/advogado/oab/:uf/:inscricao, GET /corporativo/magistrados/:tribunal, GET /pdpj/status, POST /pdpj/test-connection, POST /pdpj/comunicacoes, POST /pdpj/representados, POST /pdpj/habilitacao, POST /pdpj/pessoa, POST /cnj/comunicacoes, POST /code/run, POST /previdenciario/extrair, GET /pesquisa/oab, GET /pesquisa/processo, GET /djen/config, POST /djen/gerar-token, POST /export/word, POST /template/vars/preview, GET /template/vars/lista, POST /export/word-with-template, POST /doc-templates/upload-docx, GET /tramitacao/test, GET /tramitacao/clientes, POST /tramitacao/clientes, GET /tramitacao/clientes/:id. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: ${CORPORATIVO_BASE}/advogado/oab/${cpf}, ${CORPORATIVO_BASE}/advogado/oab/${uf.toUpperCase()}/${inscricao.replace(/\D/g, , ${CORPORATIVO_BASE}/magistrado?siglaTribunal=${tribunal}, ${prevUrl.replace(/\/$/, , https://api-publica.datajud.cnj.jus.br/${alias}/_search, https://api.dje.tjmg.jus.br/auth/login, ${TRAMITACAO_BASE}${path}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 428 — `js/98-health.js` (era `server/routes/health.ts`, 11 linhas)

```text
Crie js/98-health.js. Ele é uma parte de servidor do app.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /healthz. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 429 — `js/98-routes.js` (era `server/routes/index.ts`, 41 linhas)

```text
Crie js/98-routes.js. Ele é uma parte de servidor do app.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 430 — `js/98-integracoes.js` (era `server/routes/integracoes.ts`, 504 linhas)

```text
Crie js/98-integracoes.js. Ele faz: Integrações com sistemas jurídicos externos: e-SAJ, PROJUDI, SEEU, Eproc, PJud, PDPJ, CNJ Unificado Cada sistema requer credenciais configuradas pelo usuário. As credenciais são armazenadas via storage.setSetting() — nunca em env vars.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /integracoes/status, POST /integracoes/credenciais, DELETE /integracoes/credenciais/:sistema, POST /integracoes/esaj/consulta, POST /integracoes/projudi/consulta, POST /integracoes/eproc/consulta, POST /integracoes/pjud/consulta, POST /settings/key-detect, GET /integracoes/sistemas, POST /integracoes/stf/buscar, POST /integracoes/stj/buscar, POST /integracoes/tjsp/processo, POST /integracoes/tst/buscar. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 431 — `js/98-jurisprudencia.js` (era `server/routes/jurisprudencia.ts`, 349 linhas)

```text
Crie js/98-jurisprudencia.js. Ele é uma parte de servidor do app.
Ele usa o que já foi criado em: js/98-modelos-ia.js, js/98-gemini-reserva.js (pelo APP).
O original usava as bibliotecas express, @google/genai, openai: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /jurisprudencia/tribunais, POST /jurisprudencia/buscar, POST /jurisprudencia/processo, POST /jurisprudencia/buscar-ia. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 432 — `js/98-ollama.js` (era `server/routes/ollama.ts`, 83 linhas)

```text
Crie js/98-ollama.js. Ele faz: 🦙 Ollama — IA grátis rodando no PRÓPRIO computador (ou no Termux do celular). O servidor do jurídico fala com ele em http://127.0.0.1:11434 (sem chave, sem internet). Rotas: GET  /api/ollama/status         → está ligado? quais modelos tem?.
No app original ele tinha estas funções/partes: comTempo, status.
O original usava as bibliotecas express, child_process, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /ollama/status, POST /ollama/ligar, POST /ollama/baixar. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 433 — `js/98-pje.js` (era `server/routes/pje.ts`, 211 linhas)

```text
Crie js/98-pje.js. Ele faz: PJe — Processo Judicial Eletrônico Consulta de processos via API pública e WebService SOAP GET /api/pje/consulta/:numero     — Consulta processo por número CNJ POST /api/pje/consulta            — Busca por parâmetros.
No app original ele tinha estas funções/partes: detectarTribunal, stateCode, trf, consultarDataJud.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /pje/consulta/:numero, POST /pje/consulta, GET /pje/movimentos/:numero, GET /pje/tribunais, GET /pje/config/status. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/${index}/_search, ${endpoint.restUrl}/processos?numeroProcesso=${encodeURIComponent(numero)}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 434 — `js/98-prazos.js` (era `server/routes/prazos.ts`, 249 linhas)

```text
Crie js/98-prazos.js. Ele faz: Prazos processuais + Push Notifications FCM GET    /api/prazos              — Lista prazos POST   /api/prazos              — Cria prazo PUT    /api/prazos/:id          — Atualiza prazo.
No app original ele tinha estas funções/partes: getFcmConfig, sendFcmNotification, sendFcmToAll, semBanco, lerLocal, gravarLocal, checkPrazosAndNotify.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, drizzle-orm: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /prazos, GET /prazos/alertas, POST /prazos, PUT /prazos/:id, PUT /prazos/:id/status, DELETE /prazos/:id, POST /prazos/fcm/token, DELETE /prazos/fcm/token, POST /prazos/fcm/test. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: https://fcm.googleapis.com/fcm/send. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 435 — `js/98-settings.js` (era `server/routes/settings.ts`, 603 linhas)

```text
Crie js/98-settings.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: sanitizeKey, flushBlock, isSensitive, maskValue, localCfg.
O original usava as bibliotecas express, child_process, util, fs, docx, pg: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /auth/check, POST /auth/login, POST /auth/logout, GET /settings/ai-config, PUT /settings/ai-config, GET /settings/system-status, PUT /settings/app-password, POST /settings/database-reconnect, GET /demo-key-status, GET /demo-key-config, POST /demo-key-config, GET /perplexity-key-status, POST /tts, POST /export/docx, GET /ai-usage-summary, POST /git-push, GET /settings/db-status, POST /settings/db-test, POST /settings/db-init, GET /settings/app-info, GET /settings/env-list, POST /settings/env-set, POST /settings/db-query, POST /settings/db-query-admin, GET /settings/db-describe/:table, POST /settings/drive-upload. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart&fields=id,name,webViewLink. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 436 — `js/98-status.js` (era `server/routes/status.ts`, 196 linhas)

```text
Crie js/98-status.js. Ele faz: Status e Health Check Estendido GET /api/status           — Status completo de todos os serviços GET /api/health           — Health check simples (200 OK) GET /api/status/ia        — Status de todos os provedores de IA.
No app original ele tinha estas funções/partes: uptimeFormatted, checkProvider.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas express, drizzle-orm: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /health, GET /status, GET /status/ia, GET /status/banco, GET /status/integracoes. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/, https://apiv2.birdid.com.br/, https://www.googleapis.com/, https://fcm.googleapis.com/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 437 — `js/98-upload.js` (era `server/routes/upload.ts`, 587 linhas)

```text
Crie js/98-upload.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: cleanHtml, extractRtf, extractOdt, extractEpub, ocrImageWithVision, extractTextFromPDF.
O original usava as bibliotecas express, multer, mammoth, path, html-entities, adm-zip, pdfjs-dist, url, module, tesseract.js, openai, fs, os, child_process, util: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas POST /upload/extract-text, POST /extract-text, POST /import/url, POST /import-url, POST /upload/transcribe, POST /upload/ocr. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: https://vision.googleapis.com/v1/images:annotate?key=${apiKey}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 438 — `js/98-storage.js` (era `server/storage.ts`, 282 linhas)

```text
Crie js/98-storage.js. Ele é uma parte de servidor do app.
No app original ele tinha estas funções/partes: reconnectDb, DatabaseStorage, uid, MemoryStorage, checkDbAndInitStorage.
Ele usa o que já foi criado em: js/15-db.js (pelo APP).
O original usava as bibliotecas drizzle-orm, pg: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 439 — `js/98-404.js` (era `client/404.html`, 55 linhas)

```text
Crie js/98-404.js. Ele faz: SK Jurídico — Assistente IA.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 440 — `js/98-client.js` (era `client/index.html`, 55 linhas)

```text
Crie js/98-client.js. Ele faz: SK Jurídico — Assistente IA.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 441 — `js/98-calculadora-sentenca.js` (era `client/public/ferramentas/calculadora-sentenca.html`, 514 linhas)

```text
Crie js/98-calculadora-sentenca.js. Ele faz: Calculadora da Sentença — Memória de cálculo.
No app original ele tinha estas funções/partes: num, brl, pct, ymDe, ymMais, ymLista, ymBR, dataBR, mesesEntre, esc, lerTela, porNaTela, salvar, carregar, mostrarCaixas, codigoJuros, pintarDados, periodo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 442 — `js/98-colador.js` (era `client/public/ferramentas/colador.html`, 797 linhas)

```text
Crie js/98-colador.js. Ele faz: Colador de Links — 🔗 Colador de Links.
No app original ele tinha estas funções/partes: uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar, pintarListas, caixaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 443 — `js/98-colecionador.js` (era `client/public/ferramentas/colecionador.html`, 1672 linhas)

```text
Crie js/98-colecionador.js. Ele faz: Colecionador de Comandos.
No app original ele tinha estas funções/partes: req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar, cartao, lembrete.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 444 — `js/98-comparador.js` (era `client/public/ferramentas/comparador.html`, 389 linhas)

```text
Crie js/98-comparador.js. Ele faz: Comparador de Versões — ⚖️ Comparador de Versões.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 445 — `js/98-juntador.js` (era `client/public/ferramentas/juntador.html`, 437 linhas)

```text
Crie js/98-juntador.js. Ele faz: Juntador de Arquivos — 🧩 Juntador de Arquivos.
No app original ele tinha estas funções/partes: esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32, escreverZip, textoDocx.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 446 — `js/98-laboratorio.js` (era `client/public/ferramentas/laboratorio.html`, 823 linhas)

```text
Crie js/98-laboratorio.js. Ele faz: Laboratório HTML — Advocacia Previdenciária.
No app original ele tinha estas funções/partes: separar, ler, cssDosAjustes, regra, completo, guardar, caminho, limpo, info, marcar, pagina, quemE, hex, transparente, num, montar, carregar, enviar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 447 — `js/98-meu-chat.js` (era `client/public/ferramentas/meu-chat/index.html`, 173 linhas)

```text
Crie js/98-meu-chat.js. Ele faz: Meu Chat.
Ele usa o que já foi criado em: js/35-base.js, js/40-banco.js, js/45-online.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-nuvem-neon.js, js/50-nuvem.js, js/55-aovivo.js, js/60-entrada.js, js/65-ver-nuvem.js, js/70-provedores.js, js/75-memoria.js, js/80-contextos.js, js/85-guia.js, js/90-jeito.js, js/98-saldo-comum.js, js/91-gasto.js, js/93-limpo.js, js/98-voz-conversa.js, js/95-voz-conversa.js, js/92-arquivos.js, js/98-playground-replit.js, js/94-codigos.js, js/96-qr.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-ferramentas-lista.js, js/98-mesa.js, js/97-voz.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-cofre-arquivo.js, js/98-kits-terminal.js, js/98-kits.js, js/98-repo-terminal.js, js/98-guia-versoes.js, js/98-guia-maikon.js, js/98-config.js, js/98-cofre.js, js/98-reconhecer.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 448 — `js/98-ai-studio.js` (era `client/public/ferramentas/mini-juridico/ferramentas/ai-studio/index.html`, 1955 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar, normMemory.
Ele usa o que já foi criado em: js/98-segredos.js, js/98-pc-extras.js, js/98-pc-acoes.js, js/98-zip-indice.js, js/98-ponte-pai.js, js/98-baixar-seguro.js, js/98-previa-viva.js, js/98-rodar-projeto.js, js/98-editor-projeto.js, js/98-github-projeto.js, js/98-economico.js, js/98-saldo-comum.js, js/98-pacotes.js, js/98-voz-conversa.js, js/98-voz-ais.js, js/98-sk-repo.js, js/98-repo-ais.js, js/98-conversa-celular.js, js/98-partes-juntar.js, js/98-celular-firme.js, js/98-terminal-chat.js, js/98-receitas-prontas.js, js/98-receitas-leitor.js, js/98-md-vivo.js, js/98-receitas-guardar.js, js/98-receitas.js, js/98-ferramentas-extras.js, js/98-juridico-motor.js, js/98-modo-juridico.js, js/98-tela-compacta.js, js/98-kits-terminal.js, js/98-ais-tudo.js, js/98-terminal-claro.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 449 — `js/98-banco-neon.js` (era `client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 450 — `js/98-ai-studio.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-studio/index.html`, 1955 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar, normMemory.
Ele usa o que já foi criado em: js/98-segredos.js, js/98-pc-extras.js, js/98-pc-acoes.js, js/98-zip-indice.js, js/98-ponte-pai.js, js/98-baixar-seguro.js, js/98-previa-viva.js, js/98-rodar-projeto.js, js/98-editor-projeto.js, js/98-github-projeto.js, js/98-economico.js, js/98-saldo-comum.js, js/98-pacotes.js, js/98-voz-conversa.js, js/98-voz-ais.js, js/98-sk-repo.js, js/98-repo-ais.js, js/98-conversa-celular.js, js/98-partes-juntar.js, js/98-celular-firme.js, js/98-terminal-chat.js, js/98-receitas-prontas.js, js/98-receitas-leitor.js, js/98-md-vivo.js, js/98-receitas-guardar.js, js/98-receitas.js, js/98-ferramentas-extras.js, js/98-juridico-motor.js, js/98-modo-juridico.js, js/98-tela-compacta.js, js/98-kits-terminal.js, js/98-ais-tudo.js, js/98-terminal-claro.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 451 — `js/98-meu-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/meu-chat/index.html`, 173 linhas)

```text
Crie js/98-meu-chat.js. Ele faz: Meu Chat.
Ele usa o que já foi criado em: js/98-base.js, js/98-banco.js, js/98-online.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-nuvem-neon.js, js/98-nuvem.js, js/98-aovivo.js, js/98-entrada.js, js/98-ver-nuvem.js, js/98-provedores.js, js/98-memoria.js, js/98-contextos.js, js/98-guia.js, js/98-jeito.js, js/98-saldo-comum.js, js/98-gasto.js, js/98-limpo.js, js/98-voz-conversa.js, js/98-voz-conversa.js, js/98-arquivos.js, js/98-playground-replit.js, js/98-codigos.js, js/98-qr.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-ferramentas-lista.js, js/98-mesa.js, js/98-voz.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-cofre-arquivo.js, js/98-kits-terminal.js, js/98-kits.js, js/98-repo-terminal.js, js/98-guia-versoes.js, js/98-guia-maikon.js, js/98-config.js, js/98-cofre.js, js/98-reconhecer.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 452 — `js/98-cacabug.js` (era `client/public/ferramentas/mini-juridico/ferramentas/cacabug/index.html`, 128 linhas)

```text
Crie js/98-cacabug.js. Ele faz: Caça-Bug.
No app original ele tinha estas funções/partes: desligar, rol.
Ele usa o que já foi criado em: js/98-zip.js, js/98-projeto.js, js/98-cirurgiao.js, js/98-projeto-lab.js, js/98-analisador-universal.js, js/98-triagem.js, js/98-gerador-eas.js, js/98-raiox.js, js/98-desembrulhar.js, js/98-scanner-pro.js, js/98-analisador-corretor.js, js/98-corretor-auto.js, js/98-cirurgiao-juridico.js, js/98-dependencias.js, js/98-mapeador.js, js/98-dissecador.js, js/98-raiox-projetos.js, js/98-analisador-projeto.js, js/98-comparador-versoes.js, js/98-catalogador.js, js/98-raiox-zip.js, js/98-raiox-pacotes.js, js/98-leitor.js, js/98-dividir-juntar.js, js/98-procurar.js, js/98-preparador.js, js/98-pwa.js, js/98-oficina-v4.js, js/98-caca-sql.js, js/98-playground.js, js/98-chaves.js, js/98-banco-neon.js, js/98-leitor-backup.js, js/98-restaurador.js, js/98-markdown.js, js/98-imagem.js, js/98-tsx-para-html.js, js/98-monta-projeto.js, js/98-juntador-plus.js, js/98-sem-chiclete.js, js/98-destravar-html.js, js/98-limpa-projeto.js, js/98-raio-x-pasta.js, js/98-colecionador-receitas.js, js/98-mapa-rotas.js, js/98-um-por-um.js, js/98-leitor-md.js, js/98-ferramentas.js, js/98-relatorios.js, js/98-comparar.js, js/98-plano-core.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-sk-repo.js, js/98-repo.js, js/98-ia.js, js/98-kits-embutidos.js, js/98-terminal.js, js/98-tema.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 453 — `js/98-calculadora-sentenca.js` (era `client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html`, 1408 linhas)

```text
Crie js/98-calculadora-sentenca.js. Ele faz: Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de Sentença · Geral v25/11-A.
No app original ele tinha estas funções/partes: setClock, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths, ymToLabel, mesNome, numU, anoU, lerTabelaMeses, lerColunasPorMes, tipoTabela, buscarSerie.
Ele chamava estes endereços: https://api.bcb.gov.br/dados/serie/bcdata.sgs., /api/tjmg/fatores?startYear=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 454 — `js/98-colador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/colador.html`, 797 linhas)

```text
Crie js/98-colador.js. Ele faz: Colador de Links — 🔗 Colador de Links.
No app original ele tinha estas funções/partes: uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar, pintarListas, caixaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 455 — `js/98-comunicacoes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html`, 364 linhas)

```text
Crie js/98-comunicacoes.js. Ele faz: Comunicações Processuais — ⚖️ Comunicações Processuais.
No app original ele tinha estas funções/partes: esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, sessao, soDig, lerClientes, cols, contaCli, clienteDo, aviso, blocoRobo, chave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 456 — `js/98-conversor-indices.js` (era `client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html`, 293 linhas)

```text
Crie js/98-conversor-indices.js. Ele faz: Conversor de Índices — Conversor de índices.
No app original ele tinha estas funções/partes: num, ano, mesDe, chave, fmtMes, ler, pos, lerColunasPorMes, proxMes, tipoAuto, converter, saida, grafico, calcular, render, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 457 — `js/98-datajud.js` (era `client/public/ferramentas/mini-juridico/ferramentas/datajud.html`, 166 linhas)

```text
Crie js/98-datajud.js. Ele faz: Processos e Jurisprudência (CNJ) — Processos e jurisprudência.
No app original ele tinha estas funções/partes: esc, ler, gravar, mascara, tribunal, chamar, dataBR, render, ultimaMov, paraBanco, consultar, lista.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/api_publica_. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 458 — `js/98-estudio-historias.js` (era `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html`, 223 linhas)

```text
Crie js/98-estudio-historias.js. Ele faz: Estúdio de Histórias.
Ele usa o que já foi criado em: js/98-base.js, js/98-ia.js, js/98-caso.js, js/98-roteiro.js, js/98-som.js, js/98-voz-ia.js, js/98-voz-clonada.js, js/98-voz.js, js/98-musica.js, js/98-imagens-ia.js, js/98-imagens.js, js/98-video.js, js/98-config.js, js/98-arrumar.js, js/98-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 459 — `js/98-extrator-juridico.js` (era `client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html`, 1069 linhas)

```text
Crie js/98-extrator-juridico.js. Ele faz: Extrator Jurídico — Maikon Caldeira OAB/MG 183712.
No app original ele tinha estas funções/partes: qsa, esc, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider, detectProvider, saveKey, updateKeyHint, iaJuridico, usarJur, callAI, toggleAI, clearAI, openKeyModal, closeKeyModal, addMsg.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model||, ${base}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 460 — `js/98-extrator-regras.js` (era `client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html`, 205 linhas)

```text
Crie js/98-extrator-regras.js. Ele faz: Extrator de Regras — 🧩 Extrator de Regras.
No app original ele tinha estas funções/partes: nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 461 — `js/98-extrator.js` (era `client/public/ferramentas/mini-juridico/ferramentas/extrator.html`, 265 linhas)

```text
Crie js/98-extrator.js. Ele faz: Extrator de Sites — 🛠️ Extrator de Sites.
No app original ele tinha estas funções/partes: esc, LEITOR, hist, salvarHist, renderHist, status, buscar, absoluto, analisar, addRec, extrair, realce, conteudoAba, mostrar, copiar, baixar, nomeBase, CRC.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 462 — `js/98-gerenciador-chaves.js` (era `client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/98-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 463 — `js/98-leitor-md.js` (era `client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html`, 52 linhas)

```text
Crie js/98-leitor-md.js. Ele faz: Leitor MD.
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, mostrar, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 464 — `js/98-limpador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/limpador.html`, 976 linhas)

```text
Crie js/98-limpador.js. Ele faz: Limpador de Processos — Limpador de Processos.
No app original ele tinha estas funções/partes: esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, regrasAtivas, minhasRegras, normLinha, acharRepetidas, nivelLinha, nucleo, desembolar, limparPagina, indexarPecas, montarPecas, textoIndice.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 465 — `js/98-meu-chat.js` (era `client/public/ferramentas/mini-juridico/ferramentas/meu-chat/index.html`, 172 linhas)

```text
Crie js/98-meu-chat.js. Ele faz: Meu Chat.
No app original ele tinha estas funções/partes: desligar, rol.
Ele usa o que já foi criado em: js/98-base.js, js/98-banco.js, js/98-online.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-nuvem-neon.js, js/98-nuvem.js, js/98-aovivo.js, js/98-entrada.js, js/98-ver-nuvem.js, js/98-provedores.js, js/98-memoria.js, js/98-contextos.js, js/98-guia.js, js/98-jeito.js, js/98-saldo-comum.js, js/98-gasto.js, js/98-limpo.js, js/98-voz-conversa.js, js/98-voz-conversa.js, js/98-arquivos.js, js/98-playground-replit.js, js/98-codigos.js, js/98-qr.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-ferramentas-lista.js, js/98-mesa.js, js/98-mesa-kits.js, js/98-voz.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-cofre-arquivo.js, js/98-kits-terminal.js, js/98-kits.js, js/98-repo-terminal.js, js/98-guia-versoes.js, js/98-guia-maikon.js, js/98-config.js, js/98-cofre.js, js/98-reconhecer.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 466 — `js/98-montador-padroes.js` (era `client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html`, 236 linhas)

```text
Crie js/98-montador-padroes.js. Ele faz: Montador de Padrões — 🧩 Montador de Padrões.
No app original ele tinha estas funções/partes: esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal, linhasDoPadrao, montar, fmt, num, saida, modelos, gravarModelos, pintarModelos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 467 — `js/98-montador.js` (era `client/public/ferramentas/mini-juridico/ferramentas/montador.html`, 1011 linhas)

```text
Crie js/98-montador.js. Ele faz: Montador Universal — 🧩 Montador Universal.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 468 — `js/98-navegador-sk.js` (era `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html`, 71 linhas)

```text
Crie js/98-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/98-base.js, js/98-busca.js, js/98-traducao.js, js/98-leitura.js, js/98-pagina.js, js/98-guardar.js, js/98-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 469 — `js/98-perito.js` (era `client/public/ferramentas/mini-juridico/ferramentas/perito.html`, 1142 linhas)

```text
Crie js/98-perito.js. Ele faz: Perito de Metadados — Perito de Metadados.
No app original ele tinha estas funções/partes: EMBUTIDO, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, mkData, dataPdf, dataExif, dataIso, difTxt, num.
Ele chamava estes endereços: https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 470 — `js/98-testar-ia.js` (era `client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html`, 118 linhas)

```text
Crie js/98-testar-ia.js. Ele faz: Testar chave de IA — 🔌 Testar chave de IA.
No app original ele tinha estas funções/partes: prov, pintarProv, passo, motivo, chamar.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 471 — `js/98-token-pdpj.js` (era `client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html`, 204 linhas)

```text
Crie js/98-token-pdpj.js. Ele faz: Consulta PDPJ — chave PEM e token — 🔐 Consulta PDPJ — chave PEM.
No app original ele tinha estas funções/partes: ler, gravar, noPC, formatarPem, derLen, der, pkcs1para8, bytesDaChave, hasAlgOid, b64u, txt64, chave, gerarToken, copiar, pintarAba, endereco, buscar.
Ele chamava estes endereços: /proxy/pdpj. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 472 — `js/98-transcrever.js` (era `client/public/ferramentas/mini-juridico/ferramentas/transcrever.html`, 195 linhas)

```text
Crie js/98-transcrever.js. Ele faz: Transcrever Áudio — 🎙 Transcrever Áudio.
No app original ele tinha estas funções/partes: chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao, tipoDe, pintar, transcrever, groq, gemini, texto, baixar.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 473 — `js/98-um-por-um.js` (era `client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html`, 921 linhas)

```text
Crie js/98-um-por-um.js. Ele faz: SK Um por Um.
No app original ele tinha estas funções/partes: abrir, lerZip, importar, ghTok, b64txt, importarRepo, pega, ligarGH, grupo, desenhar, dir, juntarCaminho, achar, resolver, aliasesDe, calcular, fatiar, cfg.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /api/..., /proxy/ia, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 474 — `js/98-mini-juridico.js` (era `client/public/ferramentas/mini-juridico/index.html`, 110 linhas)

```text
Crie js/98-mini-juridico.js. Ele faz: SK Jurídico HTML.
Ele usa o que já foi criado em: js/98-tema.js, js/98-ia.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-nuvem-neon.js, js/98-conta-neon-embutida.js, js/98-conta-neon.js, js/98-reconhecer.js, js/98-online.js, js/98-nuvem.js, js/98-entrada.js, js/98-banco.js, js/98-saldo-comum.js, js/98-saldo.js, js/98-voz.js, js/98-internet.js, js/98-drive.js, js/98-importar.js, js/98-texto.js, js/98-regras.js, js/98-motor.js, js/98-processar.js, js/98-editor.js, js/98-docx.js, js/98-conversa.js, js/98-voz-conversa.js, js/98-clientes.js, js/98-bd.js, js/98-documentos.js, js/98-github.js, js/98-biblioteca.js, js/98-restaurar.js, js/98-previa-viva.js, js/98-playground-replit.js, js/98-codigos.js, js/98-ferramentas.js, js/98-config.js, js/98-receitas-prontas.js, js/98-receitas-leitor.js, js/98-receitas-guardar.js, js/98-terminal-pc.js, js/98-processar-abas.js, js/98-sk-backup.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 475 — `js/98-montador-universal.js` (era `client/public/ferramentas/montador-universal.html`, 1011 linhas)

```text
Crie js/98-montador-universal.js. Ele faz: Montador Universal — 🧩 Montador Universal.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 476 — `js/98-organizador.js` (era `client/public/ferramentas/organizador.html`, 558 linhas)

```text
Crie js/98-organizador.js. Ele faz: Organizador de Documentos — 📑 Organizador de Documentos.
No app original ele tinha estas funções/partes: esc, tipoDe, compDe, numDe, moedaPorData, lerPdf, organizar, deTexto, moldeDe, bate, aplicar, camposUsados, status, tudo, renderLinhas, escolherRegra, renderRegras, fmtComp.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 477 — `js/98-verificador-citacoes.js` (era `client/public/ferramentas/verificador-citacoes.html`, 256 linhas)

```text
Crie js/98-verificador-citacoes.js. Ele faz: Verificador de Citações.
No app original ele tinha estas funções/partes: esc, linksPara, numeroEstranho, cnjConfere, verificar, add, temLinkPerto, pintar, aviso, carregarScript, tenta, lerDocx, lerPdf, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 478 — `js/98-ollama.js` (era `client/public/ollama.html`, 121 linhas)

```text
Crie js/98-ollama.js. Ele faz: 🦙 Ollama — SK Jurídico — 🦙 Ollama — IA grátis no seu aparelho.
No app original ele tinha estas funções/partes: chamar, emUso, pintar, ocupado, ver.
Ele usa o que já foi criado em: js/98-plano-b.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 479 — `js/98-chave-ajuda.js` (era `client/src/components/chave-ajuda.tsx`, 50 linhas)

```text
Crie js/98-chave-ajuda.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ChaveAjuda, escolher, ver.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 480 — `js/98-ollama-card.js` (era `client/src/components/ollama-card.tsx`, 127 linhas)

```text
Crie js/98-ollama-card.js. Ele faz: 🦙 Ollama — IA grátis no próprio computador (ou no Termux do celular), sem chave e sem internet. Liga, mostra os modelos, baixa um modelo leve e põe o jurídico para usar ele ("Chave Própria").
No app original ele tinha estas funções/partes: chamar, OllamaCard, ver, ligar, baixar, usar, voltarGemini.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 481 — `js/98-pwa-install.js` (era `client/src/components/pwa-install.tsx`, 72 linhas)

```text
Crie js/98-pwa-install.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: PwaInstallBanner, handler, handleInstall, handleDismiss.
O original usava as bibliotecas react, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 482 — `js/98-theme-provider.js` (era `client/src/components/theme-provider.tsx`, 47 linhas)

```text
Crie js/98-theme-provider.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ThemeProvider, toggleTheme, useTheme.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 483 — `js/98-theme-toggle.js` (era `client/src/components/theme-toggle.tsx`, 19 linhas)

```text
Crie js/98-theme-toggle.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ThemeToggle.
O original usava as bibliotecas lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 484 — `js/98-tiptap-editor.js` (era `client/src/components/tiptap-editor.tsx`, 416 linhas)

```text
Crie js/98-tiptap-editor.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: parseExtraStyles, TipTapEditor.
O original usava as bibliotecas @tiptap/react, @tiptap/starter-kit, @tiptap/extension-paragraph, @tiptap/extension-heading, @tiptap/extension-text-align, @tiptap/extension-text-style, @tiptap/extension-color, @tiptap/extension-underline, @tiptap/extension-highlight, @tiptap/extension-link, @tiptap/extension-table, @tiptap/extension-table-row, @tiptap/extension-table-cell, @tiptap/extension-table-header, react, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 485 — `js/98-accordion.js` (era `client/src/components/ui/accordion.tsx`, 56 linhas)

```text
Crie js/98-accordion.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-accordion, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 486 — `js/98-alert-dialog.js` (era `client/src/components/ui/alert-dialog.tsx`, 140 linhas)

```text
Crie js/98-alert-dialog.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: AlertDialogHeader, AlertDialogFooter.
O original usava as bibliotecas react, @radix-ui/react-alert-dialog: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 487 — `js/98-alert.js` (era `client/src/components/ui/alert.tsx`, 60 linhas)

```text
Crie js/98-alert.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 488 — `js/98-aspect-ratio.js` (era `client/src/components/ui/aspect-ratio.tsx`, 6 linhas)

```text
Crie js/98-aspect-ratio.js. Ele é uma parte de tela do app.
O original usava as bibliotecas @radix-ui/react-aspect-ratio: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 489 — `js/98-avatar.js` (era `client/src/components/ui/avatar.tsx`, 51 linhas)

```text
Crie js/98-avatar.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-avatar: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 490 — `js/98-badge.js` (era `client/src/components/ui/badge.tsx`, 38 linhas)

```text
Crie js/98-badge.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Badge.
O original usava as bibliotecas react, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 491 — `js/98-breadcrumb.js` (era `client/src/components/ui/breadcrumb.tsx`, 116 linhas)

```text
Crie js/98-breadcrumb.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: BreadcrumbSeparator, BreadcrumbEllipsis.
O original usava as bibliotecas react, @radix-ui/react-slot, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 492 — `js/98-button-group.js` (era `client/src/components/ui/button-group.tsx`, 84 linhas)

```text
Crie js/98-button-group.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ButtonGroup, ButtonGroupText, ButtonGroupSeparator.
O original usava as bibliotecas @radix-ui/react-slot, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 493 — `js/98-button.js` (era `client/src/components/ui/button.tsx`, 59 linhas)

```text
Crie js/98-button.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-slot, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 494 — `js/98-calendar.js` (era `client/src/components/ui/calendar.tsx`, 214 linhas)

```text
Crie js/98-calendar.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Calendar, CalendarDayButton.
O original usava as bibliotecas react, lucide-react, react-day-picker: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 495 — `js/98-card.js` (era `client/src/components/ui/card.tsx`, 77 linhas)

```text
Crie js/98-card.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 496 — `js/98-carousel.js` (era `client/src/components/ui/carousel.tsx`, 261 linhas)

```text
Crie js/98-carousel.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: useCarousel.
O original usava as bibliotecas react, embla-carousel-react, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 497 — `js/98-chart.js` (era `client/src/components/ui/chart.tsx`, 368 linhas)

```text
Crie js/98-chart.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: useChart, ChartStyle, getPayloadConfigFromPayload.
O original usava as bibliotecas react, recharts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 498 — `js/98-checkbox.js` (era `client/src/components/ui/checkbox.tsx`, 29 linhas)

```text
Crie js/98-checkbox.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-checkbox, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 499 — `js/98-collapsible.js` (era `client/src/components/ui/collapsible.tsx`, 12 linhas)

```text
Crie js/98-collapsible.js. Ele é uma parte de tela do app.
O original usava as bibliotecas @radix-ui/react-collapsible: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 500 — `js/98-command.js` (era `client/src/components/ui/command.tsx`, 154 linhas)

```text
Crie js/98-command.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: CommandDialog, CommandShortcut.
O original usava as bibliotecas react, @radix-ui/react-dialog, cmdk, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 501 — `js/98-context-menu.js` (era `client/src/components/ui/context-menu.tsx`, 199 linhas)

```text
Crie js/98-context-menu.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ContextMenuShortcut.
O original usava as bibliotecas react, @radix-ui/react-context-menu, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 502 — `js/98-dialog.js` (era `client/src/components/ui/dialog.tsx`, 121 linhas)

```text
Crie js/98-dialog.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: DialogHeader, DialogFooter.
O original usava as bibliotecas react, @radix-ui/react-dialog, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 503 — `js/98-drawer.js` (era `client/src/components/ui/drawer.tsx`, 117 linhas)

```text
Crie js/98-drawer.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Drawer, DrawerHeader, DrawerFooter.
O original usava as bibliotecas react, vaul: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 504 — `js/98-dropdown-menu.js` (era `client/src/components/ui/dropdown-menu.tsx`, 202 linhas)

```text
Crie js/98-dropdown-menu.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: DropdownMenuShortcut.
O original usava as bibliotecas react, @radix-ui/react-dropdown-menu, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 505 — `js/98-empty.js` (era `client/src/components/ui/empty.tsx`, 105 linhas)

```text
Crie js/98-empty.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Empty, EmptyHeader, EmptyMedia, EmptyTitle, EmptyDescription, EmptyContent.
O original usava as bibliotecas class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 506 — `js/98-field.js` (era `client/src/components/ui/field.tsx`, 245 linhas)

```text
Crie js/98-field.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: FieldSet, FieldLegend, FieldGroup, Field, FieldContent, FieldLabel, FieldTitle, FieldDescription, FieldSeparator, FieldError.
O original usava as bibliotecas react, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 507 — `js/98-form.js` (era `client/src/components/ui/form.tsx`, 177 linhas)

```text
Crie js/98-form.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: useFormField.
O original usava as bibliotecas react, @radix-ui/react-label, @radix-ui/react-slot, react-hook-form: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 508 — `js/98-hover-card.js` (era `client/src/components/ui/hover-card.tsx`, 28 linhas)

```text
Crie js/98-hover-card.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-hover-card: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 509 — `js/98-input-group.js` (era `client/src/components/ui/input-group.tsx`, 169 linhas)

```text
Crie js/98-input-group.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: InputGroup, InputGroupAddon, InputGroupButton, InputGroupText, InputGroupInput, InputGroupTextarea.
O original usava as bibliotecas react, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 510 — `js/98-input-otp.js` (era `client/src/components/ui/input-otp.tsx`, 70 linhas)

```text
Crie js/98-input-otp.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, input-otp, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 511 — `js/98-input.js` (era `client/src/components/ui/input.tsx`, 23 linhas)

```text
Crie js/98-input.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 512 — `js/98-item.js` (era `client/src/components/ui/item.tsx`, 194 linhas)

```text
Crie js/98-item.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ItemGroup, ItemSeparator, Item, ItemMedia, ItemContent, ItemTitle, ItemDescription, ItemActions, ItemHeader, ItemFooter.
O original usava as bibliotecas react, @radix-ui/react-slot, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 513 — `js/98-kbd.js` (era `client/src/components/ui/kbd.tsx`, 29 linhas)

```text
Crie js/98-kbd.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Kbd, KbdGroup.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 514 — `js/98-label.js` (era `client/src/components/ui/label.tsx`, 27 linhas)

```text
Crie js/98-label.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-label, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 515 — `js/98-menubar.js` (era `client/src/components/ui/menubar.tsx`, 255 linhas)

```text
Crie js/98-menubar.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: MenubarMenu, MenubarGroup, MenubarPortal, MenubarRadioGroup, MenubarSub, MenubarShortcut.
O original usava as bibliotecas react, @radix-ui/react-menubar, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 516 — `js/98-navigation-menu.js` (era `client/src/components/ui/navigation-menu.tsx`, 129 linhas)

```text
Crie js/98-navigation-menu.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-navigation-menu, class-variance-authority, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 517 — `js/98-pagination.js` (era `client/src/components/ui/pagination.tsx`, 118 linhas)

```text
Crie js/98-pagination.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Pagination, PaginationLink, PaginationPrevious, PaginationNext, PaginationEllipsis.
O original usava as bibliotecas react, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 518 — `js/98-popover.js` (era `client/src/components/ui/popover.tsx`, 32 linhas)

```text
Crie js/98-popover.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-popover: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 519 — `js/98-progress.js` (era `client/src/components/ui/progress.tsx`, 29 linhas)

```text
Crie js/98-progress.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-progress: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 520 — `js/98-radio-group.js` (era `client/src/components/ui/radio-group.tsx`, 43 linhas)

```text
Crie js/98-radio-group.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-radio-group, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 521 — `js/98-resizable.js` (era `client/src/components/ui/resizable.tsx`, 46 linhas)

```text
Crie js/98-resizable.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ResizablePanelGroup, ResizableHandle.
O original usava as bibliotecas lucide-react, react-resizable-panels: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 522 — `js/98-scroll-area.js` (era `client/src/components/ui/scroll-area.tsx`, 47 linhas)

```text
Crie js/98-scroll-area.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-scroll-area: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 523 — `js/98-select.js` (era `client/src/components/ui/select.tsx`, 160 linhas)

```text
Crie js/98-select.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-select, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 524 — `js/98-separator.js` (era `client/src/components/ui/separator.tsx`, 30 linhas)

```text
Crie js/98-separator.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-separator: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 525 — `js/98-sheet.js` (era `client/src/components/ui/sheet.tsx`, 141 linhas)

```text
Crie js/98-sheet.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: SheetHeader, SheetFooter.
O original usava as bibliotecas react, @radix-ui/react-dialog, class-variance-authority, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 526 — `js/98-sidebar.js` (era `client/src/components/ui/sidebar.tsx`, 728 linhas)

```text
Crie js/98-sidebar.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: useSidebar, SidebarProvider, handleKeyDown, Sidebar, SidebarTrigger, SidebarRail, SidebarInset, SidebarInput, SidebarHeader, SidebarFooter, SidebarSeparator, SidebarContent, SidebarGroup, SidebarGroupLabel, SidebarGroupAction, SidebarGroupContent, SidebarMenu, SidebarMenuItem.
O original usava as bibliotecas react, @radix-ui/react-slot, class-variance-authority, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 527 — `js/98-skeleton.js` (era `client/src/components/ui/skeleton.tsx`, 16 linhas)

```text
Crie js/98-skeleton.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Skeleton.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 528 — `js/98-slider.js` (era `client/src/components/ui/slider.tsx`, 27 linhas)

```text
Crie js/98-slider.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-slider: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 529 — `js/98-sonner.js` (era `client/src/components/ui/sonner.tsx`, 32 linhas)

```text
Crie js/98-sonner.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Toaster.
O original usava as bibliotecas next-themes, sonner: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 530 — `js/98-spinner.js` (era `client/src/components/ui/spinner.tsx`, 17 linhas)

```text
Crie js/98-spinner.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Spinner.
O original usava as bibliotecas lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 531 — `js/98-switch.js` (era `client/src/components/ui/switch.tsx`, 28 linhas)

```text
Crie js/98-switch.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-switch: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 532 — `js/98-table.js` (era `client/src/components/ui/table.tsx`, 121 linhas)

```text
Crie js/98-table.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 533 — `js/98-tabs.js` (era `client/src/components/ui/tabs.tsx`, 54 linhas)

```text
Crie js/98-tabs.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-tabs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 534 — `js/98-textarea.js` (era `client/src/components/ui/textarea.tsx`, 23 linhas)

```text
Crie js/98-textarea.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 535 — `js/98-toast.js` (era `client/src/components/ui/toast.tsx`, 128 linhas)

```text
Crie js/98-toast.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-toast, class-variance-authority, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 536 — `js/98-toaster.js` (era `client/src/components/ui/toaster.tsx`, 34 linhas)

```text
Crie js/98-toaster.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Toaster.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 537 — `js/98-toggle-group.js` (era `client/src/components/ui/toggle-group.tsx`, 62 linhas)

```text
Crie js/98-toggle-group.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-toggle-group, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 538 — `js/98-toggle.js` (era `client/src/components/ui/toggle.tsx`, 44 linhas)

```text
Crie js/98-toggle.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-toggle, class-variance-authority: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 539 — `js/98-tooltip.js` (era `client/src/components/ui/tooltip.tsx`, 33 linhas)

```text
Crie js/98-tooltip.js. Ele é uma parte de tela do app.
O original usava as bibliotecas react, @radix-ui/react-tooltip: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 540 — `js/98-admin.js` (era `client/src/pages/admin.tsx`, 384 linhas)

```text
Crie js/98-admin.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: AdminPage, loadAll, loadEnv, handleSetEnv, handleRunQuery, formatUptime.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/settings/app-info, ${API}/settings/db-status, ${API}/settings/env-list, ${API}/settings/env-set, ${API}/settings/db-query. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 541 — `js/98-assinatura.js` (era `client/src/pages/assinatura.tsx`, 361 linhas)

```text
Crie js/98-assinatura.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: AssinaturaPage, handleGerarHash, handleAutorizarBirdId, handleAssinarBirdId, handleCarregarLista, handleVerificar, copyToClipboard.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/assinatura/config/status, ${API}/assinatura/hash, ${API}/assinatura/birdid/authorize, ${API}/assinatura/birdid/assinar, ${API}/assinatura/lista, ${API}/assinatura/verificar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 542 — `js/98-auditoria-financeira.js` (era `client/src/pages/auditoria-financeira.tsx`, 25 linhas)

```text
Crie js/98-auditoria-financeira.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: AuditoriaFinanceira.
O original usava as bibliotecas wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 543 — `js/98-codigo.js` (era `client/src/pages/codigo.tsx`, 990 linhas)

```text
Crie js/98-codigo.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: detectProvider, CodeBlock, doCopy, RenderText, RenderContent, CodeAssistant, applyKey, saveCurrentKey, loadKey, removeKey, stopGeneration, clearHistory, exportConversation, handleImport, copyMessage, copyTextOnly.
O original usava as bibliotecas react, lucide-react, wouter: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/tts, /api/code-assistant. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 544 — `js/98-colaborativo.js` (era `client/src/pages/colaborativo.tsx`, 450 linhas)

```text
Crie js/98-colaborativo.js. Ele faz: SK Jurídico v1.6.0 — Modo Colaborativo Múltiplos advogados editam o mesmo documento em tempo real via SSE + REST.
No app original ele tinha estas funções/partes: ColaborativoPage, createRoom, joinRoom, connectSSE, leaveRoom, handleDocChange, copiarLinkSala, copiarIdSala, joinById.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/collab/rooms, ${API}/collab/rooms/${roomId}/join, ${API}/collab/rooms/${currentRoom.id}/leave, ${API}/collab/rooms/${currentRoom.id}/update, ${API}/collab/rooms/${joinId.trim()}, ${API}/collab/rooms/${salaId}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 545 — `js/98-comparador-juridico.js` (era `client/src/pages/comparador-juridico.tsx`, 25 linhas)

```text
Crie js/98-comparador-juridico.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ComparadorJuridico.
O original usava as bibliotecas wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 546 — `js/98-comunicacoes-cnj.js` (era `client/src/pages/comunicacoes-cnj.tsx`, 403 linhas)

```text
Crie js/98-comunicacoes-cnj.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: parseItem, ComunicacoesCnj, buscar, toggleExpand, formatDate, cleanTexto.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://comunicaapi.pje.jus.br/api/v1/comunicacao?${params.toString()}, /api/cnj/comunicacoes. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 547 — `js/98-configuracoes.js` (era `client/src/pages/configuracoes.tsx`, 1586 linhas)

```text
Crie js/98-configuracoes.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Configuracoes, toggleShow, setField, handleSave, handleTestKey, handleDetectKey, handleTestDb, handleLoadTables, handleRunQuery, handleSavePassword, handleSaveServerUrl, handlePingServer, handleLoadEnvVars, handleAdminQuery, formatUptime, StatusBadge, KeyField.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/settings/ai-config, ${API}/settings/system-status, ${API}/settings/db-status, ${API}/settings/app-info, ${API}/integracoes/status, ${API}/settings/env-set, ${API}/demo-key-test, ${API}/settings/key-detect, ${API}/settings/db-test, ${API}/settings/db-init, ${API}/settings/db-query, ${API}/settings/app-password, ${base}/api/settings/app-info, ${API}/settings/env-list, ${API}/settings/db-query-admin. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 548 — `js/98-consulta-corporativo.js` (era `client/src/pages/consulta-corporativo.tsx`, 479 linhas)

```text
Crie js/98-consulta-corporativo.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ConsultaCorporativo, formatCpf, searchAdvogado, searchMagistrados, copyToClipboard, formatAdvText.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/corporativo/advogado/cpf/${cpfClean}, /api/corporativo/advogado/oab/${oabUf}/${num}, /api/corporativo/magistrados/${magTribunal}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 549 — `js/98-consulta-pdpj.js` (era `client/src/pages/consulta-pdpj.tsx`, 671 linhas)

```text
Crie js/98-consulta-pdpj.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: ConsultaPdpj, formatCpf, baseBody, testConnection, fetchComunicacoes, fetchRepresentados, checkHabilitacao, fetchPessoa, copyJson.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/pdpj/status, /api/pdpj/test-connection, /api/pdpj/comunicacoes, /api/pdpj/representados, /api/pdpj/habilitacao, /api/pdpj/pessoa. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 550 — `js/98-consulta-processual.js` (era `client/src/pages/consulta-processual.tsx`, 656 linhas)

```text
Crie js/98-consulta-processual.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: formatDate, formatDateShort, formatProcessoNumber, ConsultaProcessual.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/datajud/consulta, /api/datajud/consulta-oab. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 551 — `js/98-ementas.js` (era `client/src/pages/ementas.tsx`, 152 linhas)

```text
Crie js/98-ementas.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Ementas, openNew, openEdit, handleSubmit.
O original usava as bibliotecas react, wouter, @tanstack/react-query, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/ementas, ${API}/ementas/${id}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 552 — `js/98-escritorio.js` (era `client/src/pages/escritorio.tsx`, 359 linhas)

```text
Crie js/98-escritorio.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: EscritorioPage, authHeaders, checkAuth, loadPerfil, loadUsuarios, handleLogin, handleRegistro, handleLogout, handleSalvarPerfil, handleNovoUsuario, handleDesativarUsuario.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/auth/escritorio/check, ${API}/auth/escritorio/perfil, ${API}/auth/escritorio/usuarios, ${API}/auth/escritorio/login, ${API}/auth/escritorio/registro, ${API}/auth/escritorio/usuario, ${API}/auth/escritorio/usuario/${id}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 553 — `js/98-ferramentas.js` (era `client/src/pages/ferramentas.tsx`, 69 linhas)

```text
Crie js/98-ferramentas.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: base, Topo, FerramentasLista, FerramentaAberta.
O original usava as bibliotecas wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 554 — `js/98-filtrador.js` (era `client/src/pages/filtrador.tsx`, 732 linhas)

```text
Crie js/98-filtrador.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: saveLS, loadLS, cleanMarkdownNoise, splitParagraphs, normalizeForCompare, makeShingles, signature, jaccard, parseLines, buildRegexList, applyBanRules, applyCaptureRules, filterText, escapeHtml, download, FiltradorJuridico, walk, exportTxt.
O original usava as bibliotecas react, wouter, lucide-react, mammoth, pdfjs-dist: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 555 — `js/98-historico.js` (era `client/src/pages/historico.tsx`, 137 linhas)

```text
Crie js/98-historico.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Historico, formatDate.
O original usava as bibliotecas react, wouter, @tanstack/react-query, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/ai-history, ${API}/ai-history/${id}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 556 — `js/98-jurisprudencia.js` (era `client/src/pages/jurisprudencia.tsx`, 3837 linhas)

```text
Crie js/98-jurisprudencia.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: Jurisprudencia, updateFormat, handler, resetPromptTplForm, openNewPromptTpl, openEditPromptTpl, savePromptTpl, copyPromptTplToClipboard, resetDocTplForm, openNewDocTpl, openEditDocTpl, saveDocTpl, handleDocxTemplateUpload, loadFromHistory, resetModelForm, openNewModel, openEditModel, saveModel.
O original usava as bibliotecas react, wouter, @tanstack/react-query, @shared/schema, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/tts, /api/doc-templates/upload-docx, /api/export/word-with-template, /api/jurisprudencia/buscar, /api/import/url, /api/upload/extract-text, /api/upload/transcribe, /api/ai/process, /api/ai/refine. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 557 — `js/98-legal-assistant.js` (era `client/src/pages/legal-assistant.tsx`, 5420 linhas)

```text
Crie js/98-legal-assistant.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: LegalAssistant, updateFormat, handler, iniciarDitado, refreshDemoKeyStatus, startMic, resetPromptTplForm, openNewPromptTpl, openEditPromptTpl, savePromptTpl, copyPromptTplToClipboard, resetDocTplForm, openNewDocTpl, openEditDocTpl, saveDocTpl, handleDocxTemplateUpload, loadFromHistory, resetModelForm.
O original usava as bibliotecas react, wouter, @tanstack/react-query, @shared/schema, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/demo-key-status, /api/demo-key-config, /api/tts, /api/voice-chat, /api/doc-templates/upload-docx, /api/export/word-with-template, /api/jurisprudencia/buscar, /api/code-assistant, /api/import/url, /api/upload/extract-text, /api/upload/transcribe, /api/ai/process, /api/ai/refine, /api/settings/drive-upload, /api/ai-usage-summary, /api/ai-usage-credit, /api/demo-key-test. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 558 — `js/98-login.js` (era `client/src/pages/login.tsx`, 105 linhas)

```text
Crie js/98-login.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: LoginPage, handleSubmit.
O original usava as bibliotecas react, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/auth/login. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 559 — `js/98-not-found.js` (era `client/src/pages/not-found.tsx`, 33 linhas)

```text
Crie js/98-not-found.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: NotFound.
O original usava as bibliotecas lucide-react, wouter: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 560 — `js/98-painel-processos.js` (era `client/src/pages/painel-processos.tsx`, 758 linhas)

```text
Crie js/98-painel-processos.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: formatProcessoNumber, formatDate, formatDateTime, detectTribunal, PainelProcessos, searchByOab, addFromOabResult, addAllFromOab, addProcesso, refreshProcesso, toggleExpand, saveApelido, toggleStatus, copyAllData.
O original usava as bibliotecas react, @tanstack/react-query, wouter, @shared/schema, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/datajud/consulta-oab, /api/datajud/consulta. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 561 — `js/98-pje.js` (era `client/src/pages/pje.tsx`, 292 linhas)

```text
Crie js/98-pje.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: PjePage, handleBuscarNumero, handleBuscarPartes, handleCarregarMovimentos, formatDate.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/pje/tribunais, ${API}/pje/config/status, ${API}/pje/consulta, ${API}/pje/movimentos/${encodeURIComponent(num)}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 562 — `js/98-playground.js` (era `client/src/pages/playground.tsx`, 1505 linhas)

```text
Crie js/98-playground.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: lerLocais, gravarLocais, ehLocal, App, mostrarStatus, handleFile, processarDados, get, copiarWord, salvarLocal, excluir, Field, testarAPI, detectMode, preprocessJSX, Playground, runCodeWithAI, getContentForMode.
O original usava as bibliotecas react, wouter, lucide-react, @tanstack/react-query, @shared/schema: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/code/run. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 563 — `js/98-prazos.js` (era `client/src/pages/prazos.tsx`, 392 linhas)

```text
Crie js/98-prazos.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: diasRestantes, formatDate, PrazosPage, load, handleSolicitarNotificacoes, handleRegistrarFcm, handleTestarNotificacao, openNew, openEdit, handleSave, handleDelete, handleStatus.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/prazos, ${API}/prazos/fcm/token, ${API}/prazos/fcm/test, ${API}/prazos/${id}, ${API}/prazos/${id}/status. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 564 — `js/98-previdenciario.js` (era `client/src/pages/previdenciario.tsx`, 770 linhas)

```text
Crie js/98-previdenciario.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: naturezaLabel, naturezaBadge, parseValorBR, fmtBR, extrairTextoPdf, extrairTextoOrdenado, parsearDtcCtc, UploadZone, SectionCard, InfoRow, PrevidenciarioPage, processarCnisOuCarta, processarDtcCtc, set, exportarCsv, exportarJson.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 565 — `js/98-robo-djen.js` (era `client/src/pages/robo-djen.tsx`, 1054 linhas)

```text
Crie js/98-robo-djen.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: RoboDjenPage, gerarToken, copiarToken, buscarOAB, buscarProcesso.
O original usava as bibliotecas react, @tanstack/react-query, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/djen/config, /api/djen/gerar-token, /api/pesquisa/oab?${params}, /api/pesquisa/processo?${params}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 566 — `js/98-status.js` (era `client/src/pages/status.tsx`, 259 linhas)

```text
Crie js/98-status.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: StatusBadge, ConfigBadge, StatusPage, load.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${API}/status, ${API}/status/integracoes, ${API}/status/banco. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 567 — `js/98-templates-juridicos.js` (era `client/src/pages/templates-juridicos.tsx`, 1108 linhas)

```text
Crie js/98-templates-juridicos.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: TemplatesJuridicosPage, selecionarTemplate, copiarTemplate, usarNoEditor, salvarDocTemplate.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/doc-templates. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 568 — `js/98-token-generator.js` (era `client/src/pages/token-generator.tsx`, 450 linhas)

```text
Crie js/98-token-generator.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: TokenGenerator, formatCpf, generateToken, copyToClipboard.
O original usava as bibliotecas react, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/jwt/status, /api/jwt/generate. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 569 — `js/98-tramitacao.js` (era `client/src/pages/tramitacao.tsx`, 830 linhas)

```text
Crie js/98-tramitacao.js. Ele é uma parte de tela do app.
No app original ele tinha estas funções/partes: fmt, fmtPhone, TramitacaoPage, handleTestConnection.
O original usava as bibliotecas react, @tanstack/react-query, wouter, lucide-react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/tramitacao/test, /api/tramitacao/clientes?page=${clientePage}&per_page=20, /api/tramitacao/clientes/${selectedCliente.id}, /api/tramitacao/usuarios. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 570 — `js/98-inicio.js` (era `index.html`, 81 linhas)

```text
Crie js/98-inicio.js. Ele faz: SK-Juridico-1-7-6-18-12-I — SK-Juridico-1-7-6-18-12-I.
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 571 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-schema.js, js/15-db.js, js/20-build-server.js, js/25-capacitor-config.js, js/30-cacador-erros.js, js/35-base.js, js/40-banco.js, js/45-online.js, js/50-nuvem.js, js/55-aovivo.js, js/60-entrada.js, js/65-ver-nuvem.js, js/70-provedores.js, js/75-memoria.js, js/80-contextos.js, js/85-guia.js, js/90-jeito.js, js/91-gasto.js, js/92-arquivos.js, js/93-limpo.js, js/94-codigos.js, js/95-voz-conversa.js, js/96-qr.js, js/97-voz.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-mesa.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-config.js, js/98-cofre.js, js/98-repo-terminal.js, js/98-kits.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js, js/98-cofre-arquivo.js, js/98-ferramentas-lista.js, js/98-ferramentas-montadas.js, js/98-guia-maikon.js, js/98-guia-versoes.js, js/98-kits-terminal.js, js/98-nuvem-neon.js, js/98-playground-replit.js, js/98-reconhecer.js, js/98-saldo-comum.js, js/98-segredos.js, js/98-voz-conversa.js, js/98-nuvem-embutida.js, js/98-voz-francisco.js, js/98-ais-tudo.js, js/98-baixar-seguro.js, js/98-celular-firme.js, js/98-conversa-celular.js, js/98-economico.js, js/98-editor-projeto.js, js/98-ferramentas-extras.js, js/98-github-projeto.js, js/98-juridico-motor.js, js/98-kits-terminal.js, js/98-md-vivo.js, js/98-modo-juridico.js, js/98-pacotes.js, js/98-partes-juntar.js, js/98-pc-acoes.js, js/98-pc-extras.js, js/98-ponte-pai.js, js/98-previa-viva.js, js/98-receitas-guardar.js, js/98-receitas-leitor.js, js/98-receitas-prontas.js, js/98-receitas.js, js/98-repo-ais.js, js/98-rodar-projeto.js, js/98-saldo-comum.js, js/98-sk-repo.js, js/98-tela-compacta.js, js/98-terminal-chat.js, js/98-terminal-claro.js, js/98-voz-ais.js, js/98-voz-conversa.js, js/98-zip-indice.js, js/98-juntar.js, js/98-organizar.js, js/98-servir.js, js/98-voz-francisco.js, js/98-segredos.js, js/98-ais-tudo.js, js/98-baixar-seguro.js, js/98-celular-firme.js, js/98-conversa-celular.js, js/98-economico.js, js/98-editor-projeto.js, js/98-ferramentas-extras.js, js/98-github-projeto.js, js/98-juridico-motor.js, js/98-kits-terminal.js, js/98-md-vivo.js, js/98-modo-juridico.js, js/98-pacotes.js, js/98-partes-juntar.js, js/98-pc-acoes.js, js/98-pc-extras.js, js/98-ponte-pai.js, js/98-previa-viva.js, js/98-receitas-guardar.js, js/98-receitas-leitor.js, js/98-receitas-prontas.js, js/98-receitas.js, js/98-repo-ais.js, js/98-rodar-projeto.js, js/98-saldo-comum.js, js/98-sk-repo.js, js/98-tela-compacta.js, js/98-terminal-chat.js, js/98-terminal-claro.js, js/98-voz-ais.js, js/98-voz-conversa.js, js/98-zip-indice.js, js/98-juntar.js, js/98-organizar.js, js/98-servir.js, js/98-voz-francisco.js, js/98-segredos.js, js/98-analisador-corretor.js, js/98-analisador-projeto.js, js/98-analisador-universal.js, js/98-banco-neon.js, js/98-caca-sql.js, js/98-catalogador.js, js/98-chaves.js, js/98-cirurgiao-juridico.js, js/98-cirurgiao.js, js/98-colecionador-receitas.js, js/98-comparador-versoes.js, js/98-corretor-auto.js, js/98-dependencias.js, js/98-desembrulhar.js, js/98-destravar-html.js, js/98-dissecador.js, js/98-dividir-juntar.js, js/98-gerador-eas.js, js/98-imagem.js, js/98-juntador-plus.js, js/98-leitor-backup.js, js/98-leitor-md.js, js/98-leitor.js, js/98-limpa-projeto.js, js/98-mapeador.js, js/98-markdown.js, js/98-base.js, js/98-banco.js, js/98-online.js, js/98-nuvem.js, js/98-aovivo.js, js/98-entrada.js, js/98-ver-nuvem.js, js/98-provedores.js, js/98-memoria.js, js/98-contextos.js, js/98-guia.js, js/98-jeito.js, js/98-gasto.js, js/98-arquivos.js, js/98-limpo.js, js/98-codigos.js, js/98-voz-conversa.js, js/98-qr.js, js/98-voz.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-mesa.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-config.js, js/98-cofre.js, js/98-repo-terminal.js, js/98-kits.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js, js/98-cofre-arquivo.js, js/98-ferramentas-lista.js, js/98-ferramentas-montadas.js, js/98-guia-maikon.js, js/98-guia-versoes.js, js/98-kits-terminal.js, js/98-nuvem-neon.js, js/98-playground-replit.js, js/98-reconhecer.js, js/98-saldo-comum.js, js/98-segredos.js, js/98-voz-conversa.js, js/98-nuvem-embutida.js, js/98-voz-francisco.js, js/98-monta-projeto.js, js/98-montar.js, js/98-oficina-v4.js, js/98-playground.js, js/98-preparador.js, js/98-procurar.js, js/98-projeto-lab.js, js/98-pwa.js, js/98-raio-x-pasta.js, js/98-raiox-pacotes.js, js/98-raiox-zip.js, js/98-raiox.js, js/98-restaurador.js, js/98-scanner-pro.js, js/98-sem-chiclete.js, js/98-triagem.js, js/98-tsx-para-html.js, js/98-um-por-um.js, js/98-zip.js, js/98-projeto.js, js/98-ferramentas.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-repo.js, js/98-relatorios.js, js/98-comparar.js, js/98-ia.js, js/98-terminal.js, js/98-janela-pc.js, js/98-chat-eco.js, js/98-chat-oficial.js, js/98-expo-core.js, js/98-kits-embutidos.js, js/98-organizar-core.js, js/98-plano-core.js, js/98-sk-repo.js, js/98-tema.js, js/98-base.js, js/98-ia.js, js/98-caso.js, js/98-roteiro.js, js/98-voz.js, js/98-som.js, js/98-voz-ia.js, js/98-musica.js, js/98-voz-clonada.js, js/98-imagens.js, js/98-imagens-ia.js, js/98-video.js, js/98-config.js, js/98-arrumar.js, js/98-inicio.js, js/98-voz-clonada.js, js/98-voz-francisco.js, js/98-base.js, js/98-banco.js, js/98-online.js, js/98-nuvem.js, js/98-aovivo.js, js/98-entrada.js, js/98-ver-nuvem.js, js/98-provedores.js, js/98-memoria.js, js/98-contextos.js, js/98-guia.js, js/98-jeito.js, js/98-gasto.js, js/98-arquivos.js, js/98-limpo.js, js/98-codigos.js, js/98-voz-conversa.js, js/98-qr.js, js/98-voz.js, js/98-pronto.js, js/98-testar.js, js/98-links.js, js/98-docs.js, js/98-mesa.js, js/98-mesa-kits.js, js/98-internet.js, js/98-previa.js, js/98-texto.js, js/98-chat.js, js/98-config.js, js/98-cofre.js, js/98-repo-terminal.js, js/98-kits.js, js/98-backup.js, js/98-restaurar.js, js/98-ponte-lab.js, js/98-janela-pc.js, js/98-cofre-arquivo.js, js/98-ferramentas-lista.js, js/98-ferramentas-montadas.js, js/98-guia-maikon.js, js/98-guia-versoes.js, js/98-kits-terminal.js, js/98-nuvem-neon.js, js/98-playground-replit.js, js/98-reconhecer.js, js/98-saldo-comum.js, js/98-segredos.js, js/98-voz-conversa.js, js/98-nuvem-embutida.js, js/98-voz-francisco.js, js/98-base.js, js/98-busca.js, js/98-traducao.js, js/98-leitura.js, js/98-pagina.js, js/98-guardar.js, js/98-inicio.js, js/98-tema.js, js/98-ia.js, js/98-saldo.js, js/98-online.js, js/98-voz.js, js/98-nuvem.js, js/98-entrada.js, js/98-importar.js, js/98-internet.js, js/98-banco.js, js/98-texto.js, js/98-bd.js, js/98-processar.js, js/98-motor.js, js/98-drive.js, js/98-processar-abas.js, js/98-regras.js, js/98-editor.js, js/98-docx.js, js/98-conversa.js, js/98-voz-conversa.js, js/98-clientes.js, js/98-documentos.js, js/98-github.js, js/98-biblioteca.js, js/98-restaurar.js, js/98-codigos.js, js/98-ferramentas.js, js/98-terminal-pc.js, js/98-config.js, js/98-conta-neon-embutida.js, js/98-janela-pc.js, js/98-conta-neon.js, js/98-ai-studio.js, js/98-banco-neon-html.js, js/98-calculadora-sentenca-html.js, js/98-colador-html.js, js/98-comunicacoes-html.js, js/98-conversor-indices-html.js, js/98-datajud-html.js, js/98-estudio-historias.js, js/98-extrator-html.js, js/98-extrator-juridico-html.js, js/98-extrator-regras-html.js, js/98-gerenciador-chaves-html.js, js/98-leitor-md-html.js, js/98-limpador-html.js, js/98-meu-chat.js, js/98-montador-html.js, js/98-montador-padroes-html.js, js/98-navegador-sk.js, js/98-perito-html.js, js/98-testar-ia-html.js, js/98-token-pdpj-html.js, js/98-transcrever-html.js, js/98-um-por-um-html.js, js/98-nuvem-neon.js, js/98-playground-replit.js, js/98-previa-viva.js, js/98-receitas-guardar.js, js/98-receitas-leitor.js, js/98-receitas-prontas.js, js/98-reconhecer.js, js/98-saldo-comum.js, js/98-segredos.js, js/98-sk-backup.js, js/98-nuvem-embutida.js, js/98-tema.js, js/98-voz-francisco.js, js/98-datajud.js, js/98-plano-b.js, js/98-sk-porteiro.js, js/98-use-mobile.js, js/98-use-toast.js, js/98-chaves.js, js/98-legal-formatter.js, js/98-queryclient.js, js/98-sync-storage.js, js/98-utils.js, js/98-app.js, js/98-drizzle-config.js, js/98-antigo-preload.js, js/98-main-antigo-1-7-0.js, js/98-voz.js, js/98-permissoes-android.js, js/98-voltar-android.js, js/98-iniciar.js, js/98-modelos-ia.js, js/98-vite-config.js, js/98-mapa-rotas.js, js/98-raiox-projetos.js, js/98-mapa-rotas.js, js/98-mapa-rotas-html.js, js/98-cacador-erros.js, js/98-file-storage.js, js/98-gemini-ponte.js, js/98-gemini-reserva.js, js/98-logger.js, js/98-server.js, js/98-local-config.js, js/98-jwt-auth.js, js/98-ai.js, js/98-assinatura.js, js/98-auth-jwt.js, js/98-colaborativo.js, js/98-compat.js, js/98-crud.js, js/98-drive-sync.js, js/98-extra.js, js/98-health.js, js/98-routes.js, js/98-integracoes.js, js/98-jurisprudencia.js, js/98-ollama.js, js/98-pje.js, js/98-prazos.js, js/98-settings.js, js/98-status.js, js/98-upload.js, js/98-storage.js, js/98-404.js, js/98-client.js, js/98-calculadora-sentenca.js, js/98-colador.js, js/98-colecionador.js, js/98-comparador.js, js/98-juntador.js, js/98-laboratorio.js, js/98-meu-chat.js, js/98-ai-studio.js, js/98-banco-neon.js, js/98-ai-studio.js, js/98-meu-chat.js, js/98-cacabug.js, js/98-calculadora-sentenca.js, js/98-colador.js, js/98-comunicacoes.js, js/98-conversor-indices.js, js/98-datajud.js, js/98-estudio-historias.js, js/98-extrator-juridico.js, js/98-extrator-regras.js, js/98-extrator.js, js/98-gerenciador-chaves.js, js/98-leitor-md.js, js/98-limpador.js, js/98-meu-chat.js, js/98-montador-padroes.js, js/98-montador.js, js/98-navegador-sk.js, js/98-perito.js, js/98-testar-ia.js, js/98-token-pdpj.js, js/98-transcrever.js, js/98-um-por-um.js, js/98-mini-juridico.js, js/98-montador-universal.js, js/98-organizador.js, js/98-verificador-citacoes.js, js/98-ollama.js, js/98-chave-ajuda.js, js/98-ollama-card.js, js/98-pwa-install.js, js/98-theme-provider.js, js/98-theme-toggle.js, js/98-tiptap-editor.js, js/98-accordion.js, js/98-alert-dialog.js, js/98-alert.js, js/98-aspect-ratio.js, js/98-avatar.js, js/98-badge.js, js/98-breadcrumb.js, js/98-button-group.js, js/98-button.js, js/98-calendar.js, js/98-card.js, js/98-carousel.js, js/98-chart.js, js/98-checkbox.js, js/98-collapsible.js, js/98-command.js, js/98-context-menu.js, js/98-dialog.js, js/98-drawer.js, js/98-dropdown-menu.js, js/98-empty.js, js/98-field.js, js/98-form.js, js/98-hover-card.js, js/98-input-group.js, js/98-input-otp.js, js/98-input.js, js/98-item.js, js/98-kbd.js, js/98-label.js, js/98-menubar.js, js/98-navigation-menu.js, js/98-pagination.js, js/98-popover.js, js/98-progress.js, js/98-radio-group.js, js/98-resizable.js, js/98-scroll-area.js, js/98-select.js, js/98-separator.js, js/98-sheet.js, js/98-sidebar.js, js/98-skeleton.js, js/98-slider.js, js/98-sonner.js, js/98-spinner.js, js/98-switch.js, js/98-table.js, js/98-tabs.js, js/98-textarea.js, js/98-toast.js, js/98-toaster.js, js/98-toggle-group.js, js/98-toggle.js, js/98-tooltip.js, js/98-admin.js, js/98-assinatura.js, js/98-auditoria-financeira.js, js/98-codigo.js, js/98-colaborativo.js, js/98-comparador-juridico.js, js/98-comunicacoes-cnj.js, js/98-configuracoes.js, js/98-consulta-corporativo.js, js/98-consulta-pdpj.js, js/98-consulta-processual.js, js/98-ementas.js, js/98-escritorio.js, js/98-ferramentas.js, js/98-filtrador.js, js/98-historico.js, js/98-jurisprudencia.js, js/98-legal-assistant.js, js/98-login.js, js/98-not-found.js, js/98-painel-processos.js, js/98-pje.js, js/98-playground.js, js/98-prazos.js, js/98-previdenciario.js, js/98-robo-djen.js, js/98-status.js, js/98-templates-juridicos.js, js/98-token-generator.js, js/98-tramitacao.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
