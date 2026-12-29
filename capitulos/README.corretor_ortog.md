<div align="center">
  
| [⬅️ Seção Anterior](README.acelerar_compilacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) |
| :--- | :---: |
</div>

---

# Corretores Ortográficos

Para contribuir com o processo de escrita, é conveniente um revisor ortográfico que rode no programa de escrita. Nesse sentido, vale à pena destacar algumas opções:

## LTeX+

Essa é uma extensão do próprio aplicativo, podendo rodar off-line e sem exigir grande poder computacional, excelente para capturar erros rápidos de ortografia e concordância.

### Instalação
---
Essa extensão depende de um interpretador **[JAVA](https://adoptium.net/en-GB/temurin)** para rodar, sendo necessário tê-lo instalado. Nesse sentido, após baixar o interpretador, instale pela aba Extensões (`Ctrl + Shift + X`) do VS Code o corretor:

 * **[LTeX+](https://ltex-plus.github.io/ltex-plus/vscode-ltex-plus/installation-usage-vscode-ltex-plus.html)**: corretor ortográfico para língua inglesa e portuguesa. Caso já tenha outro corretor, é dispensável.


### Configuração do `settings.json`
---
Se o corretor for executado seguindo os padrões de instalação, é comum que ocorram erros como: apontar erros gramaticais nos comandos LaTeX, travar o programa por uso excessivo de memória RAM, erro de língua de correção, dentre outros. Por isso, recomenda-se configurar algumas preferências de usuário, para tal:

1. Abra a paleta de comandos com `Ctrl + Shift + P`.
2. Digite e selecione **`Preferences: Open User Settings (JSON)`**.
3. Adicione as configurações desejadas dentro das chaves `{ ... }`.

> **Cuidado:** atente-se ao uso das vírgulas, aspas e dois-pontos.

Os comandos serão especificados à seguir.

#### Definindo linguagem e evitando alertas falsos

Estas opções configuram a revisão em **português (Brasil)** com foco em escrita acadêmica e impedem que o corretor aponte falsos erros em equações, tabelas, códigos e citações:

```json
{
    "ltex.language": "pt-BR",
    "ltex.additionalRules.motherTongue": "pt-BR",
    "ltex.additionalRules.enablePickyRules": true,
    "ltex.diagnosticSeverity": {
        "MORFOLOGIK_RULE_PT_BR": "error",
        "default": "hint"
    },
    "ltex.statusBarItem": true,
    "ltex.clearDiagnosticsWhenClosingFile": true,
    "ltex.latex.commands": {
        "\\documentclass[]{}": "ignore",
        "\\documentclass{}": "ignore",
        "\\usepackage[]{}": "ignore",
        "\\usepackage{}": "ignore",
        "\\input{}": "ignore",
        "\\include{}": "ignore",
        "\\bibliography{}": "ignore",
        "\\bibliographystyle{}": "ignore",
        "\\addbibresource{}": "ignore",
        "\\newcommand{}{}": "ignore",
        "\\newcommand{}[]{}": "ignore",
        "\\renewcommand{}{}": "ignore",
        "\\DeclareMathOperator{}{}": "ignore",
        "\\label{}": "ignore",
        "\\ref{}": "ignore",
        "\\eqref{}": "ignore",
        "\\pageref{}": "ignore",
        "\\autoref{}": "ignore",
        "\\cref{}": "ignore",
        "\\Cref{}": "ignore",
        "\\url{}": "ignore",
        "\\href{}{}": "dummy",
        "\\cite{}": "dummy",
        "\\cite[]{}": "dummy",
        "\\citet{}": "dummy",
        "\\citep{}": "dummy",
        "\\citeonline{}": "dummy",
        "\\apud{}{}": "dummy",
        "\\includegraphics[]{}": "ignore",
        "\\includegraphics{}": "ignore",
        "\\graphicspath{}": "ignore",
        "\\lstset{}": "ignore",
        "\\lstinline{}": "dummy",
        "\\verb||": "dummy",
        "\(\texttt{}\)": "dummy",
        "\\todo{}": "ignore",
        "\(\color{}\)": "ignore",
        "\(\textcolor{}{}\)": "vowelDummy",
        "\\vspace{}": "ignore",
        "\\hspace{}": "ignore",
        "\\setlength{}{}": "ignore",
        "\\setcounter{}{}": "ignore"
    },
    "ltex.latex.environments": {
        "equation": "ignore",
        "equation*": "ignore",
        "align": "ignore",
        "align*": "ignore",
        "gather": "ignore",
        "gather*": "ignore",
        "multline": "ignore",
        "multline*": "ignore",
        "eqnarray": "ignore",
        "eqnarray*": "ignore",
        "lstlisting": "ignore",
        "minted": "ignore",
        "verbatim": "ignore",
        "tikzpicture": "ignore",
        "tikzcd": "ignore",
        "pgfpicture": "ignore",
        "tabular": "ignore",
        "tabularx": "ignore",
        "longtable": "ignore",
        "array": "ignore"
    }
}
```

* **Revisão em PT-BR rigorosa (`language`, `enablePickyRules`, `diagnosticSeverity`):** Ativa regras estilísticas avançadas para português, marcando erros ortográficos em vermelho (`error`) e sugestões de estilo de forma discreta (`hint`).
* **Filtros para LaTeX (`latex.commands`, `latex.environments`):** Ignora ambientes matemáticos, tabelas, blocos de código e gráficos (`ignore`), enquanto trata citações como `\cite` e `\apud` como palavras neutras (`dummy`) para validar a gramática da frase sem gerar falsos alertas.

Os códigos à seguir limitam o consumo de memória RAM e a frequência de correção, sendo recomendados para computadores mais antigos ou com documentos muito grandes.

#### Limitação de RAM (`sentenceCacheSize`, `maximumHeapSize`)

Limita o uso de memória RAM do motor Java do corretor a 512 MB (evitando travamentos em computadores com pouca memória) e mantém até 500 frases verificadas em cache para acelerar revisões repetidas.

```json
{
  "ltex.java.maximumHeapSize": 512,
  "ltex.sentenceCacheSize": 500,
}
```

> [!important]
> O valor `"ltex.java.maximumHeapSize": 512` economiza memória, mas pode deixar a revisão lenta em documentos longos (como TCCs ou dissertações). Além disso, ao atingir o limite de memória, o programa pode forçar o encerramento do LTeX+, impedindo a correção. Caso ocorram esses problemas, tente aumentar esse valor para **`1024`** ou **`2048`**.

#### Controle de Verificação

Outra forma de agilizar a correção e limitar o uso de RAM é usar comandos para limitar qual texto será corrigido:

```LaTeX
% LTeX: enabled=false
\section{Introdução}
... (texto já revisado, será ignorado) ...

\section{Metodologia}
... (texto já revisado, será ignorado) ...
% LTeX: enabled=true

\section{Resultados}
... (apenas esta seção será corrigida ao apertar Alt + L) ...
```

#### Frequência de Verificação (`ltex.checkFrequency`) e Atalho Manual

```json
{
  "ltex.checkFrequency": "manual",
}
```

A chave controla quando o **LTeX+** analisa o seu texto. Existem três opções disponíveis:

| Valor | Comportamento | Quando usar |
| :--- | :--- | :--- |
| **`"edit"`** *(padrão)* | Verifica em tempo real enquanto você digita. | Computadores potentes e documentos curtos. |
| **`"save"`** | Verifica apenas toda vez que você salva o arquivo (`Ctrl + S`). | Bom equilíbrio entre automação e desempenho. |
| **`"manual"`** | Só verifica quando você solicitar explicitamente. | Documentos longos (TCC, dissertação) ou para economizar bateria e RAM. |

#### Como acionar a verificação no modo `"manual"`
Como o LTeX+ não possui uma tecla de atalho padrão de fábrica, você pode disparar a revisão de três formas:

1. **Pela barra inferior (mais rápido):** Clique no ícone **`LTeX ✔`** no canto inferior esquerdo do VS Code (habilitado pela opção `"ltex.statusBarItem": true`).
2. **Pela Paleta de Comandos:** Pressione `Ctrl + Shift + P` e execute **`LTeX: Check Current Document`** (ou `LTeX: Check Selection` para revisar apenas um trecho selecionado).
3. **Criando um atalho de teclado personalizado (ex: `Alt + L`):**
   * Pressione `Ctrl + Shift + P` e abra **`Preferences: Open Keyboard Shortcuts (JSON)`**.
   * Adicione o bloco abaixo dentro dos colchetes `[ ... ]` do arquivo `keybindings.json`:

```json
[
    {
        "key": "alt+l",
        "command": "ltex.checkCurrentDocument",
        "when": "editorTextFocus && editorLangId == 'latex'"
    }
]
```

> **Dica:** Para limpar os sublinhados da tela após terminar a revisão, use o comando **`LTeX: Clear Diagnostics in Current Document`** na Paleta de Comandos.

## Revisão Avançada com Inteligência Artificial(Opcional)

São as opções mais modernas e potentes, sendo capazes não apenas de identificar falhas semânticas e sintáticas, mas também sugerir texto. Embora exijam geralmente grande poder computacional, assinaturas ou serviços em nuvem. Por isso, você pode combiná-las com uma extensão anterior, só utilizando a ferramenta mais potente na revisão final.

### Opção 1: Usando o GitHub Copilot (Nativo no VS Code)
O **GitHub Copilot** possui um plano gratuito integrado ao VS Code (com limite mensal de mensagens/edições) e acesso gratuito ilimitado para estudantes e professores verificados pelo [GitHub Education](https://github.com/education?locale=pt-BR).

1. **Instalação:** Na aba de Extensões (`Ctrl + Shift + X`), instale o **GitHub Copilot** (a extensão **GitHub Copilot Chat** é instalada automaticamente junto) e faça login com sua conta do GitHub.
2. **Revisão pontual com Edição Inline (`Ctrl + I`):**
   * Selecione o parágrafo ou seção que deseja revisar no arquivo `.tex`.
   * Pressione **`Ctrl + I`** para abrir a caixa de comando flutuante sobre o texto.
   * Insira o prompt de revisão e pressione `Enter`.
   * O VS Code exibirá as alterações propostas em **vermelho** (texto original) e **verde** (texto corrigido). Pressione **`Ctrl + Enter`** para aceitar ou **`Esc`** para descartar.
3. **Revisão de arquivo inteiro ou múltiplas seções (Copilot Edits):**
   * Abra o painel lateral do Copilot (`Ctrl + Alt + I`) e mude para a aba **Edits** (ou modo *Agent/Edit*).
   * Adicione o arquivo `.tex` ao contexto e solicite a revisão de ortografia e estilo da seção desejada, aprovando ou rejeitando cada bloco alterado diretamente no editor.

> **Dica de Configuração:** Como você desativou as sugestões automáticas invasivas no `settings.json` (`"editor.inlineSuggest.showToolbar": "never"`), o Copilot não vai atrapalhar sua digitação livre e só aparecerá quando você acionar o `Ctrl + I` ou o painel lateral.

---

### Opção 2: Usando a extensão Continue (API Própria ou Offline)
Caso prefira usar sua própria chave de API (como **Google Gemini**, **ChatGPT/OpenAI** ou **Claude**) ou rodar modelos 100% gratuitos e offline no seu computador via **Ollama**:

1. **Instalação:** Instale a extensão **[Continue]([https://visualstudio.com](https://marketplace.visualstudio.com/items?itemName=Continue.continue))** pela loja do VS Code.
2. **Configuração do Modelo:** Clique no ícone do Continue na barra lateral esquerda, escolha seu provedor (ex: *Google Gemini* ou *Ollama*) e insira sua chave de API.
3. **Como revisar:** Selecione o trecho no arquivo `.tex`, pressione **`Ctrl + I`** (ou `Ctrl + Shift + L`, conforme o atalho configurado), digite o pedido de revisão e aceite as mudanças com **`Ctrl + Enter`**.

---

### Prompts Recomendados para Revisão em LaTeX
Para evitar que a IA traduza comandos, altere chaves de citação (`\cite`) ou modifique equações, utilize instruções explícitas como as abaixo:

* **Revisão Gramatical e Ortográfica (Conservadora):**
  > *"Corrija apenas erros de ortografia, acentuação, crase, pontuação e concordância verbal/nominal deste texto em português (PT-BR). Não mude o estilo de escrita nem reescreva frases sem necessidade. REGRA CRÍTICA: Mantenha todos os comandos, ambientes, equações e citações em LaTeX (\cite, \ref, \label, \textbf, etc.) exatamente intactos."*

* **Aprimoramento de Estilo Acadêmico (Coesão e Clareza):**
  > *"Revise este trecho para melhorar a fluidez, clareza, coesão e o tom formal/impessoal adequado a um texto científico em português (PT-BR). Elimine repetições de palavras e torne as frases mais diretas. REGRA CRÍTICA: Não altere, não traduza e não remova nenhum comando ou estrutura em LaTeX."*

---
<div align="center">
  
| [⬅️ Seção Anterior](README.acelerar_compilacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) |
| :--- | :---: |
</div>
