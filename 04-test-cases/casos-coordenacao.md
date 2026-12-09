# Casos de Teste: Perfil Coordenação

Voltar ao [índice](./README.md)

---

## TC-COO-01. Consultar o consolidado pedagógico da turma
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Acadêmico / Avaliação · **P2** |
| **Técnica** | Caso de Uso |
| **Risco** | R5 |
| **Pré-condições** | Coordenação autenticada. Turma com notas e frequência lançadas por 2 professores. |

**Passos**
1. Acessar **Acadêmico > Turmas > Consolidado**.
2. Conferir, por aluno, as médias por disciplina e o percentual de frequência.
3. Cruzar 3 alunos por amostragem com o que o professor lançou no Diário.
4. Aplicar filtros (disciplina, situação) e exportar a visão, se disponível.

**Resultado esperado**
* Os valores do consolidado são **idênticos** aos do Diário (médias e frequência).
* Os filtros refletem corretamente a situação.
* A coordenação **não vê** dados financeiros nem CPF completo (conforme a matriz de permissões, a validar com o PO).

**Status:** ✅ Aprovado

**Evidência (texto):** Em 3 alunos conferidos por amostragem, médias e frequência do consolidado foram idênticas às do Diário (2 professores). Os filtros por disciplina e por situação retornaram os registros corretos. A Coordenação não visualizou dados financeiros e o CPF apareceu mascarado.

---

## TC-COO-02. Alterar nota lançada (alçada e trilha de auditoria)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Avaliação e Notas · **P1** |
| **Técnica** | Tabela de Decisão (perfil × período) + Error Guessing |
| **Risco** | R3 |

**Tabela de decisão (regra assumida, a validar com o PO)**

| Perfil | Período aberto | Período fechado | Justificativa obrigatória | Auditoria |
| :--- | :---: | :---: | :---: | :---: |
| Professor (suas turmas) | Edita | **Bloqueado** | Não | Sim |
| Coordenação | Edita | Edita | **Sim** | Sim |
| Secretaria | Somente leitura | Somente leitura | n/a | n/a |
| Responsável | Somente leitura (dependentes) | Somente leitura | n/a | n/a |

**Passos**
1. Como Coordenação, alterar uma nota de período fechado **sem** informar a justificativa.
2. Repetir informando a justificativa.
3. Consultar a trilha de auditoria da nota.
4. Como Secretaria, tentar alterar a mesma nota (tela e API).

**Resultado esperado**
* Passo 1: bloqueado, pedindo a justificativa.
* Passo 2: alteração gravada; média e boletim recalculados.
* Passo 3: registro com usuário, data/hora, valor anterior, valor novo e justificativa.
* Passo 4: sem permissão de edição (`403`).

**Status:** ✅ Aprovado

**Evidência (texto):** A alteração de nota em período fechado sem justificativa foi bloqueada (`422 Unprocessable Entity`, "Justificativa obrigatória"). Com justificativa, a nota foi gravada e a média recalculada. A trilha de auditoria exibiu usuário, data/hora, valor anterior, valor novo e justificativa. A tentativa da Secretaria, pela tela e pela API, retornou `403 Forbidden`.

---

## TC-COO-03. Situação final do aluno: média × frequência (valor limite e tabela de decisão)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Avaliação e Notas / Frequência · **P1** |
| **Técnica** | Análise de Valor Limite + Tabela de Decisão |
| **Risco** | R3 |
| **Pré-condições** | Parâmetros assumidos (a validar com o PO): **média mínima 6,0**; **frequência mínima 75%** (LDB, Lei 9.394/96, art. 24, VI); recuperação disponível. |

**Casos derivados**

| # | Média final | Frequência | Resultado esperado |
| :-: | :---: | :---: | :--- |
| 1 | 6,0 | 75,0% | **Aprovado** (limite exato nos dois critérios) |
| 2 | 5,9 | 75,0% | Recuperação / Reprovado por nota (conforme a regra) |
| 3 | 6,0 | 74,9% | **Reprovado por frequência** (limite −0,1) |
| 4 | 6,1 | 75,1% | **Aprovado** |
| 5 | 5,9 | 74,9% | Reprovado por nota **e** por frequência (os dois motivos exibidos) |
| 6 | 10,0 | 100% | **Aprovado** (extremo superior) |
| 7 | 0,0 | 0% | **Reprovado** (extremo inferior) |

**Passos**
1. Preparar, com a Secretaria/Professor, alunos fictícios com cada combinação (ajustando notas e faltas).
2. Encerrar o período/ano letivo para a turma.
3. Conferir a **situação final** no consolidado, no boletim e na visão do Responsável.

**Resultado esperado:** a situação segue a tabela, é a mesma em todas as telas, e o **motivo** da reprovação é exibido (nota, frequência ou ambos). O cálculo do percentual de frequência (faltas ÷ aulas dadas) e o arredondamento seguem a regra documentada.

**Status:** ✅ Aprovado

**Evidência (texto):** As 7 combinações de média e frequência resultaram na situação esperada: (6,0 / 75,0%) Aprovado; (5,9 / 75,0%) Recuperação; (6,0 / 74,9%) Reprovado por frequência; (6,1 / 75,1%) Aprovado; (5,9 / 74,9%) Reprovado por nota e por frequência, com os dois motivos exibidos; (10,0 / 100%) Aprovado; (0,0 / 0%) Reprovado. A situação foi idêntica no consolidado, no boletim e na tela do Responsável.
