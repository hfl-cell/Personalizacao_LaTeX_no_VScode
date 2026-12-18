# LaTeX no VS Code: do básico ao avançado

O LaTeX é uma das melhores opções para escrever documentos com equações, gráficos, tabelas e símbolos de forma ágil e padronizada. Por isso, é uma ferramenta fundamental para a escrita acadêmica, científica, de engenharia e da área de exatas em geral. Embora existam editores online, o **[VS Code](https://visualstudio.com)** é uma excelente referência para quem busca trabalhar localmente (offline), oferecendo controle total sobre os documentos, funcionalidades e personalizações do ambiente.

> **Ressalva:** As configurações a seguir foram testadas no **Windows**. Alguns passos ou caminhos podem variar ou ser desnecessários em outros sistemas operacionais.

# Instalação

A primeira etapa, após **[instalar o VS Code ](https://code.visualstudio.com/download)**, consiste em baixar programas necessários para compilar o código:

### Distribuição LaTeX e Interpretador
* **[MiKTeX](https://miktex.org/download):** Distribuição principal que fornece os compiladores (`pdflatex`, `xelatex`), fontes e pacotes necessários para transformar o código `.tex` em um documento `.pdf` formatado.
  
  * *Dica durante a instalação:* Selecione a opção **"Install missing packages on-the-fly: Yes"** (instalar pacotes ausentes automaticamente) e atualize os pacotes pelo *MiKTeX Console* logo após instalar.
    
* **[Strawberry Perl](https://strawberryperl.com):** Interpretador da linguagem Perl indispensável no Windows para executar o `latexmk` (o script de automação usado pelo VS Code para compilar o PDF). No macOS e na maioria das distribuições Linux, o Perl já vem pré-instalado, tornando este programa desnecessário.

### Extensões do VS Code
Podem ser instaladas diretamente pela aba de Extensões (`Ctrl + Shift + X`) no próprio aplicativo:
  * **[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)**: extensão principal e obrigatória para compilar, visualizar os documentos, bem como usar auto-completar e navegação-cruzada.
    
  * **[LaTeX Utilities](https://marketplace.visualstudio.com/items?itemName=tecosaur.latex-utilities)**: acréscimo opicional à anterior, permitindo adicionar recursos como copiar imagens.
    
  * **[LTeX+](https://ltex-plus.github.io/ltex-plus/vscode-ltex-plus/installation-usage-vscode-ltex-plus.html)**: corretor ortográfico para língua inglesa e portuguesa. Caso já tenha outro corretor, é dispensável.
    
    * Essa extensão depende de um interpretador **[JAVA](https://adoptium.net/en-GB/temurin)** para rodar, sendo necessário tê-lo instalado.
      
🎞️ Segue um **[Tutorial de instalação](https://www.youtube.com/watch?v=4lyHIQl4VM8&list=WL&index=4)**

> **Nota:** Após instalar o MiKTeX e o Strawberry Perl, **reinicie o VS Code** antes de tentar compilar seu primeiro projeto para que o editor reconheça os novos programas no sistema.

# Configuração das personalizações

Todas as funções extras a seguir são ativadas inserindo chaves no arquivo de configurações do usuário (`settings.json`):

1. Abra a paleta de comandos com `Ctrl + Shift + P`.
2. Digite e selecione **`Preferences: Open User Settings (JSON)`**.
3. Adicione as configurações desejadas dentro das chaves `{ ... }`.

> **Cuidado:** atente-se ao uso das vírgulas, aspas e dois-pontos.

Caso tenha baixado todas as extensões, pode-se copiar as **[settings.json](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/settings.json)**

>ATENÇÃO: várias configurações do "settings.json" disponível dependem da estrutura
de pastas utilizada para organizar o arquivo, sendo recomendado adaptá-la
conforme detalhado em "ESTRUTURA DE PASTAS".

## Escrita e Visualização

Estas opções melhoram a legibilidade de blocos de código, organizam parágrafos longos e evitam distrações durante a escrita:

```bash
{
    "editor.wordWrap": "on",
    "editor.rulers":,
    "editor.bracketPairColorization.enabled": true,
    "editor.guides.bracketPairs": true,
    "editor.guides.indentation": true,
    "editor.autoClosingBrackets": "always",
    "editor.autoClosingQuotes": "always",
    "editor.autoSurround": "languageDefined",
    "editor.formatOnPaste": false,
    "editor.suggestSelection": "recentlyUsedByPrefix",
    "editor.quickSuggestions": {
        "other": true,
        "comments": false,
        "strings": false
    },
    "editor.inlineSuggest.showToolbar": "never",
    "editor.inlineSuggest.edits.showCollapsed": true,
    "editor.inlineSuggest.suppressSuggestions": true
    "workbench.editor.empty.hint": "hidden",
    "editor.inlineSuggest.edits.allowCodeShifting": "never",
    "editor.inlineSuggest.edits.renderSideBySide": "never",
}
```

* **Conforto visual (`wordWrap`, `rulers`):** Quebra linhas longas na tela sem alterar o arquivo real e exibe réguas de referência nas colunas 80 e 120.
* **Rastreamento de blocos (`bracketPairColorization`, `guides`):** Colore pares de chaves `{}` e desenha guias verticais de indentação, facilitando encontrar chaves abertas em fórmulas e comandos.
* **Digitação rápida (`autoClosing`, `autoSurround`, `formatOnPaste`):** Fecha chaves/aspas sozinho, permite envolver textos selecionados com chaves sem apagá-los e evita bagunçar a formatação ao colar trechos.
  
  * Permite selecionar o texto e, quando digitar chave `{`, o texto fica fechado por elas ao invés de ser apagado

* **Foco sem poluição (`quickSuggestions`, `inlineSuggest`):** Prioriza sugestões recentes, desativa o menu de autocompletar dentro de comentários e oculta barras flutuantes invasivas.
* **Interface limpa e estável (`empty.hint`, `inlineSuggest`):** Oculta mensagens na tela inicial vazia e impede que sugestões automáticas empurrem ou dividam seu texto enquanto você escreve.

## Visualização do PDF, SyncTeX e Interface

Estas configurações organizam a tela dividida entre código e PDF e ativam a navegação cruzada:
```bash
{
    "latex-workshop.view.pdf.viewer": "tab",
    "latex-workshop.view.pdf.tab.editorGroup": "right",
    "latex-workshop.view.pdf.tab.openDelay": 500,
    "latex-workshop.synctex.afterBuild.enabled": true,
    "latex-workshop.view.pdf.internal.synctex.keybinding": "ctrl-click",
    "debug.breakpointsView.presentation": "tree"
}
```

* **Tela dividida automática (`view.pdf`):** Abre o PDF em uma aba interna à direita da tela, logo ao lado do código `.tex`, com um pequeno atraso de 500 ms para garantir estabilidade na abertura.
* **Navegação cruzada (`synctex`):** Sincroniza a posição do PDF após cada compilação e permite usar `Ctrl + Clique` no PDF para pular direto para a linha exata no código.
* **Depuração organizada (`debug`):** Exibe pontos de parada em formato de árvore caso utilize o editor para outras linguagens de programação.

## Comportamento Geral e Autocompletar
Controla a compilação automática ao salvar, silencia avisos visuais irrelevantes e ativa sugestões inteligentes de pacotes:

```json
{
    "latex-workshop.latex.autoBuild.run": "onSave",
    "latex-workshop.message.badbox.show": "none",
    "latex-workshop.intellisense.package.enabled": true,
    "latex-workshop.intellisense.package.enabled": true,
    "[latex]": {
        "editor.formatOnSave": false,
        "editor.defaultFormatter": "James-Yu.latex-workshop"
    }
}
```
* **`autoBuild.run`:** Compila o documento automaticamente toda vez que você pressiona `Ctrl + S`.
* **`message.badbox.show`:** Oculta avisos de *Overfull/Underfull hbox* (pequenos ajustes de margem que poluem o painel de problemas).
* **`intellisense.package.enabled`:** Lê os pacotes declarados no `\usepackage{...}` e oferece autocompletar para os comandos específicos deles.
* **`[latex]`:** Define o *LaTeX Workshop* como formatador padrão, mas impede que o código seja reformatado sozinho ao salvar (`formatOnSave: false`).
* **Sugestões contextuais:** Analisa automaticamente os pacotes declarados com `\usepackage{...}` no preâmbulo do arquivo e habilita o autocompletar (IntelliSense) apenas para os comandos e ambientes pertencentes a eles, evitando sugestões de comandos indisponíveis no projeto.

## Formatação do Código LaTeX (`defaultFormatter` e `formatOnSave`)

```json
{
    "[latex]": {
        "editor.defaultFormatter": "James-Yu.latex-workshop",
        "editor.formatOnSave": false
    }
}
```
* **`defaultFormatter`:** Define o *LaTeX Workshop* como formatador oficial para arquivos `.tex`, permitindo organizar a indentação sob demanda com o atalho `Shift + Alt + F`.
* **`formatOnSave`:** Desativa a formatação automática ao salvar (`Ctrl + S`), evitando que o editor altere quebras de linha ou alinhamentos personalizados de tabelas e equações.



## Corretor Ortográfico e Gramatical (LTeX+)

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

### Limitação de RAM (`sentenceCacheSize`, `maximumHeapSize`)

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

### Frequência de Verificação (`ltex.checkFrequency`) e Atalho Manual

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

### Revisão Avançada com Inteligência Artificial (Opcional)
Enquanto o **LTeX+** é excelente para capturar erros rápidos de ortografia e concordância offline, você pode combiná-lo com uma extensão de IA para revisar coesão, fluidez e estilo acadêmico:
* **[Continue](https://visualstudio.com):** Extensão gratuita que permite conectar modelos como **Gemini**, **ChatGPT** ou modelos locais via **Ollama**. Basta selecionar um parágrafo, pressionar `Ctrl + I` e solicitar a revisão gramatical mantendo os comandos LaTeX intactos.
* **GitHub Copilot:** Disponível gratuitamente para estudantes e docentes via *GitHub Education*, permite revisar trechos e sugerir melhorias diretamente no editor.

## Pasta de Saída (`built/`) e Limpeza de Arquivos Temporários
Evita que a pasta principal do projeto fique poluída com dezenas de arquivos auxiliares (`.aux`, `.log`, `.toc`), enviando tudo para uma subpasta dedicada:

```json
{
    "latex-workshop.latex.outDir": "%DIR%/built",
        "latex-workshop.latex.outDir.fileTypes": [
        "*.aux",
        "*.bbl",
        "*.blg",
        "*.idx",
        "*.ind",
        "*.lof",
        "*.lot",
        "*.toc",
        "*.out",
        "*.acn",
        "*.acr",
        "*.alg",
        "*.glg",
        "*.glo",
        "*.gls",
        "*.ist",
        "*.fls",
        "*.log",
        "*.fdb_latexmk",
        "*.fmt"
    ],
}
```
* **`outDir`:** Direciona todos os arquivos gerados na compilação para a subpasta `built/` dentro do diretório do projeto, especificado pelo comando seguinte.

Além disso, pode-se limpar os arquivos temporários da pasta principal após compilar:

```json
{
    "latex-workshop.latex.clean.method": "glob",
    "latex-workshop.latex.clean.subfolder.enabled": true,
    "latex-workshop.latex.clean.fileTypes": [
        "*.aux",
        "*.bbl",
        "*.blg",
        "*.idx",
        "*.ind",
        "*.lof",
        "*.lot",
        "*.toc",
        "*.out",
        "*.acn",
        "*.acr",
        "*.alg",
        "*.glg",
        "*.glo",
        "*.gls",
        "*.ist",
        "*.fls",
        "*.log",
        "*.fdb_latexmk",
        "*.fmt"
    ]
}
```

* **`clean.method` e `subfolder.enabled`:** Configura a ferramenta de limpeza para varrer também subpastas usando padrões de extensão (`glob`).
* **`clean.fileTypes`:** Lista todas as extensões temporárias que devem ser apagadas ao acionar o comando de limpeza (*Clean auxiliary files*).

> Nota, isso pode impedir que funções que dependam de arquivos temporários, como os sumários e citações, operem. Além de aumentar o tempo de recompilar. Por isso, não se recomenda frente à opção anterior: redirecionar os temporários.

## Ferramentas de Compilação (`tools`)
Define os comandos individuais que o VS Code pode executar no terminal por trás das cenas, incluindo um script em PowerShell para trazer o PDF final de volta à pasta raiz:

```json
{
    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "copiar-pdf",
            "command": "powershell",
            "args": [
                "-NoProfile",
                "-Command",
                "Copy-Item -Path '%OUTDIR%/%DOCFILE%.pdf' -Destination '%DIR%/' -Force"
            ]
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-output-directory=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "pdflatex-rapido",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-output-directory=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-output-directory=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "--output-directory=%OUTDIR%",
                "%DOCFILE%"
            ],
            "env": {}
        }
    ]
}
```
* **Compiladores (`latexmk`, `pdflatex`, `xelatex`, `biber`):** Configurados com `-synctex=1` (para permitir o clique cruzado entre código e PDF), `-interaction=nonstopmode` (para não travar em avisos menores) e saída apontada para `%OUTDIR%` (`built/`).
* **`copiar-pdf` *(exclusivo Windows)*:** Como os arquivos vão para a pasta `built/`, esta ferramenta usa o PowerShell para copiar automaticamente o `.pdf` final para a pasta principal (`%DIR%/`), facilitando o acesso rápido ao documento pronto e evitando que o original seja alterado, travando a compilação

## Receitas de Compilação (`recipes`)
Combina as ferramentas definidas acima em fluxos prontos que aparecem no menu de compilação do **LaTeX Workshop**, bastando clicar nele para executar:

```json
    "latex-workshop.latex.recipes": [
        {
            "name": "1. Compilacao Completa (latexmk)",
            "tools": [
                "latexmk",
                "copiar-pdf"
            ]
        },
        {
            "name": "2. Compilacao Rapida (1x)",
            "tools": [
                "pdflatex-rapido",
                "copiar-pdf"
            ]
        },
        {
            "name": "3. Manual (pdflatex + biber + pdflatex 2x)",
            "tools": [
                "pdflatex",
                "biber",
                "pdflatex",
                "pdflatex",
                "copiar-pdf"
            ]
        }
    ]

```
1. Compilacao Completa (latexmk): É a principal (roda ao apertar Ctrl + S). Resolve texto, sumário, figuras e referências automaticamente.
2. Compilacao Rapida (1x): Útil em documentos gigantes quando você só quer ver uma mudança de texto rápido sem esperar a bibliografia recompilar.
3. Manual (pdflatex + biber...): Receita clássica de segurança caso o latexmk engasgue com alguma atualização de bibliografia (.bib).
  
>Nota: ao salvar (`Ctrl + S`), a primeira receita é utilizada por padrão.

