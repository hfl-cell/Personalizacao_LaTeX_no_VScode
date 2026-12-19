# Corretores Ortográficos

Para contribuir com o processo de escrita, é conveniente um revisor ortográfico que rode no programa de escrita. Nesse sentido, vale à pena destacar algumas opções:

## Revisão Avançada com Inteligência Artificial



* **[Continue](https://visualstudio.com):** Extensão gratuita que permite conectar modelos como **Gemini**, **ChatGPT** ou modelos locais via **Ollama**. Basta selecionar um parágrafo, pressionar `Ctrl + I` e solicitar a revisão gramatical mantendo os comandos LaTeX intactos.
* **GitHub Copilot:** Disponível gratuitamente para estudantes e docentes via *GitHub Education*, permite revisar trechos e sugerir melhorias diretamente no editor.

## LTeX+

Diferente das anteriores, essa é uma extensão do próprio aplicativo, podendo rodar off-line e sem exigir grande poder computacional,  excelente para capturar erros rápidos de ortografia e concordância. Por isso, sendo um bom complemento ao anterior.

### Instalação

Essa extensão depende de um interpretador **[JAVA](https://adoptium.net/en-GB/temurin)** para rodar, sendo necessário tê-lo instalado. Nesse sentido, após baixar o interpretador, instale pela aba Extensões (`Ctrl + Shift + X`) do VS Code o corretor:

 * **[LTeX+](https://ltex-plus.github.io/ltex-plus/vscode-ltex-plus/installation-usage-vscode-ltex-plus.html)**: corretor ortográfico para língua inglesa e portuguesa. Caso já tenha outro corretor, é dispensável.


### Configuração do `settings.json`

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

**Dica de Desempenho (RAM):** O valor `"ltex.java.maximumHeapSize": 512` economiza memória, mas pode deixar a revisão lenta em documentos longos (como TCCs ou dissertações). Se o seu computador tiver **8 GB de RAM ou mais**, recomenda-se aumentar esse valor para **`1024`** ou **`2048`**.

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
