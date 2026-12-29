<br>

<div align="center">
  
| [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.personalizacao.md) |
| :---: | ---: |
</div>

---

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

  * **[Portuguese (Brazil) Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-pt-BR)**: traduz a interface do programa. 
      
🎞️ Segue um **[Tutorial de instalação](https://www.youtube.com/watch?v=4lyHIQl4VM8&list=WL&index=4)**

>[!NOTE]
> Após instalar o MiKTeX e o Strawberry Perl, **reinicie o VS Code** antes de tentar compilar seu primeiro projeto para que o editor reconheça os novos programas no sistema.


# Criação de Perfil (Recomendável)

Caso o programa também seja usado para escrever outras linguagens, é recomendável criar perfiz deferentes para cada uma. Caso contrário, carregará todas as extensões e interpretadores, aumentando o consumo de memória e processamento.

1. Clique no **ícone de engrenagem** no canto inferior esquerdo.
2. Vá em Perfis > Perfis.
3. Clique em Novo Perfil: dê o nome de "LaTeX" e clique em `CRIAR PERFIL`.
4. Com o perfil ativo (o ícone da engrenagem mostrará um selo com o nome), abra a aba de Extensões (Ctrl + Shift + X) e instale as extensões anteriores.

>[!NOTE]
> A partir desse momento, todas as personalizações e extensões devem ser feitas com esse perfil ativo.

Caso queira trocar de perfil, basta repetir o caminho: engrenagem > Perfis > Perfil desejado (Ex. LaTeX)

### Alternar os perfiz automaticamente

Caso queira que a extensão seja trocada automaticamente à depender do tipo de arquivo aberto:

1. Baixe a extensão **[Automatic Profale Switcher](https://marketplace.visualstudio.com/items?itemName=crendking.auto-profile-switcher)** em todos os perfis. Isso pode ser feito na primeira instalação clicando na engrenagem da extensão e em "Aplicar extensão a todos os perfis". 
2. Para perfil principal, abra a paleta de comandos com `Ctrl + Shift + P`.
3. Digite e selecione **`Preferences: Open User Settings (JSON)`**.
4. Adicione as configurações desejadas dentro das chaves `{ ... }`.

```json
{
    "autoProfileSwitcher.mapping": [
        {
            "profile": "LaTeX",
            "extensions": [
                "tex",
                "bib",
                "cls",
                "sty"
            ]
        },
        {
            "profile": "Nome_Outro_Perfil",
            "extensions": [
                "extensao_sem_ponto1",
                "extensao_sem_ponto2"
            ]
        }
    ]
}
```

No **Perfil Padrão**, insira esse código para permitir que a troca funcione mesmo dentro de pastas/workspaces abertos:

```json
{
  "autoProfileSwitcher.disableForWorkspace": false
}
```
---

<br>

<div align="center">
  
| [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.personalizacao.md) |
| :---: | ---: |
</div>
