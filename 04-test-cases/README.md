# Casos de Teste por Perfil: EduModelo, sistema de gestão escolar fictício (demonstrativo)

> [!NOTE]
> Material **demonstrativo**, com dados fictícios. Os resultados esperados que dependem de regra de negócio da escola (nota mínima, percentual de frequência, alçadas) estão marcados como **"regra assumida, a validar com o PO"**. Na execução real, a base de teste (*test basis*) viria dos requisitos e das regras configuradas pela escola.

## Objetivo
Formalizar os **fluxos principais por perfil** (Secretaria, Professor, Coordenação, Responsável) em casos de teste manuais **rastreáveis a riscos e a defeitos**, complementando o [charter exploratório](../01-test-charters/charter-gestao-acessos-rbac.md).

## Arquivos

| Perfil | Arquivo | Casos |
| :--- | :--- | :---: |
| Secretaria | [casos-secretaria.md](./casos-secretaria.md) | 4 |
| Professor | [casos-professor.md](./casos-professor.md) | 4 |
| Coordenação | [casos-coordenacao.md](./casos-coordenacao.md) | 3 |
| Responsável | [casos-responsavel.md](./casos-responsavel.md) | 6 |
| **Total** | | **17** |

## Convenções

* **ID:** `TC-<PERFIL>-<nn>` (SEC, PRO, COO, RES).
* **Prioridade de teste** (derivada do risco do produto): **P1** (dados pessoais/LGPD, financeiro, perda de dados), **P2** (fluxo principal do perfil), **P3** (apoio/usabilidade).
* **Técnica (ISTQB CTFL cap. 4):** Partição de Equivalência (PE), Análise de Valor Limite (AVL), Tabela de Decisão (TD), Transição de Estado (TE), Teste de Caso de Uso (UC), *Error Guessing* (EG) e Checklist/Exploratório (EX).
* **Status:** ✅ Aprovado · ❌ Reprovado (BUG-xxx) · ⛔ Bloqueado · `Não executado`.
* **Ambiente de referência:** Staging (Web Angular v1.4.2 / API Spring Boot v1.4.0), Chrome 131, Windows 11, tela 1366×768, salvo indicação contrária.

> **Sobre os status e evidências:** como o portfólio é fictício, a evidência de cada caso é registrada **em texto** (campo "Evidência"), descrevendo o que foi observado (status HTTP, mensagens, valores). Resultado: **12 aprovados**, **4 reprovados** (os que reproduzem BUG-001, BUG-002 e BUG-003) e **1 bloqueado** (TC-RES-03, sandbox do gateway indisponível). **Execução:** 09/12/2026 · Staging (Web v1.4.2 / API v1.4.0) · Chrome 131 · Windows 11 · 1366×768.

## Resumo de Execução do Ciclo 01

| Total planejado | Executados | Aprovados | Reprovados | Bloqueados | Não executados |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 17 | 16 | 12 | 4 | 1 | 0 |

**Taxa de aprovação:** 12 de 16 executados (75%). Os 4 reprovados correspondem a **3 defeitos** distintos (TC-RES-04 e TC-SEC-04 expõem o mesmo BUG-002).
## Matriz de Rastreabilidade (Risco → Caso → Defeito)

| Risco do produto | Casos | Defeitos |
| :--- | :--- | :--- |
| R1. Exposição de dados pessoais de alunos/responsáveis (LGPD) | TC-RES-02, TC-RES-05, TC-RES-06, TC-PRO-03 | BUG-001 |
| R2. Cobrança financeira incorreta ou duplicada (PIX) | TC-SEC-04, TC-RES-03, TC-RES-04 | BUG-002 |
| R3. Perda ou inconsistência de registros acadêmicos (notas/frequência) | TC-PRO-01, TC-PRO-02, TC-PRO-04, TC-COO-02, TC-COO-03 | BUG-003 |
| R4. Regra de matrícula e vagas mal aplicada | TC-SEC-01, TC-SEC-02, TC-SEC-03 | — |
| R5. Informação acadêmica incorreta ao responsável | TC-RES-01, TC-COO-01 | — |

## Técnicas de projeto de teste aplicadas

| Técnica | Onde | Valores/estados |
| :--- | :--- | :--- |
| **Análise de Valor Limite** | TC-SEC-03 (vagas da turma), TC-PRO-02 (nota 0–10), TC-COO-03 (frequência mínima) | Limites e vizinhos: −0,1 · 0 · 10 · 10,1; 74,9 · 75 · 75,1 % |
| **Transição de Estado** | TC-SEC-02 (matrícula) | Pré-matrícula → Ativa → Trancada → Cancelada, com transições inválidas |
| **Tabela de Decisão** | TC-COO-03 (situação final do aluno por média × frequência) | Combinações de média e frequência |
| **Partição de Equivalência** | TC-SEC-01, TC-PRO-02 | Dados válidos e inválidos (CPF, e-mail, formato de nota) |
| **Caso de Uso** | TC-RES-01, TC-RES-03, TC-COO-01 | Fluxos principais ponta a ponta |
| ***Error Guessing*** | TC-RES-02, TC-RES-04, TC-RES-06, TC-PRO-03 | Manipulação de ID, reuso de estado, troca de sessão |
