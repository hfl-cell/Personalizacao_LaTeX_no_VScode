# 📝 Ambiente Profissional de Escrita Científica: LaTeX + VS Code

Guia completo com arquivos de configuração prontos (*plug-and-play*) para transformar o **Visual Studio Code** em um editor científico de alta produtividade para relatórios de engenharia, TCCs e artigos acadêmicos.

## 🖼️ Fluxo de Trabalho na Prática

<video src="https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/Video%20Demonstracao%20(1).mp4"></video>

## 🎯 Por que usar um compilador local (off-line)?

O **LaTeX** é o padrão-ouro para produzir documentos técnicos com equações, gráficos, tabelas e referências de forma ágil e padronizada — sendo indispensável na engenharia, pesquisa científica e áreas de exatas. 

Embora editores baseados em nuvem sejam populares, trabalhar exclusivamente online traz limitações críticas para projetos acadêmicos e corporativos:
* **Dependência de rede e servidores:** Lentidão em horários de pico ou impossibilidade de compilar sem internet.
* **Limites de planos gratuitos:** Restrições de tempo de compilação e colaboração.
* **Privacidade e segurança:** Risco de exposição de dados sensíveis, pesquisas inéditas ou propriedade intelectual em servidores de terceiros.

Nesse cenário, o **[Visual Studio Code](https://visualstudio.com)** destaca-se como uma alternativa robusta para trabalhar **100% off-line**, garantindo velocidade de compilação nativa, controle de versão com Git e personalização completa do fluxo de escrita.

## 🛠️ O que você encontra neste repositório?

Este repositório funciona como um **kit de produtividade e documentação técnica**, reunindo:
1. **Roteiro passo a passo:** Guia estruturado desde a instalação do compilador até a configuração avançada do editor.
2. **Arquivos pré-testados (*plug-and-play*):** Configurações de ambiente (`settings.json`), atalhos matemáticos (*snippets*) e modelos prontos para eliminar erros comuns de compilação.

> **⚠️ Nota de Compatibilidade:** Todas as configurações, caminhos e testes deste guia foram validados em ambiente **Windows**. Caso utilize Linux ou macOS, alguns diretórios e comandos de terminal podem variar.

## 🗺️ Sumário Guiado

Navegue pelos módulos abaixo de acordo com a sua necessidade:

| **#** | **Módulo / Guia** | **Objetivo** | **Tempo** |
| :---: | :--- | :--- | :---: |
| **00** | **[Manuais LaTeX](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/tree/main/Manuais_LaTeX)** | Manuais rápidos com os comandos, estruturas e recursos da linguagem LaTeX. | `Consulta` |
| **01** | **[Instalação e Compiladores](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.instalacao.md)** | Preparação do MiKTeX e integração inicial com o VS Code. | `15 min` |
| **02** | **[Otimização Personalizada](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md)** | Ajustes que melhoram a escrita, navegação, visualização do PDF e uso de memória. | `5 min` |
| **03** | **[Aumentando a Produtividade](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.como_usar.md)** | Atalhos de teclado, modelos prontos a um clique (*Snippets*) e funções essenciais. | `10 min` |
| **04** | **[Acelerando a Compilação](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.acelerar_compilacao.md)** | Configurações e boas práticas para reduzir o tempo de compilação e poupar processamento. | `15 min` |
| **05** | **[Corretores Ortográficos](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.corretor_ortog.md)** | Ferramentas para revisar seu texto enquanto digita, de extensões básicas a corretores com IA. | `8 min` |
| **06** | **[Estrutura do Documento](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.estrutura_pastas_compilacao.md)** | Como modularizar projetos em vários arquivos para evitar falhas de compilação e manter a organização. | `5 min` |


## ⚡ Uso Rápido (Arquivos de Configuração)
Caso queira apenas configurar rapidamente ou só queira replicar o ambiente:

### Instalação:
0. Instale os interpretadores: **[MiKTeX](https://miktex.org/download)** e **[Strawberry Perl](https://strawberryperl.com):**,
1. Instale as Extensões: **[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)**, **[LaTeX Utilities](https://marketplace.visualstudio.com/items?itemName=tecosaur.latex-utilities)**, **[Portuguese (Brazil)](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-pt-BR)** e **[LTeX+](https://ltex-plus.github.io/ltex-plus/vscode-ltex-plus/installation-usage-vscode-ltex-plus.html)**.

### Configurando Ambiente:
1. Abra a paleta de comandos com `Ctrl + Shift + P`.
2. Digite e selecione **`Preferences: Open User Settings (JSON)`**.
3. Copie as configurações de **[settings.json](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/settings.json)**. 
4. Ainda na paleta de comandos digite `Snippets: Configure User Snippets`.
5. Em `Novo Arquivo Snippets Global` cole **[Snippet padrão ABNT](Padrao-ABNT.code-snippets)**.
6. Use o **[Modelo de Relatório](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/releases/tag/VS_Code)** para organizar a estrutura do arquivo.

> [!Note]
> Cuidado para manter o código dentro das chaves `{ ... }`.
