# LaTeX no VS Code: do básico ao avançado

O LaTeX é uma das melhores opções para escrever documentos com equações, gráficos, tabelas e símbolos de forma ágil e padronizada. Por isso, é uma ferramenta fundamental para a escrita acadêmica, científica, de engenharia e da área de exatas em geral. Embora existam editores online, o **[VS Code](https://visualstudio.com)** é uma excelente referência para quem busca trabalhar localmente (offline), oferecendo controle total sobre os documentos, funcionalidades e personalizações do ambiente.

> **Ressalva:** As configurações a seguir foram testadas no **Windows**. Alguns passos ou caminhos podem variar ou ser desnecessários em outros sistemas operacionais.

## Instalação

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

## Configuração das personalizações

Todas as funções extras a seguir são ativadas inserindo chaves no arquivo de configurações do usuário (`settings.json`):

1. Abra a paleta de comandos com `Ctrl + Shift + P`.
2. Digite e selecione **`Preferences: Open User Settings (JSON)`**.
3. Adicione as configurações desejadas dentro das chaves `{ ... }`.

> **Cuidado:** atente-se ao uso das vírgulas, aspas e dois-pontos.

Caso tenha baixado todas as extensões, pode-se copiar as [settings.json](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/settings.json)**

```text
ATENÇÃO: várias configurações do "settings.json" disponível dependem da estrutura de pastas utilizado para organizar o arquivo
```
