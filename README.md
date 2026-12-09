# Portfólio de QA Manual, Funcional & Exploratório

Repositório demonstrativo de artefatos de Qualidade de Software voltados para aplicações Web (SPA) e APIs REST, com foco em **usabilidade, regras de negócio, casos de borda e segurança/LGPD (RBAC)**.

## Metodologia de Trabalho
1. **Mapeamento de Personas e Riscos:** Identificação dos fluxos críticos de negócio e matriz de permissões.
2. **Session-Based Test Management (SBTM):** Execução de sessões exploratórias cronometradas com objetivos claros (*Charters*).
3. **Inspeção Front-end + Back-end:** Uso de Browser DevTools (Network/Console) para isolar falhas visuais de erros de payload/status HTTP na API.
4. **Reporte Acionável:** Bugs documentados com passos enxutos, evidências visuais e classificação clara de severidade.

## Artefatos Disponíveis neste Repositório
* [Exemplo de Charter Exploratório (Permissões e LGPD)](./01-test-charters/charter-gestao-acessos-rbac.md)
* [BUG-001: Exposição indevida de dados cadastrais via endpoint (Severidade: Crítica)](./02-bug-reports/BUG-001-vazamento-dados-api-idor.md)
* [BUG-002: Inconsistência no arredondamento de notas e bloqueio de tela (Severidade: Alta)](./02-bug-reports/BUG-002-erro-calculo-media-arredondamento.md)
* [Relatório Executivo de Ciclo de Testes (Cobertura & Riscos)](./03-test-summary-reports/relatorio-executivo-ciclo-01.md)