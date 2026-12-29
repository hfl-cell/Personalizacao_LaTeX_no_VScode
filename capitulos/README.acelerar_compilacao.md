<div align="center">
  
| [⬅️ Seção Anterior](README.como_usar.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.corretor_ortog.md) |
| :--- | :---: | ---: |
</div>

---

# Acelerar a Compilação

Em documentos longos, um dos maiores empecilhos no processo criativo acaba sendo esperar para compilar o documento, especialmente se ele for extenso, repleto de citações e gráficos. Por isso, seguem dicas para reduzir tal espera.

## Boas Práticas para Acelerar a Compilação em LaTeX

Alicar estas técnicas reduz drasticamente o tempo de espera em documentos grandes:

### Faça compilações simples no dia a dia
* **Durante a escrita:** Configure seu atalho padrão (`Ctrl + Alt + B`) para rodar o `pdflatex` **uma única vez**.
* **Na revisão final:** Utilize receitas completas (como `latexmk` ou `pdflatex` + `biber`) apenas quando precisar atualizar referências cruzadas, sumário e bibliografia. Conforme descrito em [Ferramentas de Compilação](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/capitulos/README.personalizacao.md#ferramentas-de-compila%C3%A7%C3%A3o-tools)

### Evite compilar em pastas sincronizadas na nuvem

Serviços como **OneDrive**, **Google Drive** e **Dropbox** tentam sincronizar arquivos temporários (`.aux`, `.log`, `.synctex.gz`) a cada segundo durante a compilação, causando bloqueios de leitura/escrita e lentidão. Mantenha o projeto em uma pasta local (ex.: `C:\Projetos\`) usando **Git** para versionamento, ou pause a sincronização da nuvem enquanto estiver editando.

### Comente `microtype`:

O pacote é essencial para manter um bom padrão de diagramação do texto, mas consome muito tempo em documentos longos. Prefira comentar  (% \usepackage{microtype}) durante a escrita e só ative na versão final.

### Ative o modo rascunho (`draft`)
Adicione a opção `draft` na classe do seu documento durante a escrita:

```latex
\documentclass[12pt, a4paper, draft]{article}
```
O compilador ignora o processamento de imagens pesadas e exibe apenas caixas vazias com o nome do arquivo no lugar. Lembre-se de remover a opção `draft` ao gerar a versão final.

### Compile apenas o capítulo atual com `\includeonly`

Para documentos extensos (como teses ou livros) divididos em vários arquivos com `\include{capitulo1}`, adicione o comando `\includeonly` no preâmbulo. O LaTeX processa apenas o arquivo especificado, mas preserva a numeração correta de páginas, figuras e referências dos demais capítulos.

Passo a passo da estrutura:

1. Divida o projeto em arquivos: Crie um arquivo *`.tex` para cada capítulo (ex.: cap1.tex, cap2.tex, cap3.tex). Nesses arquivos, coloque apenas o conteúdo (começando direto com `\chapter{...}` ou `\section{...}`), sem `\documentclass` nem `\begin{document}`.
2. Use `\include` (e não `\input`) no arquivo principal: O \includeonly só funciona se os capítulos forem chamados com `\include{nome_sem_extensao}`.
3. Ative o filtro no preâmbulo:

```Latex
\documentclass[12pt,a4paper]{report}

Todos os seus pacotes

% --- Preencha aqui apenas os capítulos que está editando agora ---
\includeonly{cap2} 
% Dica: para compilar mais de um, separe por vírgula sem espaços: \includeonly{cap1,cap2}

\begin{document}
  \tableofcontents
  \include{cap1} % Será pulado, mas a numeração dele será respeitada
  \include{cap2} % Único capítulo que será compilado agora
  \include{cap3} % Será pulado
\end{document}
```

Regras de ouro do `\includeonly`:
* **Compile tudo 1 vez antes:** Na primeira compilação do projeto, comente o `\includeonly` (% \includeonly{...}) para que o LaTeX gere os arquivos .aux de todos os capítulos na pasta `build/`. Depois, ative o filtro.
* **Atenção com o `.fmt`:** Como o `\includeonly` muda com frequência conforme você troca de capítulo, coloque-o abaixo da linha `&endofdump`. Assim você não precisa regerar o `.fmt` toda vez que mudar de capítulo.

### Externalize gráficos complexos (`TikZ` / `PGFPlots`)

Por padrão, o `TikZ` recalcula e redesenha todas as linhas e curvas a cada compilação. Ao ativar a biblioteca `external`, cada ambiente `tikzpicture` é exportado como um arquivo PDF individual e reutilizado nas compilações seguintes — o LaTeX só recompila um gráfico se o código daquele desenho específico for alterado.

#### Passo 1: Configure o preâmbulo do arquivo `.tex`
Adicione a biblioteca `external` e defina a pasta `build/` como destino dos gráficos cacheados *(se você usa pré-compilação `.fmt`, essas linhas podem ficar **acima** de `\csname endofdump\endcsname`)*:

```Latex
\usepackage{tikz}
\usetikzlibrary{external}

% Salva os PDFs cacheados dentro da pasta build/
\tikzexternalize[prefix=build/]
```

#### Passo 2: Ative a flag `--shell-escape` no VS Code
Por segurança, o compilador bloqueia a criação de arquivos externos por padrão. Adicione `"--shell-escape"` nos argumentos da sua ferramenta de compilação no `settings.json`:

```json
{
  "name": "pdflatex-rapido",
  "command": "pdflatex",
  "args": [
    "-synctex=1",
    "-interaction=nonstopmode",
    "-file-line-error",
    "--shell-escape",
    "--include-directory=%OUTDIR%",
    "-output-directory=%OUTDIR%",
    "%DOC%"
  ]
}
```

#### Boas práticas ao usar o cache de gráficos
* **Primeira compilação:** Levará o tempo normal para gerar os arquivos (ex.: `build/main-figure0.pdf`, `build/main-figure1.pdf`). Da segunda em diante, o carregamento será instantâneo.
* **Nomeando gráficos manualmente:** Para evitar que todos os gráficos seguintes sejam recompilados caso você insira uma nova figura no início do texto, defina um nome fixo logo antes do ambiente:
* 
  ```latex
  \tikzsetnextfilename{grafico-tensao}
  \begin{tikzpicture}
    % código do gráfico...
  \end{tikzpicture}
  ```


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
**Note:** o nome e pasta em que o arquivo será salvo é escolhido mudando a variável `"built/main"`. No caso, esse comando gera um arquivo `main.fmt` na pasta `built/`.

> [!tip]
> Gere vários preâmbulos diferentes com o comando no terminal, trocando os pacotes usados com mais facilidade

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

---
<div align="center">
  
| [⬅️ Seção Anterior](README.como_usar.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.corretor_ortog.md) |
| :--- | :---: | ---: |
</div>
