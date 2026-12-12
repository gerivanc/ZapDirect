# ZapDirect v1.0.0

**Data da versão:** 11 de dezembro de 2026

Publicado em 	2026/12/11

Última atualização 	2026/12/11

App web 	[ZapDirect](https://zap.gerivan.me/)

Publicado por 	[gerivanc](https://github.com/gerivanc/)

Contato 	[ask@gerivan.me](mailto:ask@gerivan.me)

Changelog 	[CHANGELOG.md](https://github.com/gerivanc/ZapDirect/blob/main/CHANGELOG.md)

Notas da versão 	[RELEASE.md](https://github.com/gerivanc/ZapDirect/blob/main/RELEASE.md)

Cálculos 	[ZAPDIRECTCALCULATION.md](https://github.com/gerivanc/ZapDirect/blob/main/ZAPDIRECTCALCULATION.md)

Relatar problemas 	[Abrir uma *issue*](https://github.com/gerivanc/ZapDirect/issues/new/choose)

---

## 📋 Visão geral

O **📱 ZapDirect** v1.0.0 está no ar! É a primeira versão pública de um site gratuito que abre uma conversa no **WhatsApp** com qualquer número, **sem salvar o contato na agenda**. Você digita ou cola o número do jeito que ele chegou até você, por exemplo `(66) 99987-77-99`; o app limpa, confere o DDD e a quantidade de dígitos, monta o link oficial `wa.me` e abre a conversa no app do celular ou no WhatsApp Web.

Sem cadastro, sem servidor e sem rastreamento: um único `index.html` com HTML, CSS e JavaScript puros no GitHub Pages, com CSP por hash SHA-256 e instalável no celular e no computador.

---

## ✨ Recursos

- **Do número ao WhatsApp em segundos**: link `https://wa.me/<DDI><número>`, sem salvar contato.
- **Seletor de país (DDI)** com 19 opções e Brasil (+55) como padrão; números com `+` ou `00` também são entendidos.
- **Validação na hora**, com avisos em português que explicam o que corrigir.
- **Mensagem inicial opcional** de até 300 caracteres, já escrita na conversa. O envio continua sendo seu.
- **Copiar link** para botões, assinaturas de e-mail, bio ou QR Code; Enter no campo abre a conversa.
- **Baixar README.md** direto da página, gerado no navegador.
- **Visual limpo e mobile first**, na família do Salve aí na sua Agenda, com foco visível, rótulos e avisos lidos por leitor de tela.
- **PWA instalável**, com ícones normais e *maskable* e prévia social `og-image.png`.
- **Segurança**: CSP `default-src 'none'` com hash dos blocos embutidos, `no-referrer`, nenhum cookie, `localStorage` ou script de terceiros, `security.txt` (RFC 9116) e página 404 própria.

---

## ⚠️ Problema conhecido

Com **Brasil +55** selecionado, um número estrangeiro digitado com `+` (ex.: `+351 912 345 678`) é recusado. **Contorno:** escolha o país do número na lista (ex.: Portugal +351) e digite o número sem o DDI. Detalhes no [ZAPDIRECTCALCULATION.md](https://github.com/gerivanc/ZapDirect/blob/main/ZAPDIRECTCALCULATION.md#-limitações-conhecidas).

---

# 📋 Requisitos

**Para usar:** só um navegador atualizado (Chrome, Edge, Firefox, Safari ou Samsung Internet), no computador ou no celular, e o WhatsApp instalado ou o WhatsApp Web conectado.

**Para desenvolver:** Git e Python 3 (servidor local e cálculo dos hashes da CSP). Não há dependências npm nem pip.

```bash
sudo apt update
sudo apt install git python3
```

Depois de instalar, confira as versões:

```bash
git --version
python3 --version
```

---

# 💾 Instalação local

Clone o repositório e sirva a pasta `docs/`:

```bash
git clone https://github.com/gerivanc/ZapDirect.git
cd ZapDirect
python3 -m http.server 8000 -d docs
```

Abra <http://localhost:8000/>. Prefira o servidor local a abrir o arquivo direto (`file://`), para os ícones e o manifesto carregarem como no ar.

Confira se os hashes da CSP batem com o CSS e o JavaScript embutidos (script completo no [README](https://github.com/gerivanc/ZapDirect#️-recalcular-os-hashes-da-csp)). Saída esperada: um hash para o `style` e um para o `script` do `index.html`, e um para o `style` da `404.html`, todos iguais aos da `<meta http-equiv="Content-Security-Policy">`.

---

# 🛠 Como usar

### Abrir uma conversa

1. Acesse [zap.gerivan.me](https://zap.gerivan.me/).
2. Confira o país em **País / DDI** (Brasil +55 vem marcado).
3. Digite ou cole o número em **Número de celular**, com ou sem parênteses, espaços e traços.
4. Leia o aviso abaixo do campo: verde quando está pronto, amarelo quando vale conferir, vermelho quando falta corrigir.
5. Toque em **Abrir no WhatsApp** (ou aperte Enter).

### Mandar uma mensagem pronta

1. Abra **Adicionar mensagem inicial (opcional)**.
2. Escreva o texto (até 300 caracteres).
3. Toque em **Abrir no WhatsApp**: a mensagem aparece escrita na conversa e só é enviada quando você tocar em enviar.

### Copiar o link

Toque em **Copiar link** e cole onde precisar. O endereço segue o formato oficial:

```
https://wa.me/5566999877799?text=Ol%C3%A1!
```

> 🔐 **Dica**: o ZapDirect não confere se o número tem WhatsApp. Se a conta não existir, o próprio WhatsApp avisa ao abrir a conversa.

### Instalar como app

- **Android (Chrome):** menu ⋮ → **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone/iPad (Safari):** Compartilhar → **Adicionar à Tela de Início**.
- **Windows, macOS, Linux (Chrome/Edge):** ícone de instalar na barra de endereço.

---

# 🚀 Publicando uma nova versão

1. Registre as mudanças no [CHANGELOG.md](https://github.com/gerivanc/ZapDirect/blob/main/CHANGELOG.md), movendo o bloco `[Unreleased]` para a nova versão com a data.
2. Se mexeu no `<style>` ou no `<script>` do `docs/index.html` ou da `docs/404.html`, **recalcule os hashes da CSP** e atualize a `<meta http-equiv="Content-Security-Policy">`.
3. Atualize este `RELEASE.md` e, se mudar alguma regra de validação, o [ZAPDIRECTCALCULATION.md](https://github.com/gerivanc/ZapDirect/blob/main/ZAPDIRECTCALCULATION.md) e a tabela de formatos aceitos do site e do README.
4. Teste com `python3 -m http.server 8000 -d docs`: página formatada, link `wa.me` gerado ao digitar e console sem violação de CSP.
5. Envie para `main`, confira a Action **Deploy static content to Pages** verde e abra [zap.gerivan.me](https://zap.gerivan.me/) e [`/.well-known/security.txt`](https://zap.gerivan.me/.well-known/security.txt).
6. Crie a Release no GitHub com a tag `vX.Y.Z`.

---

## 📬 Feedback

Ajude a melhorar o projeto abrindo uma *issue* pelos [modelos disponíveis](https://github.com/gerivanc/ZapDirect/issues/new/choose) ou escrevendo para [ask@gerivan.me](mailto:ask@gerivan.me).

Obrigado por usar o **ZapDirect**! Do número ao WhatsApp, sem salvar contato. 📱

---

#### Copyright © 2026 Gerivan Costa dos Santos
