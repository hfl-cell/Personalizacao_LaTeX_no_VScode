<br>

<div align="center">
  
| [⬅️ Seção Anterior](README.personalizacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.como_usar.md) |
| :--- | :---: | ---: |
</div>

---

# Estrutura de Pastas do Documento

No VS Code há a criação de arquivos temporários e o uso de diversos arquivos externos durante o processo de compilação, facilmente poluindo o diretório e, assim, dificultando o processo de escrita. Além disso, algumas personalizações, como colar imagens, dependem da existência de certas pastas. Por isso, é essencial organizar o projeto em pastas:

> [!NOTE]
> Para que as seguintes pastas funcionem adequadamente, inserindo seus respectivos arquivos automaticamente, é necessário que estejam corretamente configuradas algumas personalizações: **[colar imagens](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#colagem-inteligente-de-imagens-latex-utilities)**, **[pasta built](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#pasta-de-sa%C3%ADda-built-e-limpeza-de-arquivos-tempor%C3%A1rios)**, **[ferramentas de compilação](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#ferramentas-de-compila%C3%A7%C3%A3o-tools)** e **[receitas](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#receitas-de-compila%C3%A7%C3%A3o-recipes)**.

> [!tip]
> Este repertório disponibiliza um **[Modelo de Relatório](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/releases/tag/VS_Code)** para rodar no VS Code.

Crie uma pasta principal (ex: Meu_Artigo ou TCC) com a seguinte estrutura:

```text
Meu_Projeto/
├── main.tex              <-- Arquivo principal (apenas configurações e estrutura)
├── referencias.bib       <-- Sua bibliografia
├── built/                <-- Onde serão gerados os arquivos temporários (.log, .aux, ...) e o PDF
├── imagens/              <-- Suas imagens
└── secoes/               <-- Subpasta para os capítulos/seções
    ├── 01_introducao.tex
    ├── 02_metodologia.tex
    └── 03_resultados.tex
```

> [!warning]
> Não use espaços (" "), caracteres especiais (Ç , / , etc) ou acentos nos nomes dos arquivos ou pastas, pois isso pode travar a compilação.

### Arquivo main.tex

Importante ressaltar que no `main.tex` só ficam o preâmbulo (\documentclass, pacotes) e os comandos \input{} ou \include{} chamando cada parte. Exemplos:

```latex
% ARTIGO
\documentclass[12pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[brazil]{babel}

\begin{document}

\maketitle

% Chama os arquivos da subpasta sem precisar colocar a extensão .tex
\input{secoes/01_introducao}
\input{secoes/02_metodologia}
\input{secoes/03_resultados}

\end{document}
```
```latex
% LIVRO OU TESE
\documentclass[12pt, a4paper]{book}
\usepackage[utf8]{inputenc}
\usepackage[brazil]{babel}

\begin{document}

\maketitle

% Chama os arquivos da subpasta sem precisar colocar a extensão .tex
\include{secoes/01_introducao}
\include{secoes/02_metodologia}
\include{secoes/03_resultados}

\end{document}
```
### Seções

Nos arquivos dentro da pasta secoes/, não coloque \documentclass nem \begin{document}. Comece pelo identificador `% !TEX root = ../seu_arquivo_principal.tex`, responsável por indicar ao programa qual o arquivo principal. Em seguida, prossiga com texto ou o título da seção.

```latex
% !TEX root = ../main.tex
\section{Meu Título}

Bla-bla-bla

```
> [!Important]
> Caso o main.tex esteja no mesmo diretório que as sessões, substitua por `% !TEX root = seu_arquivo_principal.tex`

---

<div align="center">
  
| [⬅️ Seção Anterior](README.personalizacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.como_usar.md) |
| :--- | :---: | ---: |
</div>
