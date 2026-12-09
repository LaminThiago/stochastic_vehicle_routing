# VRPSD — Branch-Price-and-Cut em Python

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Gurobi](https://img.shields.io/badge/Solver-Gurobi-red)
![Numba](https://img.shields.io/badge/JIT-Numba-green)

Reimplementação em Python dos algoritmos exato (`BP&C`) e heurístico (`h-BP&C`) de **Florio, Hartl e Minner (2020)** para o Problema de Roteamento de Veículos com Demandas Estocásticas (*VRPSD*) sob política de reabastecimento ótimo. 
- Não funciona sem uma licença do gurobi WLS

---

## O que o código implementa

- **Programação Dinâmica Estocástica:** suporte a demandas discretas independentes (Poisson e Binomial Negativa com variância/média = 2), truncadas em `1e-5` sem renormalização.
- **Pricing em Numba (`@njit`):** algoritmo de *backward labeling* (BFS) compilado, com relaxação *ng-route* ($|\eta_i| = 12$), dominância exata e heurística com *bitmasks*, *Knapsack Completion Bound* e *Forward RCSP Bound*.
- **Problema Mestre Restrito (Gurobi):** modelo linear incremental com variáveis artificiais Big-M, heurística primal MIP, separação gulosa de *Rounded Capacity Cuts* (até 4 por iteração) e *3-Subset-Row Cuts* no nó raiz (ganho > 0,1%, teto de 6 cortes).
- **Branch-and-Bound:** exploração *best-bound* com *Strong Branching* sobre os arcos fracionários da formulação compacta.
- **Configurações suportadas:** políticas de reabastecimento ótimo (`OPT`) e reativo (`DTD`), frota livre ou fixa (`K`), fator de carga ajustável (`f`) e leitura de instâncias `.vrp` da CVRPLIB via `vrplib` (distâncias euclidianas sem arredondamento ou matriz explícita).

---

## Estrutura do código

O script está organizado em etapas sequenciais:

| Etapa | Componentes principais | Função |
| --- | --- | --- |
| **0. Ambiente** | `create_gurobi_env` | Inicializa a licença do Gurobi (WLS ou local). |
| **1. Instância** | `generate_poisson_pmf`, `Customer`, `Instance` | Lê arquivos `.vrp`, gera as PMFs, calcula distâncias, monta vizinhanças *ng-route* e empacota arrays NumPy. |
| **2. Cortes e Branching** | `RoundedCapacityCut`, `SubsetRowCut`, `build_forbidden_arcs` | Define os cortes válidos e traduz arcos forçados/proibidos da árvore. |
| **3. Kernels Numba** | `_pricing_solve_numba`, `_dominates_numba`, `_compute_*_bounds_numba` | Núcleo compilado do *backward labeling*, dominância e *completion bounds*. |
| **4. Pricing** | `PricingProblem` | Monta a matriz de duais $\gamma_{ij}$, máscaras de 3SRC e reconstrói as rotas. |
| **5. Mestre** | `MasterProblem`, `solve_ip_heuristic` | Mantém o RMP incremental no Gurobi, sincroniza cortes e roda a heurística primal. |
| **6. Separação** | `extract_arc_flows`, `separate_rccs`, `separate_3srcs` | Extrai fluxos $x_{ij}$ e separa cortes RCC e 3SRC. |
| **7. Solver B&B** | `solve_vrpsd_bpc` | Coordena o Branch-Price-and-Cut (*best-bound* + *Strong Branching*). |
| **8. Experimentos** | `load_instances_from_folder`, `run_all_paper_experiments` | Carrega instâncias em lote e executa as baterias de teste do artigo. |

---

## Requisitos

- Python 3.9+
- Licença ativa do Gurobi (local ou acadêmica WLS)

```bash
pip install gurobipy numba numpy vrplib
