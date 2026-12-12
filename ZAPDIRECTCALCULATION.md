# 📱 Metodologia de cálculo do ZapDirect

Este documento mostra, por dentro, como o **📱 ZapDirect** transforma o número que você digita em um link do WhatsApp: a limpeza dos dígitos, os prefixos internacionais `+` e `00`, o uso do DDI selecionado, as regras brasileiras de DDD e nono dígito, o limite do padrão E.164, a formatação exibida na tela, a montagem do link `wa.me` e a codificação da mensagem inicial.

Todos os exemplos foram gerados pelo próprio código do repositório: as funções `digitsOnly()`, `analyze()` e `formatDisplay()` foram extraídas do `<script>` do `docs/index.html` e executadas no Node.js, sem nenhuma alteração.

---

# 🧱 Onde ficam os cálculos

Todo o cálculo fica no único `<script>` embutido em `docs/index.html`.

| Função | Papel | Toca na página? |
|---|---|---|
| `digitsOnly(valor)` | Remove tudo o que não for dígito de 0 a 9 | Não |
| `analyze(texto, ddi)` | Decide se o número é nacional ou internacional, aplica as regras e devolve o estado (`empty`, `error`, `warn`, `ok`), a mensagem e o número final | Não |
| `formatDisplay(ddi, local, completo)` | Monta o número exibido no campo **Número** do resultado | Não |
| `render()` | Lê o formulário, chama `analyze()`, monta o link `wa.me`, mostra o aviso e libera ou trava os botões | Sim |

As três primeiras funções só recebem texto e devolvem valores: não leem nem alteram a página. Por isso rodam iguais no navegador e no Node.js.

---

# 🧹 Limpeza dos dígitos

O texto digitado passa por `trim()` e depois por `digitsOnly()`:

```
dígitos = texto.replace(/[^0-9]/g, '')
```

Parênteses, espaços, traços, pontos, letras e emojis somem. O que importa antes da limpeza é só **o primeiro caractere**: se for `+`, o número é tratado como internacional.

| Você digita | Dígitos | Começa com `+`? |
|---|---|---|
| `(66) 99987-77-99` | `66999877799` | Não |
| `+55 66 99987-7799` | `5566999877799` | Sim |
| `0055 66 99987 7799` | `005566999877799` | Não (o `00` é tratado abaixo) |
| `abc` | *(vazio)* | Não |

Se não sobrar nenhum dígito, o app recusa: **“Digite apenas números, no formato (66) 99987-77-99.”** Campo vazio não gera aviso nenhum (estado `empty`) e os botões ficam travados.

---

# 🌍 Nacional ou internacional

**1. Prefixo `00`.** Se o número **não** começa com `+`, começa com `00` e tem **12 dígitos ou mais**, os zeros iniciais são removidos e ele passa a ser tratado como se tivesse `+`:

```
se não tem "+" e dígitos começa com "00" e tamanho ≥ 12:
    dígitos = dígitos sem os zeros do começo
    internacional = sim
```

**2. Caminho internacional.** O número segue por aqui quando começa com `+` **ou** tem **mais de 11 dígitos**:

```
se tamanho < 8   → erro "Número incompleto. Inclua o DDI e confira os dígitos."
se tamanho > 15  → erro "Número muito longo: o WhatsApp aceita até 15 dígitos, contando o DDI."

se dígitos começa com o DDI selecionado:
    completo = dígitos
    local    = dígitos sem o DDI
senão:
    completo = dígitos
    local    = dígitos
    aviso    = "Interpretamos o número completo, com o DDI que você digitou."        (com "+")
             | "Interpretamos como número completo, com DDI. Confira se o DDD está incluído."   (sem "+")
```

O limite de **15 dígitos** é o do padrão internacional **E.164** (DDI + número), usado pelo WhatsApp.

**3. Caminho nacional.** Nos demais casos (sem `+` e até 11 dígitos), o DDI da lista vai na frente:

```
completo = DDI selecionado + dígitos
local    = dígitos
```

---

# 🇧🇷 Regras do Brasil (+55)

Quando o país selecionado é **Brasil +55**, o `local` (DDD + número) passa por estas verificações, nesta ordem:

| # | Condição | Resultado | Mensagem |
|---|---|---|---|
| 1 | Menos de 10 dígitos | ❌ erro | “Faltam dígitos. Use DDD + número, por exemplo (66) 99987-77-99.” |
| 2 | Mais de 11 dígitos | ❌ erro | “Número brasileiro tem no máximo 11 dígitos (DDD + 9). Confira se o DDI +55 está repetido.” |
| 3 | DDD começa com `0` | ❌ erro | “O DDD não pode começar com 0. Exemplo: (66) 99987-77-99.” |
| 4 | DDD menor que 11 | ❌ erro | “O DDD *NN* não existe. Confira os dois primeiros dígitos do número.” |
| 5 | 11 dígitos e o 3º dígito não é `9` | ⚠️ aviso | “Confira: celulares no Brasil começam com 9 depois do DDD.” |
| 6 | 10 dígitos e o 3º dígito é `6`, `7`, `8` ou `9` | ⚠️ aviso | “Confira: se for celular, provavelmente falta o 9 depois do DDD.” |
| — | Nenhuma das anteriores | ✅ ok | “Número válido. O link está pronto para abrir.” |

Observações:

- O app **não usa lista de DDDs**: aceita qualquer DDD de 11 a 99. Isso evita recusar números válidos se a Anatel criar um código novo, mas deixa passar DDDs que não existem (ex.: `20`).
- **Avisos não bloqueiam.** Com ⚠️ o link é gerado e o botão **Abrir no WhatsApp** fica liberado; quem decide é a pessoa.
- O **nono dígito não é inserido** automaticamente. O app só avisa, porque um número de 10 dígitos pode ser um fixo com WhatsApp Business.
- Os avisos 5 e 6 só aparecem se não houver outro aviso antes (ex.: o de DDI interpretado).

---

# 🌐 Outros países

Para qualquer DDI diferente de +55, a única regra extra é o tamanho mínimo do `local`:

```
se local < 6 dígitos → erro "Número incompleto para o DDI selecionado. Confira os dígitos."
```

Não há verificação de código de área nem de prefixo de celular de outros países.

**DDIs da lista (19):** Brasil +55 (padrão), Argentina +54, Bolívia +591, Cabo Verde +238, Chile +56, Colômbia +57, Equador +593, Espanha +34, EUA / Canadá +1, Japão +81, México +52, Moçambique +258, Paraguai +595, Peru +51, Portugal +351, Reino Unido +44, Uruguai +598, Venezuela +58 e Angola +244.

---

# 🔤 Formatação exibida

A linha **Número** do resultado usa `formatDisplay()`:

```
se DDI = 55 e local tem 10 ou 11 dígitos:
    11 dígitos → "+55 (DD) NNNNN-NNNN"
    10 dígitos → "+55 (DD) NNNN-NNNN"
senão:
    "+" + completo                      (sem espaços)
```

| `local` | Exibido |
|---|---|
| `66999877799` | `+55 (66) 99987-7799` |
| `1134567890` | `+55 (11) 3456-7890` |
| `912345678` (Portugal) | `+351912345678` |
| `2125550123` (EUA) | `+12125550123` |

A formatação é só visual: o link usa sempre os dígitos puros.

---

# 🔗 Link do WhatsApp

O link segue o formato público de conversa do WhatsApp:

```
https://wa.me/<completo>
https://wa.me/<completo>?text=<mensagem codificada>
```

- `completo` = DDI + número, **só dígitos**, sem `+`, espaços ou traços.
- A mensagem passa por `trim()`. Se ficar vazia, o `?text=` não é incluído.
- A codificação é `encodeURIComponent()`: acentos, emojis, espaços e símbolos viram sequências `%XX` em UTF-8.

**Exemplo de mensagem**

```
Texto:  Olá! Vi seu anúncio 😊 & quero saber mais.
Link:   https://wa.me/5566999877799?text=Ol%C3%A1!%20Vi%20seu%20an%C3%BAncio%20%F0%9F%98%8A%20%26%20quero%20saber%20mais.
```

O `&` vira `%26`, por isso não quebra o endereço. A mensagem só aparece escrita na caixa de texto da conversa; o envio continua sendo feito pela pessoa.

**Limite da mensagem.** O campo aceita até **300 caracteres** (`maxlength="300"`) e o contador mostra `value.length`. Esse limite conta unidades UTF-16: um emoji como 😊 ocupa 2 das 300.

---

# 🧪 Exemplos reais

Saída da função `analyze()` do site para cada entrada:

| Você digita | País | Estado | Exibido | Link |
|---|---|---|---|---|
| `(66) 99987-77-99` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `66 99987 7799` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `66999877799` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `+55 66 99987-7799` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `5566999877799` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `0055 66 99987 7799` | Brasil +55 | ✅ ok | `+55 (66) 99987-7799` | `https://wa.me/5566999877799` |
| `(11) 3456-7890` | Brasil +55 | ✅ ok | `+55 (11) 3456-7890` | `https://wa.me/551134567890` |
| `66 9987-7799` | Brasil +55 | ⚠️ falta o 9 | `+55 (66) 9987-7799` | `https://wa.me/556699877799` |
| `(66) 89987-7799` | Brasil +55 | ⚠️ não começa com 9 | `+55 (66) 89987-7799` | `https://wa.me/5566899877799` |
| `912 345 678` | Portugal +351 | ✅ ok | `+351912345678` | `https://wa.me/351912345678` |
| `+351 912 345 678` | Portugal +351 | ✅ ok | `+351912345678` | `https://wa.me/351912345678` |
| `(212) 555-0123` | EUA / Canadá +1 | ✅ ok | `+12125550123` | `https://wa.me/12125550123` |
| `6699987` | Brasil +55 | ❌ faltam dígitos | — | — |
| `(06) 99987-7799` | Brasil +55 | ❌ DDD com 0 | — | — |
| `(10) 99987-7799` | Brasil +55 | ❌ DDD 10 | — | — |
| `55 55 66999877799` | Brasil +55 | ❌ mais de 11 dígitos | — | — |
| `+12345678901234567` | Brasil +55 | ❌ mais de 15 dígitos | — | — |
| `12345` | EUA / Canadá +1 | ❌ incompleto | — | — |
| `abc` | Brasil +55 | ❌ sem dígitos | — | — |
| `+351 912 345 678` | **Brasil +55** | ❌ ver limitações | — | — |

---

# 🖱️ Botões e atalhos

| Ação | Como funciona |
|---|---|
| **Abrir no WhatsApp** | É um link (`<a>`) com o endereço `wa.me` no `href`, aberto em nova aba (`target="_blank"`, `rel="noopener"`). Sem número válido, o `href` é removido e o botão fica com `aria-disabled="true"`. |
| **Enter no campo** | Abre a conversa se o link estiver pronto; senão mostra “Digite um número válido antes de abrir o WhatsApp.” |
| **Copiar link** | Usa `navigator.clipboard.writeText()` quando a página está em contexto seguro (HTTPS); se falhar ou não existir, cria um `<textarea>` temporário e usa `document.execCommand('copy')`. Se nada funcionar, pede para copiar à mão. |
| **Baixar README.md** | Junta o texto de `README_LINES` com quebras de linha, cria um `Blob` `text/markdown;charset=utf-8`, baixa como `README.md` e libera o endereço temporário (`URL.revokeObjectURL`) após 5 segundos. Nada sai do navegador. |
| **Ano do rodapé** | `new Date().getFullYear()`, atualizado a cada abertura. |

O cálculo roda de novo a cada tecla no número, a cada troca de país e a cada letra da mensagem.

---

# 🚧 Limitações conhecidas

- **Número estrangeiro com `+` e Brasil selecionado.** Com **Brasil +55** na lista, `+351 912 345 678` vai pelo caminho internacional, não começa com `55`, e o `local` fica com os 12 dígitos completos. Em seguida, as regras do Brasil (que rodam sempre que o DDI selecionado é 55) recusam o número por ter mais de 11 dígitos. **Contorno:** escolher o país do número na lista. A tabela de formatos aceitos do site mostra esse exemplo como aceito; a correção é pular as regras do Brasil quando o número internacional não começa com `55`.
- **Sem lista de DDDs**: qualquer DDD de 11 a 99 passa, inclusive os que não existem.
- **Sem verificação de existência**: o app não sabe se o número tem WhatsApp. Se não tiver, o próprio WhatsApp avisa ao abrir a conversa.
- **Outros países** só têm a regra de tamanho mínimo; não há validação de código de área ou de celular.
- O contador da mensagem conta unidades UTF-16, então emojis gastam 2 caracteres.

---

# 🛡️ Notas de segurança

- Todos os cálculos rodam **no seu navegador**. O número e a mensagem não são enviados a lugar nenhum: só aparecem no link que você decide abrir ou copiar.
- A CSP `default-src 'none'`, sem `connect-src`, impede o próprio site de fazer `fetch` ou qualquer outra conexão.
- O texto do usuário nunca vira HTML: o número exibido e o link entram na página com `textContent`, e a mensagem só entra no link por `encodeURIComponent()`.
- Não há `Math.random()`, cookies, `localStorage` nem identificadores: duas pessoas que digitam o mesmo número recebem exatamente o mesmo link.
- O `rel="noopener"` impede a aba do WhatsApp de controlar a página do ZapDirect, e o `referrer` `no-referrer` evita que o endereço de origem seja enviado.

Experimente em [zap.gerivan.me](https://zap.gerivan.me/).

Mais detalhes no [README.md](https://github.com/gerivanc/ZapDirect/blob/main/README.md) e no [CONTRIBUTING.md](https://github.com/gerivanc/ZapDirect/blob/main/CONTRIBUTING.md).

#### Copyright © 2026 Gerivan Costa dos Santos
