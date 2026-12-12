# Changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-orange)](https://keepachangelog.com/pt-BR/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-blue)](https://semver.org/lang/pt-BR/spec/v2.0.0.html)

Todas as mudanças relevantes do 📱 **ZapDirect** ficam registradas neste arquivo. O projeto segue o padrão [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), que organiza cada versão em blocos legíveis (o que foi adicionado, alterado, corrigido ou removido), e o [Versionamento Semântico](https://semver.org/lang/pt-BR/spec/v2.0.0.html) (SemVer), no formato MAJOR.MINOR.PATCH: versão maior para mudanças que quebram compatibilidade, menor para recursos novos e patch para correções. Cada versão publicada recebe a tag `vX.Y.Z` e uma Release no GitHub.

---

## [Unreleased]

### Added
- **Política de Privacidade e Termos de Uso**: página própria `docs/privacidade.html` (sem JavaScript, CSP com hash do CSS), com link **Privacidade e Termos** no menu superior e no rodapé do site, entrada no `sitemap.xml` e o mesmo texto em `PRIVACIDADE-E-TERMOS.md` na raiz. Texto original, escrito a partir do funcionamento real do app e da LGPD.
- **`RELEASE.md`**: notas da versão 1.0.0, com requisitos, uso, instalação local, instalação como app e o roteiro para publicar uma nova versão.
- **`CHANGELOG.md`**: este histórico, incluindo as etapas de pré-lançamento.
- **`CONTRIBUTING.md`**: ambiente, padrões de código, regras da CSP com hash, diretrizes visuais, testes manuais e fluxo de pull request.
- **`ZAPDIRECTCALCULATION.md`**: a metodologia de todos os cálculos do app (limpeza dos dígitos, prefixos `+` e `00`, DDI, regras brasileiras de DDD e nono dígito, limite E.164, formatação de exibição, link `wa.me` e codificação da mensagem), com exemplos gerados pela própria função `analyze()` do `docs/index.html`.
- **Modelos de *issue*** em `.github/ISSUE_TEMPLATE/`: `bug_report.md` (relato de bug), `issue_template.md` (sugestão ou melhoria) e `config.yml` (desativa *issue* em branco e aponta segurança para o relato privado).

### Changed
- **Menu superior**: os itens não quebram mais em duas linhas; abaixo de 1120 px o menu vira o botão ☰.

### Fixed
- O link **GitHub** do menu, que deveria aparecer só no celular, também aparecia no desktop ao lado do botão **Ver no GitHub**.

### Changed
- **`README.md` reescrito** para descrever o site publicado: banner com o `og-image.png`, *badges*, sumário, “O que é”, “O problema que ele resolve”, regras de validação, estrutura completa de `docs/`, seção de segurança do front-end e o passo a passo para recalcular os hashes da CSP.
- **Links de contribuição**: README, `SECURITY.md` e a pergunta “Posso usar o código no meu próprio projeto?” do site passam a apontar para os modelos de *issue*.

### Known issues
- Com o país **Brasil +55** selecionado, um número estrangeiro digitado com `+` (ex.: `+351 912 345 678`) é recusado com o aviso “Número brasileiro tem no máximo 11 dígitos”. Selecionando o país certo na lista, o mesmo número funciona. Detalhes no [ZAPDIRECTCALCULATION.md](https://github.com/gerivanc/ZapDirect/blob/main/ZAPDIRECTCALCULATION.md#-limitações-conhecidas).

---

## [1.0.0] - 2026-12-11

Primeira versão pública, no ar em [zap.gerivan.me](https://zap.gerivan.me/) (GitHub Pages a partir de `docs/`, domínio próprio com HTTPS).

### Added
- **Demo ao vivo** que transforma qualquer número em um link `https://wa.me/<DDI><número>` e abre a conversa no app do celular ou no WhatsApp Web, sem salvar o contato.
- **Seletor de país (DDI)** com 19 opções, Brasil (+55) como padrão.
- **Validação na hora** com avisos em português: dígitos faltando ou sobrando, DDD começando com 0 ou menor que 11, celular sem o 9, limite de 15 dígitos do E.164.
- Aceita o número com parênteses, espaços, traços, sinal de `+` ou prefixo internacional `00`.
- **Mensagem inicial opcional** de até 300 caracteres, com contador e codificação no próprio link.
- **Copiar link**, com a Clipboard API e alternativa para navegadores sem ela; Enter no campo abre a conversa.
- **Seções do site**: como funciona, recursos, tabela de formatos aceitos, documentação com o botão **Baixar README.md** (gerado no navegador), perguntas frequentes e rodapé.
- **Identidade visual** própria, na família do Salve aí na sua Agenda: azul tinta `#1B2A8C`, azul-noite `#0F1747`, amarelo `#FFCF3A` como destaque e o verde `#25D366` do WhatsApp.
- **Ícones e PWA**: `favicon.svg`, `favicon.ico` (16, 32 e 48 px), `favicon-96x96.png`, `apple-touch-icon.png`, `web-app-manifest-192x192.png` e `-512x512.png` (normais e *maskable*), com manifesto de procedência C2PA, e `site.webmanifest` instalável.
- **Prévia social** `og-image.png` (1200×630) com Open Graph e Twitter Card completos.
- `404.html` (“Essa conversa não existe”), `robots.txt`, `sitemap.xml` e `.well-known/security.txt` (RFC 9116).
- `README.md`, `SECURITY.md`, `LICENSE` (MIT), `.gitignore` e o workflow `.github/workflows/static.yml` de deploy no GitHub Pages.

### Security
- **Content-Security-Policy** em `<meta>` com `default-src 'none'`: o CSS e o JavaScript embutidos só rodam pelo hash SHA-256 de cada bloco, sem `'unsafe-inline'` e sem nenhum `style=""`. `img-src 'self' data:`, `manifest-src 'self'`, `base-uri 'none'`, `form-action 'none'`, `object-src 'none'` e `upgrade-insecure-requests`.
- A `404.html` tem a própria CSP, com o hash do estilo dela.
- `referrer` `no-referrer`: o endereço do site não vaza ao abrir o WhatsApp.
- Nenhum backend, cookie, `localStorage`, analytics, fonte ou script de terceiros. A CSP impede até o próprio site de fazer requisições.

---

## Pré-lançamento (versões não publicadas) - 2026-12-11

Etapas de desenvolvimento antes da primeira versão pública. Nenhuma delas chegou a ser publicada.

### [0.2.0] - Site completo com a identidade da família gerivan.me
- Página completa com seletor de DDI, seções de conteúdo, FAQ e README para download.
- Cores trocadas do verde original para a paleta do Salve aí, com fundo quase branco para quem é leigo e abre no celular.
- Links definitivos `github.com/gerivanc/ZapDirect/` e `zap.gerivan.me`.

### [0.1.0] - Protótipo
- Cartão único com campo de número, máscara `(66) 99987-7799`, lista de DDDs brasileiros, mensagem inicial e botões de copiar link e número.

---

#### Copyright © 2026 Gerivan Costa dos Santos
