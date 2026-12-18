# ⚖️ SK Jurídico 1.7.6 — conserto de 18/12 (I)

## O que foi consertado
- **🧩 Plano B (a "recepção" dentro do app):** quando não tem servidor (APK, PWA, abrir pelo index, Servir), a IA agora usa **qualquer chave** que você salvou: Gemini, OpenRouter, Groq ou a Chave Própria. Antes era só Gemini.
- As chaves de **Groq/OpenRouter salvas em Configurações** agora ficam guardadas no aparelho (antes davam erro sem servidor), e a tela Configurações mostra ✓ quando tem chave.
- **Ler PDF e Word** (botão Arquivo), **baixar Word** (.docx com margens ABNT), **buscar jurisprudência no DataJud** e **ler site** agora funcionam sem servidor (o arquivo `client/public/sk-porteiro.js` faz isso no aparelho).
- A página do **🦙 Ollama** também usa o plano B (não dá mais "HTTP 501").
- Templates: um modelo sem texto não derruba mais a tela.
- Tirei a pasta `_sobras-do-replit` (lixo do Replit).
- **Servidor sem banco (Termux / PC sem Neon):** 📅 Prazos e alertas não dão mais erro 500 — ficam guardados no próprio jurídico. Assinaturas e Drive mostram lista vazia em vez de erro.
- **(D) Montagem no GitHub:** o arquivo `robo-djen.tsx` não tinha subido porque um exemplo de chave dentro dele parecia uma chave de verdade (o enviador bloqueia "segredos"). Troquei esses exemplos (e os exemplos de endereço de banco com usuário e senha) por textos que não parecem segredo. Nenhuma chave de verdade existe no projeto.
- **🧰 Kits atualizados** (Ferramentas): ⚖️ Mini Jurídico 18/12-AQ, 🐞 Caça-Bug 2.35 e 💬 Meu Chat 08/12-D — todos com o AI Studio 18/12-U.

- **(E) Se a montagem der erro:** em Artifacts aparece **ERRO-PARA-O-CLAUDE** — é só baixar e mandar esse arquivo (não precisa copiar registro).

- **(G) Chave do Gemini nova (começa com AQ.):** agora é reconhecida. E a chave salva no campo do Gemini vale sempre como Gemini, comece com o que começar.

- **(H) Telas que nunca abriram:** 🧮 Auditoria e ⚖️ Comparador apontavam para arquivos que não existiam. Agora a Auditoria abre a Calculadora da Sentença e o Comparador abre o Comparador de Versões. Voltaram para 🧰 Ferramentas: 🧪 Laboratório HTML, 📎 Juntador, 🗂 Organizador e 📚 Colecionador.

- **(I) 🐘 Banco Neon SEM servidor:** na versão index / APK / Netlify, vá em Configurações → Banco DB, cole o endereço do Neon e toque em Testar. Daí em diante ementas, histórico, modelos, prazos etc. vão para o Neon (uma tabela fixa para cada coisa: sk_ementas, sk_ai_history…) e aparecem em qualquer aparelho. O endereço fica SÓ no aparelho. As chaves das IAs continuam só no aparelho. Para desligar: cole a palavra desligar e toque em Testar.

## Como montar (o GitHub faz tudo — o celular não precisa aguentar nada)
1. Mande esta pasta para um repositório **privado** no GitHub (pelo Caça-Bug / Mini SK: ☁️ GitHub → enviar). **Não mande o arquivo .env.**
2. GitHub → **Actions** → **"Montar o SK Jurídico"** → **Run workflow**.
3. Quando ficar verde ✔, em **Artifacts**:
   - **Juridico-abre-pelo-index** → o index.html que abre sozinho (celular, Netlify, PWA);
   - **Juridico-APK** → o app Android.
4. No app: **Configurações → Chaves IA** → cole a chave do Gemini (grátis em aistudio.google.com) ou OpenRouter/Groq → Salvar.
