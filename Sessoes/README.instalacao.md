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
      
🎞️ Segue um **[Tutorial de instalação](https://www.youtube.com/watch?v=4lyHIQl4VM8&list=WL&index=4)**

> **Nota:** Após instalar o MiKTeX e o Strawberry Perl, **reinicie o VS Code** antes de tentar compilar seu primeiro projeto para que o editor reconheça os novos programas no sistema.
>

# Criação de Perfil (Opcional)

Caso o programa também seja usado para escrever outras linguagens, é recomendável criar perfiz deferentes para cada uma. Caso contrário, o programa carregará todas as extensões e interpretadores, aumentando 
