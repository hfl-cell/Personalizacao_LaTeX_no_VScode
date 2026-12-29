<br>

<div align="center">
  
| [⬅️ Seção Anterior](README.estrutura_pastas_compilacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.acelerar_compilacao.md) |
| :--- | :---: | ---: |
</div>

---

# Dicas de uso para o VS Code

Nessa etapa, forcara-se em detalhar atalhos, ferramentas e recursos nativos do programa que melhoram a experiência de escrita e compilação. Não tendo como foco explicar o uso da linguagem LaTeX ou seu funcionamento.

### Caso **não Saiba** usar o LaTeX

Nesse sentido, caso não saiba como usá-la, recomenda-se ler os guias do **[Overleaf](https://pt.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)** junto ao artigo **["Equações no LaTeX"](https://doutoranathalia.com.br/blog/como-escrever-equacoes-no-latex/)**

> [!TIP]
> Este material disponibiliza manuais rápidos detalhando os **[pacotes e estruturas](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/tree/main/Manuais_LaTeX)**

## TEX

Durante a escrita é interessante que, durante a organização das sessões, escreva na área de "Exploração" (`Ctrl` + `Shift` + `E`), onde estão a árvore do projeto e o histórico de alterações

Enquanto, ao escrever cada arquivo *`.tex`, fique na área "Latex" (`Ctrl` + `Alt` + `X`), onde estão os símbolos matemáticos, as receitas de compilação e o visor de PDF.

## Snippets (Atalhos de Blocos de Código)

Permitem digitar 3 letras do prefixo do código (`prefix`), apertar `Tab` e gerar estruturas inteiras com o cursor pulando exatamente para onde você precisa preencher a cada novo `Tab`.

Como criar: 

1. Pressione `Ctrl` + `Shift` + `P`.
2. Digite `Snippets: Configure User Snippets`.
3. Escolha entre `Novo Arquivo Snippets Global` ou `Novo Arquivo Snippets para SEU_ARQUIVO_ABERTO`
4. Preencha com o seu modelo. Não esquecendo das tabulações (`\t`) e quebras de linha (`\n`). Exemplo:

```Json
{
    "Tabela Padrão": {
        "prefix": "tab",
        "body": [
            "\\begin{table}[htbp]",
            "\t\\centering",
            "\t\\caption{${1:Título da tabela}}",
            "\t\\label{tab:${2:rotulo}}",
            "\t\\begin{tabular}{${3:lcr}}",
            "\t\t\\hline",
            "\t\t${4:Coluna 1} & ${5:Coluna 2} & ${6:Coluna 3} \\\\\\\\",
            "\t\t\\hline",
            "\t\t$0",
            "\t\t\\hline",
            "\t\\end{tabular}",
            "\\end{table}"
        ],
        "description": "Cria uma tabela completa"
    },
    "Equação Numerada": {
        "prefix": "eq",
        "body": [
            "\\begin{equation}",
            "\t\\label{eq:${1:rotulo}}",
            "\t$0",
            "\\end{equation}"
        ],
        "description": "Cria ambiente de equação"
    }
}
```

> [!Tip]
> Este acervo disponibiliza um **[Snippet padrão ABNT](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode/blob/main/modelos/Padrao-ABNT.code-snippets)**

> [!IMPORTANT]
> Atenção, o modelo acima depende de alguns pacotes como `\usepackage{booktabs}` e `\usepackage{float}`, verifique se todos os pacotes estão presentes antes de compilar. Caso contrário ocorrerá falha na compilação.

## Funções úteis

* **Modo Sem Distrações:** usando o comando `Ctrl` + `K` depois `Z` o programa entrará em tela cheia dividida entre o código e o compilado. Auxiliano na concentração. Para sair desse modo, basta apertar `Exc` duas vezes.

* **Histórico:** no ambiente "Explorador" (`Ctrl` + `Shift` + `E`), sessão embaixo da arvore de projeto há uma linha do tempo com as mudanças, permitndo desfazer alterações.

* **Editar todas as Ocorrências:** aperte `Ctrl` + `F2`| `Cmd` + `F2` permite editar, simultaneamente, todas as ocorrências do texto selecionado. Extremamente útil para trocar todas as \ref{} ou nome de uma imagem/equação.

* **Contador de Palavras e Caracteres (exigência de revistas/editais):** pressione `Ctrl` + `Shift` + `P` e digite "LaTeX Workshop: Count words". O total de palavras, cabeçalhos e equações aparecerá na barra inferior do VS Code.

* **Pré-visualização Instantânea de Equações e TikZ:** Ao passar o cursor sobre o código de uma imagem, gráfico ou equação, automaticamente o elemento é mostrado num Pop-Up.

* **Dobrar Recolher Seções Longas (Code Folding):** à esquerda dos \section{}, \begin{}, entre outros comandos, há uma seta que permite recolher a sessão.

* **Alinhar Indentação:** digite `Shift` + `Alt` + `F` em qualquer local *`.tex`, alinha a indentação de \begin e \end, chaves e tabelas, deixando o código limpo e fácil de ler.


## Atalhos

### Atalhos Padrão: Nativos do VS Code

| Ação | Atalho (Windows/Linux) | Atalho (macOS) | Descrição |
| :--- | :--- | :--- | :--- |
| **Abrir Arquivo Rápido** | `Ctrl` + `P` | `Cmd` + `P` | Busca e abre qualquer arquivo do projeto pelo nome. |
| **Abrir Pasta** | `Ctrl` + `K` + `O` | `Cmd` + `O` | Abre uma pasta ou diretório de projeto inteiro. |
| **Selecionar Tudo** | `Ctrl` + `A` | `Cmd` + `A` | Seleciona todo o conteúdo do arquivo atual. |
| **Selecionar Próxima Ocorrência** | `Ctrl` + `D` | `Cmd` + `D` | Seleciona a palavra atual e, a cada toque, adiciona a próxima igual (edição múltipla). |
| **Selecionar Todas Ocorrências** | `Ctrl` + `Shift` + `L` | `Cmd` + `Shift` + `L` | Seleciona todas as ocorrências iguais no arquivo de uma só vez. |
| **Pular para o Próximo (Ir para Linha)** | `Ctrl` + `G` | `Ctrl` + `G` | Pula diretamente para o número da linha digitada. |
| **Pular para Próximo Erro/Aviso** | `F8` | `F8` | Navega para o próximo problema ou erro no código. |
| **Mover Linha para Cima/Baixo** | `Alt` + `↑` / `↓` | `Option` + `↑` / `↓` | Move a linha atual ou o bloco selecionado sem precisar recortar. |
| **Comentar / Descomentar** | `Ctrl` + `;` (ou `Ctrl` + `/`) | `Cmd` + `/` | Comenta ou descomenta a linha ou seleção atual. |

### Atalhos do LaTeX WorkShop: Comandos de Formatação e Compilação

| Atalho (Windows/Linux) | Código LaTeX Inserido / Ação | Resultado Compilado / Efeito |
| :--- | :--- | :--- |
| `Ctrl` + `L` + `B` | `\textbf{texto}` | **texto** (Negrito) |
| `Ctrl` + `L` + `I` | `\textit{texto}` | *texto* (Itálico) |
| `Ctrl` + `L` + `U` | `\underline{texto}` | $\underline{\text{texto}}$ (Sublinhado) |
| `Ctrl` + `L` + `E` | `\emph{texto}` | *texto* (Ênfase) |
| `Ctrl` + `L` + `M` | `\( \)` ou `$ $` | Entra no modo matemático em linha ($x^2$) |
| `Ctrl` + `Alt` + `B` | Compila o projeto (`Build`) | Gera o arquivo `.pdf` atualizado |
| `Ctrl` + `Alt` + `V` | Abre o visualizador de PDF | Exibe o PDF ao lado do código |
| `Ctrl` + `Alt` +  `J` | SyncTeX (Código $\rightarrow$ PDF) | Aponta no **PDF** exatamente onde o cursor está no **código**|
| `Ctrl` + `Click` | SyncTeX (Código $\rightarrow$ PDF) | Aponta no **código** exatamente onde o cursor está no **PDF** |

> [!TIP]
> Caso queira modificar algum atalho, basta clicar em `Ctrl` + `K` + `S` e editar os atalhos

### Atalhos do LaTeX WorkShop: Gatilhos Rápidos com `@`

| Atalho Digitado | Código LaTeX Inserido | Símbolo Compilado | Categoria |
| :--- | :--- | :--- | :--- |
| `\%` | `\%` | % | Símbolo de Porcentagem |
| `@a` | `\alpha` | α | Letra Grega |
| `@b` | `\beta` | β | Letra Grega |
| `@g` / `@G` | `\gamma` / `\Gamma` | γ / Γ | Letra Grega |
| `@d` / `@D` | `\delta` / `\Delta` | δ / Δ | Letra Grega |
| `@e` / `@ve` | `\epsilon` / `\varepsilon` | ϵ / ε | Letra Grega |
| `@z` | `\zeta` | ζ | Letra Grega |
| `@h` | `\eta` | η | Letra Grega |
| `@t` / `@T` | `\theta` / `\Theta` | θ / Θ | Letra Grega |
| `@l` / `@L` | `\lambda` / `\Lambda` | λ / Λ | Letra Grega |
| `@m` | `\mu` | μ | Letra Grega |
| `@p` / `@P` | `\pi` / `\Pi` | π / Π | Letra Grega |
| `@r` | `\rho` | ρ | Letra Grega |
| `@s` / `@S` | `\sigma` / `\Sigma` | σ / Σ | Letra Grega |
| `@f` / `@F` | `\phi` / `\Phi` | ϕ / Φ | Letra Grega |
| `@o` / `@O` | `\omega` / `\Omega` | ω / Ω | Letra Grega |
| `@8` | `\infty` | ∞ | Infinito |
| `@6` | `\partial` | ∂ | Derivada Parcial |
| `@/` | `\frac{}{}` | 𝑎 / 𝑏 | Fração |
| `@2` | `\sqrt{}` | √ | Raiz Quadrada |
| `@I` | `\int_{}^{}` | ∫ | Integral |
| `@S` (ou `@sum`) | `\sum_{}^{}` | ∑ | Somatório |
| `@*` | `\times` | × | Multiplicação |
| `@.` | `\cdot` | · | Produto Escalar / Ponto |
| `@=` | `\equiv` | ≡ | Equivalência |
| `@~` | `\approx` | ≈ | Aproximação |
| `@!=` | `\neq` | ≠ | Diferente |
| `@<=` / `@>=` | `\leq` / `\geq` | ≤ / ≥ | Menor/Maior ou Igual |
| `@(` / `@)` | `\subset` / `\supset` | ⊂ / ⊃ | Subconjunto / Superconjunto |
| `@[` / `@]` | `\subseteq` / `\supseteq` | ⊆ / ⊇ | Subconjunto ou Igual |
| `@in` | `\in` | ∈ | Pertence |
| `@nin` | `\notin` | ∉ | Não Pertence |
| `@0` | `\emptyset` | ∅ | Conjunto Vazio |
| `@U` / `@n` | `\cup` / `\cap` | ∪ / ∩ | União / Interseção |
| `@R` | `\mathbb{R}` | ℝ | Conjunto dos Reais |
| `@N` | `\mathbb{N}` | ℕ | Conjunto dos Naturais |
| `@Z` | `\mathbb{Z}` | ℤ | Conjunto dos Inteiros |
| `@Q` | `\mathbb{Q}` | ℚ | Conjunto dos Racionais |
| `@A` | `\forall` | ∀ | Para Todo (Quantificador) |
| `@E` | `\exists` | ∃ | Existe (Quantificador) |
| `@->` | `\rightarrow` | → | Implica / Seta Direita |
| `@=>` | `\Rightarrow` | ⇒ | Implicação Lógica |
| `@<=>` | `\Leftrightarrow` | ⇔ | Se e Somente Se |
| `@&` | `\land` | ∧ | E Lógico (Conjunção) |
| `@\|` | `\lor` | ∨ | Ou Lógico (Disjunção) |
| `@!` | `\neg` | ¬ | Negação Lógica |
| `@v` | `\vec{}` | 𝑥⃗ | Vetor |
| `@^` | `\hat{}` | 𝑥̂ | Versor / Chapéu |
| `@_` | `\bar{}` | 𝑥̄ | Média / Barra |

## Outras recomendações

* **Gerenciador Visual de Bibliografia:** Use o programa gratuito Zotero com o plugin Better BibTeX no seu computador. No VS Code: Configure o LaTeX Workshop para ler seu arquivo .bib exportado automaticamente. Quando você digitar \cite{ no texto, o VS Code abrirá um menu suspenso permitindo pesquisar pelo título do artigo, autor ou ano em vez de precisar decorar a chave de citação.
* **Sites de Criação de Tabelas LaTex:** use o site [conversor de tabelas](https://www.tablesgenerator.com/) ou o programa [exce12latex](https://ctan.org/pkg/excel2latex) para converter tabelas excel no modelo latex.

---

<div align="center">
  
| [⬅️ Seção Anterior](README.estrutura_pastas_compilacao.md) | [📑 Voltar ao Sumário](https://github.com/hfl-cell/Personalizacao_LaTeX_no_VScode#%EF%B8%8F-sum%C3%A1rio-guiado) | [Próxima Seção ➡️](README.acelerar_compilacao.md) |
| :--- | :---: | ---: |
</div>
