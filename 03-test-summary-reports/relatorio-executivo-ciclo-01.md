# Relatório Executivo de Testes — Ciclo 01 (Pré-Produção)

**Data:** Dezembro/2026 | **Ambiente:** Staging | **Status Recomendado:** ⚠️ Go-Live Condicionado (1 Blocker pendente)

## 1. Escopo Executado (O que foi testado)
| Módulo | Perfis Validados | Status | Bugs Encontrados |
| :--- | :--- | :--- | :--- |
| Autenticação & Permissões (LGPD) | Admin, Secretaria, Professor, Responsável | 🔴 Crítico | 1 Crítico, 1 Baixo |
| Acadêmico (Turmas e Matrículas) | Secretaria, Coordenação | 🟢 Estável | 1 Médio (Usabilidade) |
| Diário de Classe (Notas e Faltas) | Professor, Coordenação | 🟡 Atenção | 1 Alto, 2 Baixos |
| Financeiro (Emissão PIX) | Secretaria, Responsável | 🟢 Estável | 0 |

## 2. Fora de Escopo neste Ciclo (O que não foi testado e por quê)
* **Conciliação bancária automática de webhook PIX:** Não executado devido à indisponibilidade do sandbox do gateway de pagamento em *staging* durante a janela de testes.
* **Exportação de histórico escolar em PDF para turmas encerradas:** Massa de dados de anos letivos encerrados ainda em migração.
* **Testes de carga/performance simultânea:** Fora do escopo funcional/exploratório desta rodada.

## 3. Principais Pontos de Usabilidade & UX Observados
* **Lançamento de Frequência (Professor):** Ao salvar a chamada de uma turma com mais de 35 alunos em telas de notebook (1366x768), o botão "Confirmar Chamada" fica oculto abaixo da dobra sem indicação visual de rolagem, gerando dúvida se o salvamento é automático.

## 4. Próximos Passos Recomendados
1. Correção imediata do `BUG-001` (validação de vínculo no endpoint de alunos) e `BUG-002` (arredondamento de médias).
2. Execução de rodada curta de **Reteste + Regressão Focada** (estimativa: 4h) após o deploy das correções.
