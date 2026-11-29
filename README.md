# projeto_integrador

# Sistema de Secretaria Acadêmica — Estruturas de Dados em C

Sistema de linha de comando (CLI) desenvolvido em linguagem C para atender cinco demandas operacionais de uma secretaria acadêmica, aplicando Tipos Abstratos de Dados (TADs) distintos e comparando experimentalmente o desempenho de cada estrutura escolhida frente a alternativas descartadas.

---

## 📋 Demandas e Estruturas Utilizadas

| Demanda | Descrição Funcional | Estrutura Escolhida (TAD) | Alternativa Descartada (Benchmark) | Complexidade Esperada |
| :--- | :--- | :--- | :--- | :--- |
| **D1** | Busca rápida de aluno por matrícula | **Tabela de Dispersão** (encadeamento separado) | Lista Encadeada Simples | O(1) médio vs. O(n) |
| **D2** | Listagem ordenada por média (desempate por matrícula) | **Árvore Binária de Busca (ABB)** | Vetor com *Insertion Sort* | \(O(n \log n)\) médio vs. O(n²) |
| **D3** | Fila do balcão de atendimento (FIFO) | **Fila Encadeada** (ponteiros início/fim) | Vetor com deslocamento (*shift*) | O(1) vs. O(n) na remoção |
| **D4** | Histórico para desfazer última alteração de nota (LIFO) | **Pilha Encadeada** | Lista Simples sem ponteiro de cauda | O(1) vs. O(n) no topo/fim |
| **D5** | Grafo de pré-requisitos e ordem de disciplinas | **Grafo Direcionado** (Lista de Adjacência + Kahn) | Matriz de Adjacência | O(V + E) vs. O(V²) |

---

## 📁 Estrutura de Arquivos

O projeto foi modularizado em TADs independentes (`.h` e `.c`), sem uso de bibliotecas prontas de estruturas de dados:

```text
├── main.c        # Menu CLI interativo e rotina de benchmarks automatizados
├── aluno.h/.c    # Modelo de dados (Aluno) e gerador determinístico (semente 42)
├── hash.h/.c     # TAD Tabela Hash (D1) + Lista Simples de comparação
├── abb.h/.c      # TAD Árvore Binária de Busca (D2) + Insertion Sort de comparação
├── fila.h/.c     # TAD Fila Encadeada (D3) + Fila em Vetor com shift
├── pilha.h/.c    # TAD Pilha Encadeada (D4) + Lista Simples operando no fim
├── grafo.h/.c    # TAD Grafo / Ordenação Topológica (D5) + Matriz de Adjacência
└── README.md     # Documentação do projeto
```

---

## ⚙️ Como Compilar e Executar

### Ambiente Local (GCC)
No terminal, dentro da pasta com os arquivos-fonte, execute:

```bash
gcc main.c aluno.c hash.c abb.c fila.c pilha.c grafo.c -o secretaria -O2
./secretaria
```

### Ambiente Online (OneCompiler)
1. Selecione a linguagem **C** no [OneCompiler](https://onecompiler.com).
2. Adicione todos os arquivos `.h` e `.c` listados acima na aba lateral de arquivos.
3. No painel **STDIN** (entrada padrão), informe as opções do menu desejadas (por exemplo, `6` para executar a bateria completa de benchmarks e `0` para encerrar) e clique em **Run**.

---

## 📊 Metodologia de Medição (Benchmarks)

A opção **`6`** do menu executa automaticamente os testes de desempenho utilizando `clock()` da biblioteca `<time.h>`:

* **Reprodutibilidade:** Todos os conjuntos de dados são gerados via código com semente fixa (`srand(42)`).
* **Escalas testadas:** $N = 100$, $N = 1.000$ e $N = 10.000$ registros.
* **Cenários de entrada (D1 e D2):**
  * **Aleatório:** matrículas e médias distribuídas pseudoaleatoriamente.
  * **Ordenado:** registros gerados em ordem estritamente crescente.
  * **Quase ordenado:** registros ordenados com permutação aleatória de 5% dos pares.
* **Observação sobre D5 ($N = 10.000$):** A Matriz de Adjacência requer alocação quadrática ($10.000 \times 10.000$ inteiros $\approx 400\text{ MB}$), sendo omitida nesta escala para evitar estouro de memória em ambientes online com limite restrito de RAM, evidenciando a vantagem espacial da Lista de Adjacência em grafos esparsos.
