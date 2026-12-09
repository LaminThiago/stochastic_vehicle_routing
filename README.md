```markdown
# VRPSD: Branch-Price-and-Cut em Python (Gurobi + Numba)

Reimplementação em Python dos algoritmos exato (`BP&C`) e heurístico (`h-BP&C`) propostos por Florio, Hartl e Minner (2020) para o Problema de Roteamento de Veículos com Demandas Estocásticas (VRPSD) sob política de reabastecimento ótimo.

## O que está implementado

O código reproduz a estrutura do artigo original com foco em validação experimental nas instâncias da CVRPLIB:

- Programação dinâmica estocástica para demandas discretas independentes (Poisson e Binomial Negativa com razão variância/média igual a 2), truncadas na tolerância `1e-5` sem renormalização.
- Subproblema de pricing por backward labeling (BFS) compilado com Numba (`@njit`), com relaxação ng-route de tamanho 12, dominância exata e heurística usando bitmasks, Knapsack Completion Bound e Forward RCSP Bound.
- Problema mestre restrito (RMP) incremental no Gurobi, com variáveis artificiais Big-M, heurística primal MIP, separação de Rounded Capacity Cuts (até 4 por iteração) e 3-Subset-Row Cuts no nó raiz (adicionados quando o ganho no limite inferior passa de 0,1%, com teto de 6 cortes).
- Árvore Branch-and-Bound com busca best-bound e strong branching sobre os arcos fracionários da formulação compacta.
- Suporte a política de reabastecimento ótimo (`OPT`) e reativa (`DTD`), frota livre ou fixa (`K`), variação do fator de carga (`f`) e leitura de arquivos `.vrp` via `vrplib` (distâncias euclidianas sem arredondamento ou matriz explícita).

## Requisitos

- Python 3.9 ou superior
- Licença ativa do Gurobi (local ou acadêmica WLS)
- Pacotes Python:

```bash
pip install gurobipy numba numpy vrplib

```

## Como executar

1. Preencha as credenciais da licença WLS no dicionário `GUROBI_WLS_OPTIONS` no início do arquivo. Se você usar uma licença local instalada na máquina, deixe esses campos em branco.
2. Baixe os arquivos `.vrp` da CVRPLIB (`P-n16-k8.vrp`, `P-n22-k8.vrp` e `P-n23-k8.vrp`) e salve em uma pasta local ou no Google Drive.
3. Ajuste a variável `PASTA_DRIVE` no bloco `if __name__ == "__main__":` para o caminho dessa pasta e rode o script.

Na primeira execução, o Numba leva alguns segundos para compilar as funções `@njit`. Nas chamadas seguintes o pricing roda direto em código compilado.

## Experimentos incluídos

A função `run_all_paper_experiments` executa quatro baterias comparativas contra os valores reportados no artigo:

1. Comparação entre `h-BP&C` e `BP&C`, frota livre e fixa (`K`), e decomposição do custo esperado de reabastecimento `E[Q]` para `f = 1.00` (Tabelas 3 e 4).
2. Comparação entre a política ótima (`OPT`) e detour-to-depot (`DTD`) para `f = 1.00`, com frota livre e fixa (Tabelas 8 e 9).
3. Efeito do fator de carga `f` em `{1.00, 1.35, 1.50}` com frota livre usando `h-BP&C` (Tabela 7).
4. Comparação entre demandas Poisson e Binomial Negativa com `f = 1.35` e frota fixa usando `h-BP&C` (Tabela 10).

## Resultados de validação

Validação inicial com `f = 1.00`, frota livre e política `OPT` (todas as execuções fecharam no nó raiz com 0,00% de gap):

| Instância | Modo | Artigo | Custo obtido | Rotas | Rótulos | Tempo (s) |
| --- | --- | --- | --- | --- | --- | --- |
| P-n16-k8 | h-BP&C | 514.640 | 514.637 | 8 | 2.186 | 0.03 |
| P-n16-k8 | BP&C | 514.640 | 514.637 | 8 | 2.562 | 0.02 |
| P-n22-k8 | h-BP&C | 592.339 | 592.327 | 9 | 42.697 | 13.96 |
| P-n22-k8 | BP&C | 592.339 | 592.327 | 9 | 43.603 | 14.14 |
| P-n23-k8 | h-BP&C | 621.725 | 621.724 | 9 | 49.214 | 0.34 |
| P-n23-k8 | BP&C | 621.725 | 621.724 | 9 | 53.912 | 0.38 |

O modo heurístico encontrou o mesmo custo ótimo do modo exato em todas as instâncias, gerando menos rótulos. Em `P-n22-k8` e `P-n23-k8`, o algoritmo confirmou a abertura de uma rota extra (9 veículos em vez de 8) para reduzir o custo esperado de reabastecimento.

## Limitações conhecidas

* Instâncias com capacidade `Q` muito alta (como `P-n22-k8`, onde `Q = 3000`) demandam mais tempo por rótulo porque a programação dinâmica avalia o vetor de estados `v(q)` para `q` de `0` até `Q`.
* Em instâncias com maior razão de clientes por rota (`N/K`), como `E-n31-k7` e `A-n33-k6`, o crescimento combinatório de rótulos torna o nó raiz mais lento em Python/Numba do que na implementação original em C++/CPLEX.
* Os bitmasks usados no kernel Numba suportam até 127 clientes e 64 cortes 3SRC simultâneos.

## Referência

Florio, A. M., Hartl, R. F., & Minner, S. (2020). New exact algorithm for the vehicle routing problem with stochastic demands. *Transportation Science*, Articles in Advance, pp. 1-18. https://doi.org/10.1287/trsc.2020.0976

```

```
