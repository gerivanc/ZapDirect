# Contribuindo com o ZapDirect

Obrigado pelo interesse em contribuir com o **📱 ZapDirect**! Este guia explica como colaborar, seja corrigindo um bug, sugerindo um recurso ou melhorando a documentação. Toda ajuda é bem-vinda.

---

## 📌 Primeiros passos

1. **Leia a documentação**:
   - O [README.md](https://github.com/gerivanc/ZapDirect/blob/main/README.md) traz a visão geral do projeto e a política de segurança do front-end.
   - O [ZAPDIRECTCALCULATION.md](https://github.com/gerivanc/ZapDirect/blob/main/ZAPDIRECTCALCULATION.md) mostra, por dentro, todos os cálculos: limpeza dos dígitos, DDI, DDD, nono dígito, limite E.164, formatação e link `wa.me`.
   - O [RELEASE.md](https://github.com/gerivanc/ZapDirect/blob/main/RELEASE.md) descreve a versão atual, e o [CHANGELOG.md](https://github.com/gerivanc/ZapDirect/blob/main/CHANGELOG.md), o histórico.

2. **Prepare o ambiente**:
   - Clone o repositório:
     ```bash
     git clone https://github.com/gerivanc/ZapDirect.git
     cd ZapDirect
     ```
   - Você só precisa de **Python 3** (servidor local e cálculo dos hashes da CSP). O site não tem dependências npm nem pip. **Node.js 18+** é opcional, para testar a função `analyze()` fora do navegador.
   - Sirva o site localmente:
     ```bash
     python3 -m http.server 8000 -d docs
     # abra http://localhost:8000/
     ```

3. **Siga os padrões de código**:
   - **HTML, CSS e JavaScript puros**, sem framework, sem bundler e sem dependências de terceiros.
   - **Um único `docs/index.html`**, com um `<style>` e um `<script>` embutidos. Não crie um segundo bloco `<style>` ou `<script>`: cada bloco precisa de um hash na CSP.
   - **CSP por hash**: nada de `style=""`, `onclick=""` ou outro atributo de evento, nada de `eval`, nada de requisição a terceiros. Estilo novo vira classe no `<style>`.
   - **Recalcule os hashes** sempre que mudar qualquer caractere entre `<style>` e `</style>` ou entre `<script>` e `</script>` (script no [README](https://github.com/gerivanc/ZapDirect#️-recalcular-os-hashes-da-csp)). Não escreva `<style>` ou `<script>` com sinais de menor e maior dentro de comentários do `<head>`.
   - **Texto do usuário sempre com `textContent`**, nunca `innerHTML`. A mensagem inicial entra no link só por `encodeURIComponent`.
   - **Nenhum dado sai do navegador**: sem `fetch`, cookies, `localStorage` ou analytics. A CSP `default-src 'none'` bloqueia conexões de propósito.
   - Regras de validação ficam na função `analyze()`; exibição em `formatDisplay()`; limpeza em `digitsOnly()`. Mantenha essas funções sem acesso à página, para poderem ser testadas fora do navegador.
   - Comentários de código em português ou inglês, curtos e só onde explicam o “porquê”.

4. **Diretrizes da versão web** (`docs/`):
   - A identidade visual é da família gerivan.me, na linha do Salve aí na sua Agenda: fundo `#F6F7FC`, superfícies brancas, azul tinta `#1B2A8C` (botões e links), azul-noite `#0F1747` (faixa final e blocos de código), amarelo `#FFCF3A` só como destaque (grifo, números dos passos, brilho do topo) e o verde `#25D366` do WhatsApp nos pontos de “online”. Use as variáveis de `:root` (`--brand`, `--ink`, `--line` etc.) em vez de cores soltas.
   - O público inclui quem não é técnico e abre no celular: textos curtos, alvos de toque com 44 px ou mais e avisos que dizem o que fazer, não só o que está errado.
   - Mantenha o link “Pular para a demonstração”, os rótulos dos campos e os avisos com `role="status"` e `aria-live="polite"`.
   - Respeite `prefers-reduced-motion`: animações novas precisam de versão parada.
   - Mudou uma regra de validação? Atualize a tabela de formatos aceitos do site, a do README, a do `README_LINES` (README para download) e o `ZAPDIRECTCALCULATION.md`.
   - Mudou o ícone? Gere de novo `favicon.svg`, `favicon.ico`, `favicon-96x96.png`, `apple-touch-icon.png`, `web-app-manifest-192x192.png` e `-512x512.png`, mantendo a arte dentro da zona segura de 80% para os ícones *maskable*.

---

## 🤝 Como contribuir

1. **Faça um fork do repositório**:
   - No GitHub: [ZapDirect](https://github.com/gerivanc/ZapDirect/).
   - Clone o seu fork:
     ```bash
     git clone https://github.com/<seu-usuario>/ZapDirect.git
     ```

2. **Crie um ramo**:
   ```bash
   git checkout -b feature/nome-da-melhoria
   ```

3. **Faça as alterações**:
   - Página, estilo e lógica em `docs/index.html`; página de erro em `docs/404.html`; instalação como app em `docs/site.webmanifest`.
   - Documentação na raiz (`README.md`, `ZAPDIRECTCALCULATION.md` etc.).

4. **Teste as alterações**:
   - Recalcule os hashes da CSP e confira que batem com a `<meta>` de cada página.
   - Teste no navegador: uma janela do tamanho de celular, o teclado (Tab e Enter) e o console (sem erros e sem violação de CSP).
   - Digite os exemplos da tabela de formatos aceitos e confira o número exibido e o link gerado.
   - Teste **Abrir no WhatsApp**, **Copiar link** e **Baixar README.md**, com e sem mensagem inicial, usando números de exemplo.
   - Abra um endereço inexistente para conferir a `404.html`.

5. **Faça commit e push**:
   ```bash
   git commit -m "Adiciona: descreva a mudança"
   git push origin feature/nome-da-melhoria
   ```

6. **Abra um Pull Request**:
   - Em [ZapDirect](https://github.com/gerivanc/ZapDirect/), crie o pull request a partir do seu ramo.
   - Cite a *issue* relacionada (ex.: “Corrige #12”) e descreva o que mudou.
   - Informe se os hashes da CSP foram recalculados.

---

## 🐛 Relatando bugs

- Use o modelo [Relato de bug](https://github.com/gerivanc/ZapDirect/blob/main/.github/ISSUE_TEMPLATE/bug_report.md).
- Informe os passos, o resultado esperado, o país selecionado, o número digitado (em formato de exemplo), o aviso exibido, o link gerado, o navegador e o aparelho.
- Não publique números reais de outras pessoas nem prints de conversas.

---

## 💡 Sugerindo recursos

- Use o modelo [Sugestão ou melhoria](https://github.com/gerivanc/ZapDirect/blob/main/.github/ISSUE_TEMPLATE/issue_template.md).
- Explique o caso de uso: em que situação você usou o ZapDirect e o que faltou.

---

## 🔒 Vulnerabilidades de segurança

- Siga o [SECURITY.md](https://github.com/gerivanc/ZapDirect/blob/main/SECURITY.md) e relate de forma privada.
- Não divulgue a falha publicamente antes da correção.

---

## 📬 Contato

Dúvidas ou ajuda: [ask@gerivan.me](mailto:ask@gerivan.me).

Obrigado por ajudar a melhorar o **ZapDirect**! 📱🚀

---

#### Copyright © 2026 Gerivan Costa dos Santos
