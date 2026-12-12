<div align="center">

<img src="docs/favicon.svg" alt="" width="96" height="96">

# ZapDirect

### *Do número ao WhatsApp, sem salvar contato. Cole o celular do jeito que ele chegou até você e a conversa abre na hora.*

[![Site](https://img.shields.io/badge/site-zap.gerivan.me-FFCF3A?style=for-the-badge&labelColor=1B2A8C)](https://zap.gerivan.me/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/gerivanc/ZapDirect/static.yml?branch=main&style=for-the-badge&label=deploy&labelColor=1B2A8C)](https://github.com/gerivanc/ZapDirect/actions/workflows/static.yml)
[![Hospedagem](https://img.shields.io/badge/hospedagem-GitHub%20Pages-25D366?style=for-the-badge&logo=github&labelColor=1B2A8C)](https://pages.github.com/)
[![Servidor](https://img.shields.io/badge/servidor-nenhum-FFCF3A?style=for-the-badge&labelColor=1B2A8C)](#-privacidade)
[![CSP](https://img.shields.io/badge/CSP-hash%20SHA--256-25D366?style=for-the-badge&labelColor=1B2A8C)](#️-segurança-do-front-end)
[![PWA](https://img.shields.io/badge/PWA-instalável-FFCF3A?style=for-the-badge&labelColor=1B2A8C)](#-funcionalidades)
[![Licença MIT](https://img.shields.io/badge/licença-MIT-25D366?style=for-the-badge&labelColor=1B2A8C)](LICENSE)

**🌐 Usar agora:** [**zap.gerivan.me**](https://zap.gerivan.me/)

<img src="docs/og-image.png" alt="Ícone azul de balão de conversa com seta ao lado do título Do número ao WhatsApp, sem salvar contato" width="720">

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [O problema que ele resolve](#-o-problema-que-ele-resolve)
3. [Demo ao vivo](#-demo-ao-vivo)
4. [Funcionalidades](#-funcionalidades)
5. [Como usar](#-como-usar)
6. [Como o número é validado](#-como-o-número-é-validado)
7. [Formatos aceitos](#-formatos-aceitos)
8. [Estrutura do projeto](#️-estrutura-do-projeto)
9. [Rodando localmente](#️-rodando-localmente)
10. [Publicação no GitHub Pages](#️-publicação-no-github-pages)
11. [Segurança do front-end](#️-segurança-do-front-end) e [recálculo dos hashes da CSP](#️-recalcular-os-hashes-da-csp)
12. [Privacidade](#-privacidade)
13. [ZapDirect vs. caminho tradicional](#-zapdirect-vs-caminho-tradicional)
14. [Documentação do projeto](#-documentação-do-projeto)
15. [Contribuindo](#-contribuindo)
16. [Licença](#-licença)

---

## 📌 O que é

**ZapDirect** é um site gratuito que abre uma conversa no **WhatsApp** com qualquer número, **sem salvar o contato na agenda**. Você digita ou cola o número, por exemplo `(66) 99987-77-99`; o app limpa, confere o DDD e a quantidade de dígitos, monta o link oficial `wa.me` e abre a conversa no aplicativo do celular ou no WhatsApp Web do computador.

- **Sem cadastro.** Não existe conta no ZapDirect.
- **Sem servidor.** É um site estático no GitHub Pages: um único `index.html` com HTML, CSS e JavaScript puros, sem framework e sem dependências.
- **Sem rastreamento.** Nenhum analytics, nenhum cookie, nenhuma fonte ou script de terceiros. A CSP impede até o próprio site de fazer requisições.
- **Para qualquer país.** Brasil (+55) vem marcado e a lista traz mais 18 países; números com `+` ou `00` também funcionam.
- **Instalável** no celular e no computador, como um aplicativo.

## 🎯 O problema que ele resolve

No Brasil, muita conversa começa com um número solto: o telefone de um anúncio, o contato do eletricista que o vizinho passou, o cliente que mandou o número por e-mail. Para responder no WhatsApp, o caminho de sempre é **salvar o contato**, esperar a lista atualizar, procurar o nome e só então escrever. A agenda fica cheia de “Fulano do anúncio” que você nunca mais vai usar.

O ZapDirect encurta esse caminho:

- **um campo só**, que aceita o número com parênteses, espaços, traços, `+55` ou `0055`;
- **aviso na hora** quando falta o DDD, sobra dígito ou o celular parece estar sem o 9;
- **mensagem inicial opcional**, para a conversa já abrir com o texto escrito;
- **link pronto para copiar**, para usar em botões, assinaturas, bio ou QR Code.

## 🌐 Demo ao vivo

- 🚀 **Aplicação:** https://zap.gerivan.me/
- 📁 **Código-fonte:** https://github.com/gerivanc/ZapDirect/
- 🐛 **Reportar problema ou sugerir melhoria:** https://github.com/gerivanc/ZapDirect/issues/new/choose
- 📋 **Notas da versão:** [RELEASE.md](RELEASE.md) · **Histórico:** [CHANGELOG.md](CHANGELOG.md)
- 👤 **Autor:** https://github.com/gerivanc/

## ✨ Funcionalidades

- **Aceita o número em qualquer formato:** parênteses, espaços, traços, só dígitos, sinal de `+` ou prefixo internacional `00`.
- **Seleção de país (DDI):** Brasil (+55) vem marcado, e a lista traz mais 18 países, como Portugal, Argentina, EUA/Canadá, Angola e Moçambique.
- **Validação na hora, com avisos em português:** confere o DDD e a quantidade de dígitos e explica o que corrigir.
- **Mensagem inicial opcional:** até 300 caracteres, já escrita na conversa. O envio continua sendo feito por você no WhatsApp.
- **Copiar link:** o endereço `wa.me` gerado pode ir para botões, assinaturas de e-mail, bio ou QR Code.
- **README para download:** a seção de documentação do site gera o arquivo Markdown direto no navegador.
- **Privacidade por design:** sem backend, sem cookies, sem `localStorage`, sem analytics e sem fontes ou scripts de terceiros.
- **Interface limpa e mobile first:** pensada para quem abre no celular, inclusive quem não é técnico.
- **Acessível:** link para pular direto à demonstração, foco visível, rótulos nos campos e avisos lidos por leitor de tela.
- **Instalável como app (PWA):** manifesto com ícones normais e `maskable` para Android, iOS e desktop.

## 🚀 Como usar

1. Abra https://zap.gerivan.me/ e confira o país selecionado (Brasil +55 é o padrão).
2. Digite ou cole o número. Pode ser com parênteses, espaços ou traços.
3. Se quiser, abra **“Adicionar mensagem inicial”** e escreva o texto.
4. Toque em **“Abrir no WhatsApp”** (ou aperte Enter). No celular abre o app; no computador, o WhatsApp Web.
5. Precisa só do endereço? Use **“Copiar link”**.

## 🧠 Como o número é validado

Toda a lógica está na função `analyze()` do `docs/index.html`. A explicação completa, com as mensagens exatas e exemplos gerados pelo próprio código, está no [ZAPDIRECTCALCULATION.md](ZAPDIRECTCALCULATION.md).

| Situação | O que o app faz |
| --- | --- |
| Número começa com `+` ou tem mais de 11 dígitos | Trata como número internacional completo (8 a 15 dígitos, limite do padrão E.164) |
| Número começa com `00` e tem 12 dígitos ou mais | Remove o `00` e trata como internacional |
| Número começa com o DDI selecionado | Usa o número como está, sem repetir o DDI |
| Número internacional com outro DDI | Aceita e avisa que interpretou o DDI digitado |
| Brasil: menos de 10 ou mais de 11 dígitos | Recusa e explica o formato DDD + número |
| Brasil: DDD começando com `0` ou menor que 11 | Recusa e pede para conferir os dois primeiros dígitos |
| Brasil: 11 dígitos sem `9` depois do DDD | Aceita e avisa que celulares começam com 9 |
| Brasil: 10 dígitos começando com 6, 7, 8 ou 9 | Aceita e avisa que provavelmente falta o 9 |
| Brasil: fixo com 10 dígitos (ex.: `(11) 3456-7890`) | Aceita, porque números fixos podem usar o WhatsApp Business |
| Outros países: menos de 6 dígitos | Recusa como número incompleto |

O link final segue o formato oficial `https://wa.me/<DDI><número>?text=<mensagem codificada>`.

## 📱 Formatos aceitos

| Você digita | O app entende |
| --- | --- |
| `(66) 99987-77-99` | `+55 (66) 99987-7799` |
| `66 99987 7799` | `+55 (66) 99987-7799` |
| `66999877799` | `+55 (66) 99987-7799` |
| `+55 66 99987-7799` | `+55 (66) 99987-7799` |
| `0055 66 99987 7799` | `+55 (66) 99987-7799` |
| `(11) 3456-7890` | `+55 (11) 3456-7890` |
| `+351 912 345 678` (com Portugal +351 selecionado) | `+351912345678` |

> ⚠️ **Problema conhecido:** com Brasil +55 selecionado, um número estrangeiro digitado com `+` é recusado. Escolha o país do número na lista. Detalhes nas [limitações conhecidas](ZAPDIRECTCALCULATION.md#-limitações-conhecidas).

## 🗂️ Estrutura do projeto

```
ZapDirect/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md            # modelo de relato de bug
│   │   ├── issue_template.md        # modelo de sugestão ou melhoria
│   │   └── config.yml               # desativa issue em branco e aponta segurança para o relato privado
│   └── workflows/
│       └── static.yml               # deploy da pasta docs/ no GitHub Pages
│
├── docs/                            # tudo o que vai para o ar
│   ├── .well-known/
│   │   └── security.txt             # contato de segurança (RFC 9116)
│   ├── .nojekyll
│   ├── 404.html                     # página "Essa conversa não existe"
│   ├── privacidade.html             # Política de Privacidade e Termos de Uso (link no menu do site)
│   ├── CNAME                        # zap.gerivan.me
│   ├── index.html                   # site completo: HTML, CSS e JS embutidos
│   ├── favicon.svg
│   ├── favicon.ico                  # 16, 32 e 48 px
│   ├── favicon-96x96.png
│   ├── apple-touch-icon.png         # 180 px
│   ├── web-app-manifest-192x192.png
│   ├── web-app-manifest-512x512.png
│   ├── og-image.png                 # 1200x630, prévia ao compartilhar o link
│   ├── site.webmanifest
│   ├── robots.txt
│   └── sitemap.xml
│
├── .gitignore
├── CHANGELOG.md                     # histórico de versões (Keep a Changelog + SemVer)
├── CONTRIBUTING.md                  # como contribuir: ambiente, padrões, CSP e testes
├── LICENSE
├── PRIVACIDADE-E-TERMOS.md          # Política de Privacidade e Termos de Uso (mesmo texto da página)
├── README.md
├── RELEASE.md                       # notas da versão atual
├── SECURITY.md                      # como relatar vulnerabilidades
└── ZAPDIRECTCALCULATION.md          # metodologia de cálculo da validação e do link
```

Os ícones publicados trazem manifesto de procedência **C2PA** embutido.

## 🛠️ Rodando localmente

Não há build, dependências ou instalação. O site é um único `index.html` com CSS e JavaScript embutidos.

```bash
git clone https://github.com/gerivanc/ZapDirect.git
cd ZapDirect/docs
python3 -m http.server 8000
```

Depois abra http://localhost:8000. Prefira o servidor local a abrir o arquivo direto (`file://`), para os ícones e o manifesto carregarem como no ar.

## ☁️ Publicação no GitHub Pages

1. Envie os arquivos para o branch `main`.
2. Em **Settings → Pages**, escolha **Source: GitHub Actions**. O workflow `.github/workflows/static.yml` publica a pasta `docs/`.
3. O domínio próprio está em `docs/CNAME` (`zap.gerivan.me`).
4. No painel do domínio, aponte o subdomínio para o Pages e marque **Enforce HTTPS**.
5. Depois do deploy, confira se `https://zap.gerivan.me/.well-known/security.txt` abre. Pastas que começam com ponto podem ficar de fora em algumas versões da action de upload.

## 🛡️ Segurança do front-end

O GitHub Pages não deixa definir cabeçalhos HTTP próprios. Por isso a política de segurança vai no `<head>` como `<meta http-equiv="Content-Security-Policy">`:

| Diretiva | Valor | Efeito |
| --- | --- | --- |
| `default-src` | `'none'` | Bloqueia tudo que não for liberado abaixo, inclusive `fetch` e conexões externas |
| `script-src` | `'sha256-…'` | Só roda o `<script>` embutido cujo hash bate |
| `style-src` | `'sha256-…'` | Só aplica o `<style>` embutido cujo hash bate; não há `style=""` inline |
| `img-src` | `'self' data:` | Ícones do próprio site e o SVG da seta do seletor |
| `manifest-src` | `'self'` | Manifesto PWA do próprio domínio |
| `base-uri`, `form-action`, `object-src` | `'none'` | Impede troca de `<base>`, envio de formulário e plugins |
| `upgrade-insecure-requests` | — | Força HTTPS |

Também ficam no `<head>` o `referrer` `no-referrer` (nenhum endereço de origem vaza ao abrir o WhatsApp) e o `color-scheme`. A `404.html` e a `privacidade.html` têm a própria CSP, com o hash do `<style>` de cada uma; nenhuma das duas tem JavaScript.

### ⚠️ Recalcular os hashes da CSP

Qualquer mudança no conteúdo entre `<style>` e `</style>` ou entre `<script>` e `</script>`, até um espaço ou uma quebra de linha, muda o hash. Se o hash antigo ficar na CSP, **o navegador bloqueia o estilo ou o script** e a página aparece sem formatação ou com a demo parada.

Depois de editar, gere os hashes novos a partir da pasta do repositório:

```bash
python3 - <<'EOF'
import re, hashlib, base64
for arquivo in ("docs/index.html", "docs/404.html", "docs/privacidade.html"):
    html = open(arquivo, encoding="utf-8").read()
    for tag in ("style", "script"):
        for bloco in re.findall(rf"<{tag}>(.*?)</{tag}>", html, flags=re.S):
            h = base64.b64encode(hashlib.sha256(bloco.encode("utf-8")).digest()).decode()
            print(f"{arquivo}  {tag}-src  'sha256-{h}'")
EOF
```

Troque o valor correspondente em `script-src` e `style-src` na `<meta http-equiv="Content-Security-Policy">` de cada arquivo.

- O comentário no topo do `<head>` não pode conter as palavras `<style>` ou `<script>` com sinais de menor e maior, senão a expressão acima captura o trecho errado.
- Atalho: se o hash estiver errado, o console do Chrome (F12) mostra o bloqueio e já informa o `sha256-…` que o navegador esperava.
- Teste sempre com `python3 -m http.server` antes de enviar: a página precisa carregar formatada e o link `wa.me` precisa aparecer ao digitar um número.

## 🔒 Privacidade

A [Política de Privacidade e Termos de Uso](https://zap.gerivan.me/privacidade.html) completa está no site (link **Privacidade e Termos** no menu) e no arquivo [`PRIVACIDADE-E-TERMOS.md`](PRIVACIDADE-E-TERMOS.md). Em resumo:

- Nenhum número é enviado para servidor: a validação e o link são gerados no navegador.
- Sem cookies, sem `localStorage`, sem analytics, sem fontes ou scripts de terceiros. A CSP impede até o próprio site de fazer requisições.
- Ao tocar em “Abrir no WhatsApp”, você sai do site e passa a usar o WhatsApp, que aplica a própria política de privacidade.
- O ZapDirect é um projeto independente, sem vínculo com o WhatsApp ou com a Meta. Ele usa apenas o endereço público `wa.me`.

## 🆚 ZapDirect vs. caminho tradicional

| Ação | Método tradicional | Com o ZapDirect |
| --- | --- | --- |
| Salvar contato | Obrigatório | ❌ Nenhum |
| Tempo até abrir a conversa | 30 a 60 segundos | ~5 segundos |
| Poluir a agenda | Sim | Não |
| Números de outros países | Precisa digitar o DDI certo | Seletor de país ou `+` na frente |
| Funciona em Android, iPhone e computador | Depende | Sim (link `wa.me`) |
| Precisa instalar app ou fazer cadastro | Não | Não |

## 📚 Documentação do projeto

| Arquivo | O que tem |
|---|---|
| [`RELEASE.md`](RELEASE.md) | Notas da versão atual, requisitos, instalação local, uso e como publicar uma nova versão |
| [`CHANGELOG.md`](CHANGELOG.md) | Histórico de mudanças (Keep a Changelog + SemVer) |
| [`ZAPDIRECTCALCULATION.md`](ZAPDIRECTCALCULATION.md) | Metodologia de cálculo: limpeza dos dígitos, `+` e `00`, DDI, regras de DDD e nono dígito, limite E.164, formatação, link `wa.me` e codificação da mensagem |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Como contribuir: ambiente, padrões de código, CSP por hash, visual e testes |
| [`SECURITY.md`](SECURITY.md) | Como relatar vulnerabilidades e o modelo de segurança |
| [`PRIVACIDADE-E-TERMOS.md`](PRIVACIDADE-E-TERMOS.md) | Política de Privacidade e Termos de Uso (LGPD), também publicada em [zap.gerivan.me/privacidade.html](https://zap.gerivan.me/privacidade.html) |
| [Modelos de *issue*](https://github.com/gerivanc/ZapDirect/issues/new/choose) | Relato de bug e sugestão ou melhoria |

## 🤝 Contribuindo

Issues e pull requests são bem-vindos. Antes de começar, leia o [CONTRIBUTING.md](CONTRIBUTING.md). Descreva o problema, o formato de número envolvido e o navegador usado. Mudanças nas regras de validação devem vir com os exemplos correspondentes na tabela de formatos aceitos. Se mexer no CSS ou no JS, recalcule os hashes da CSP.

Toda *issue* parte de um modelo, porque as *issues* em branco estão desativadas:

| Modelo | Quando usar |
| --- | --- |
| [🐛 Relato de bug](https://github.com/gerivanc/ZapDirect/issues/new?template=bug_report.md) | Número recusado ou aceito errado, botão que não funciona, problema no app instalado |
| [💡 Sugestão ou melhoria](https://github.com/gerivanc/ZapDirect/issues/new?template=issue_template.md) | Novos países na lista de DDI, recursos, visual, acessibilidade ou documentação |
| [📋 Todos os modelos](https://github.com/gerivanc/ZapDirect/issues/new/choose) | Tela de escolha, com os links de segurança e de contato |

Os arquivos dos modelos ficam em [`.github/ISSUE_TEMPLATE/`](https://github.com/gerivanc/ZapDirect/tree/main/.github/ISSUE_TEMPLATE).

- 🔐 Falhas de segurança: siga o [SECURITY.md](SECURITY.md) e relate de forma privada, sem abrir *issue* pública.
- ✉️ Dúvidas: [ask@gerivan.me](mailto:ask@gerivan.me).

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para os detalhes.

---

**ZapDirect - WhatsApp sem salvar contato** © 2025 - 2026 - Gerivan Costa dos Santos
