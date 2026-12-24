# Acelerar a Compilação

Em documentos longos, um dos maiores empecilhos no processo criativo acaba sendo esperar para compilar o documento, especialmente se ele for extenso, repleto de citações e gráficos. Por isso, seguem dicas para reduzir tal espera.

## Pacote `mylatexformat`

Este pacote cria um arquivo *`.fmt`, o qual encurta o carregamento das bibliotecas, acelerando a compilação.

Primeiramente, instale a biblioteca com o comando:

```Powersheel
mpm --install=mylatexformat
```

Em seguida, crie o arquivo rodando no terminal (`Ctrl`+`'`) o comando à seguir:

```Powersheel
pdflatex --initialize --job-name="built/main" "&pdflatex" mylatexformat.ltx main.tex
```
**Note** o nome e pasta em que o arquivo será salvo é escolhido mudando a variável `"built/main"`. No caso, esse comando gera um arquivo `main.fmt` na pasta `built/`.

Em seguida, insira no preambulo a seguinte estrutura:

```latex
%&main                   <- esse é o nome do arquivo FMT, SEM ESPAÇOS!

\documentclass[a4paper, 12pt]{article}

% Language
\usepackage[brazil]{babel}
\usepackage[utf8]{inputenc}

% Page formating
\usepackage[left=30mm, right=20mm, top=30mm, bottom=20mm]{geometry}
\usepackage[toc,page, title, titletoc]{appendix}
\usepackage{enumitem}

%\endofdump                       <- permite o uso do preambulo

\begin{document}
```

Tente compilar o documento, deve ser gerado um arquivo `main.log`. Caso tenha funcionado, nas primeiras linhas do *`.log` deverá existir, após duas compilações:

```log
This is pdfTeX, Version 3.141592653-2.6-1.40.29 (MiKTeX 26.5) (preloaded format=main 2026.12.23)  23 DEC 2026 22:11
```

> [!Note]
> Para isso funcional com o  *`.fmt` numa subpasta, é essencial ter `"--include-directory=%OUTDIR%",` na [Ferramenta de Compilação](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#ferramentas-de-compila%C3%A7%C3%A3o-tools)

### Gerar automaticamente (Opicional)

A cada mudança de pacotes, um novo *`.fmt` tem que ser gerado. Para facilitar isso, uma ferramenta de compilação pode ser usada. 

```json
  "latex-workshop.latex.outDir": "%DIR%/build",
  "latex-workshop.latex.tools": [
    {
      "name": "pdflatex-rapido",
      "command": "pdflatex",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "--include-directory=%OUTDIR%",
        "-output-directory=%OUTDIR%",
        "%DOC%"
      ]
    },
    {
      "name": "gerar-fmt",
      "command": "pdflatex",
      "args": [
        "-ini",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-output-directory=%OUTDIR%",
        "-jobname=%DOCFILE%",
        "&pdflatex mylatexformat.ltx %DOC_EXT%"
      ]
    },
    {
      "name": "pdflatex-padrao",
      "command": "pdflatex",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "-output-directory=%OUTDIR%",
        "%DOC%"
      ]
    }
  ],
  "latex-workshop.latex.recipes": [
    {
      "name": "⚡ Compilar Rápido (com .fmt)",
      "tools": [
        "pdflatex-rapido"
      ]
    },
    {
      "name": "⚙️ Gerar Preâmbulo (.fmt em build/)",
      "tools": [
        "gerar-fmt"
      ]
    },
    {
      "name": "📄 Compilar Normal (sem .fmt)",
      "tools": [
        "pdflatex-padrao"
      ]
    }
  ]
```

> [!Note]
> Sempre comente a primeira linha `%%&main` antes de gerar o preambulo. Caso contrário ocorrerá erro de auto referenciamento.
