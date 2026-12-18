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

### Escrita e Visualização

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

### Visualização do PDF, SyncTeX e Interface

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

