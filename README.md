# 📱 ZapDirect - WhatsApp sem salvar contato

**Abra uma conversa no WhatsApp a partir de qualquer celular, digitando só o número. Nada é salvo na agenda, nenhum dado sai do seu navegador.**

🌐 **Site oficial:** https://zap.gerivan.me/

<p>
  <img alt="Status" src="https://img.shields.io/badge/status-online-25D366">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-blue">
  <img alt="Sem backend" src="https://img.shields.io/badge/backend-nenhum-inactive">
  <img alt="Mobile first" src="https://img.shields.io/badge/mobile--first-sim-128C7E">
</p>

---

## 📌 Visão geral

O **ZapDirect** resolve uma tarefa pequena e chata do dia a dia: falar com alguém no WhatsApp **sem adicionar o contato**. Você digita o número de celular com DDD (por exemplo, `(66) 99987-7799`), o app valida o DDD, aplica a regra do nono dígito, monta o link `wa.me` e abre a conversa direto no aplicativo.

Tudo acontece **no navegador**. Não existe servidor, banco de dados, cadastro ou histórico: o número que você digita não é enviado para lugar nenhum.

## 🌐 Demo ao vivo

- 🚀 **Aplicação:** https://zap.gerivan.me/
- 📁 **Código-fonte:** https://github.com/gerivanc/ZapDirect/
- 🐛 **Reportar problema:** https://github.com/gerivanc/ZapDirect/issues
- 👤 **Autor:** https://github.com/gerivanc/

## ✨ Funcionalidades

- **Formatação automática** enquanto você digita: `(66) 99987-7799`.
- **Aceita número colado em qualquer formato:** com `+55`, espaços, traços, parênteses, pontos ou só dígitos.
- **Validação real de DDD:** os 67 DDDs em uso no Brasil são conferidos.
- **Regra do nono dígito:** completa automaticamente celulares antigos de 8 dígitos e recusa números fixos.
- **Mensagem inicial opcional:** abre a conversa já com o texto pronto.
- **Copiar link** e **copiar número** com um toque.
- **Privacidade por design:** sem cookies, sem analytics, sem requisições externas.
- **Interface limpa e mobile first:** pensada para quem abre no celular, inclusive quem não é técnico.
- **Tema claro e escuro** automático, conforme o sistema do visitante.
- **Acessível:** foco visível, rótulos nos campos, avisos anunciados por leitor de tela.

## 🚀 Como usar

1. **Digite o número** com DDD no campo principal. A máscara é aplicada sozinha.
2. **Escreva uma mensagem** (opcional) para já abrir a conversa com o texto.
3. **Toque em “Abrir no WhatsApp”**. O app abre na conversa, sem você ter salvado nenhum contato.
4. **Precisa do link puro?** Use “Copiar link” e cole onde quiser (site, bio, e-mail, QR Code).

## 🧠 Como o número é validado

| Verificação | Regra aplicada |
| --- | --- |
| Prefixo do país | `+55` é removido se vier junto (Brasil) |
| Tamanho | DDD + 8 ou 9 dígitos |
| DDD | Precisa estar na lista dos 67 DDDs válidos |
| Celular | Depois do DDD, o número deve começar com `9` |
| Número antigo de 8 dígitos | Se começar com 6, 7, 8 ou 9, recebe o nono dígito |
| Telefone fixo | Recusado com aviso claro (começa com 2, 3, 4 ou 5) |

## 📱 Formatos aceitos

| Você digita | Resultado |
| --- | --- |
| `(66) 99987-7799` | `+55 66 99987-7799` |
| `66999877799` | `+55 66 99987-7799` |
| `+55 66 99987-7799` | `+55 66 99987-7799` |
| `66 9 9987 7799` | `+55 66 99987-7799` |
| `(66) 9987-7799` | `+55 66 99987-7799` (nono dígito aplicado) |
| `(66) 3212-1010` | Aviso: número fixo, não abre conversa |

## 🗂️ Estrutura do projeto

```
ZapDirect/
├── .github/
│   └── workflows/
│       └── static.yml
│
├── docs/
│   ├── .nojekyll
│   ├── CNAME
│   ├── index.html
│   └── site.webmanifest
│
├── .gitignore
├── LICENSE
├── README.md
└── SECURITY.md
```

## 🛠️ Rodando localmente

Não há build, dependências ou instalação. É HTML, CSS e JavaScript puros em um único arquivo.

```bash
git clone https://github.com/gerivanc/ZapDirect.git
cd ZapDirect/docs
python3 -m http.server 8000
```

Depois abra http://localhost:8000. Também funciona abrindo `docs/index.html` direto no navegador.

## ☁️ Publicação no GitHub Pages

1. Envie os arquivos para o branch `main`.
2. Em **Settings → Pages**, escolha **Source: GitHub Actions**. O workflow `.github/workflows/static.yml` já publica a pasta `docs/`.
3. O domínio próprio é definido em `docs/CNAME` (hoje `zap.gerivan.me`). Ajuste se o subdomínio for outro.
4. No painel do seu domínio, aponte o subdomínio para o Pages e marque **Enforce HTTPS**.
5. Opcional: cadastre o site no Google Search Console e envie a URL.

## 🔒 Privacidade

- Nenhum número é enviado para servidor: a validação e o link são gerados no navegador.
- Sem cookies, sem `localStorage`, sem analytics, sem fontes ou scripts de terceiros.
- Constam apenas as bibliotecas nativas do navegador (HTML, CSS, JavaScript).
- Ao clicar em “Abrir no WhatsApp”, você sai do site e passa a usar o WhatsApp, que aplica a própria política de privacidade.

## 🆚 ZapDirect vs. caminho tradicional

| Ação | Método tradicional | Com o ZapDirect |
| --- | --- | --- |
| Salvar contato | Obrigatório | ❌ Nenhum |
| Tempo até abrir a conversa | 30 a 60 segundos | ~5 segundos |
| Poluir a agenda | Sim | Não |
| Funciona em Android e iPhone | Depende | Sim (link `wa.me`) |
| Precisa instalar app | Não | Não |
| Precisa de cadastro | Não | Não |

## 🤝 Contribuindo

Sugestões de DDDs novos, formatos de telefone de outros países ou melhorias de acessibilidade são bem-vindas.

- 🐛 Abra uma issue: https://github.com/gerivanc/ZapDirect/issues
- 🔧 Envie um pull request com uma descrição curta do que mudou.

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para os detalhes.

---

**ZapDirect - WhatsApp sem salvar contato** © 2025 - 2026 - Gerivan Costa dos Santos
