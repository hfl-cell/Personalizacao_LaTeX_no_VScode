# Dicas de uso para o VS Code

Nessa etapa, forcara-se em detalhar atalhos, ferramentas e recursos nativos do programa que melhoram a experiência de escrita e compilação. Não tendo como foco explicar o uso da linguagem LaTeX ou seu funcionamento.

### Caso **não Saiba** usar o LaTeX

Nesse sentido, caso não saiba como usá-la, recomenda-se ler os guias do **[Overleaf](https://pt.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)** junto ao artigo **["Equações no LaTeX"](https://doutoranathalia.com.br/blog/como-escrever-equacoes-no-latex/)**

> [!TIP]
> Este material disponibiliza manuais rápidos detalhando os **[pacotes e estruturas básicas](Manuais_LaTeX)**

## Funções úteis

### Modo Sem Distrações

Usando o comando `Ctrl` + `K` depois `Z` o programa entrará em tela cheia dividida entre o código e o compilado. Auxiliano na concentração. Para sair desse modo, basta apertar `Exc` duas vezes

### Histórico

No ambiente "Explorador" (`Ctrl` + `Shift` + `E`), sessão embaixo da arvore de projeto há uma linha do tempo com as alterções, facilitando reverter alterações.

### `Ctrl` + `F2`| `Cmd` + `F2` 

Comando para **Editar todas as Ocorrências**: permite editar, simultaneamente, todas as ocorrências do texto selecionado. Extremamente útil para trocar todas as \ref{} ou nome de uma imagem/equação.

### Contador de Palavras e Caracteres (exigência de revistas/editais)

Pressione `Ctrl` + `Shift` + `P` e digite "LaTeX Workshop: Count words". O total de palavras, cabeçalhos e equações aparecerá na barra inferior do VS Code.

### Pré-visualização Instantânea de Equações e TikZ

Ao passar o cursor sobre o código de uma imagem, gráfico ou equação, automaticamente o elemento é mostrado num Pop-Up.

### 
5. Dobrar (Recolher) Seções Longas (Code Folding) 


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
