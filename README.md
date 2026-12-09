# Portfólio de QA Manual, Funcional & Exploratório

Repositório demonstrativo de artefatos de Qualidade de Software para aplicações Web (SPA) e APIs REST, com foco em **usabilidade, regras de negócio, casos de borda e segurança/LGPD (controle de acesso)**.

> [!NOTE]
> **Material demonstrativo e fictício.** Os artefatos simulam testes em um sistema de gestão escolar (SIS/ERP) inexistente, chamado aqui de **"EduModelo"**, com perfis Secretaria, Professor, Coordenação e Responsável. Nomes, URLs, versões, e-mails, IDs e dados são **fictícios** e não se referem a nenhuma empresa, cliente ou produto real. Não se trata de resultado de testes executados em ambiente de terceiros.

## Metodologia de Trabalho
1. **Análise de riscos e personas:** identificação dos fluxos críticos de negócio e da matriz de permissões (base de teste a ser validada com o PO/cliente).
2. **Testes exploratórios com SBTM (*Session-Based Test Management*):** sessões cronometradas, com missão definida em *charter*.
3. **Inspeção front-end + back-end:** uso de DevTools (Network/Console) para distinguir falhas de interface de falhas de API (payload e status HTTP).
4. **Relato de defeitos acionável:** passos reproduzíveis, resultado atual × esperado, evidência e classificação de **severidade** (impacto técnico/negócio) separada de **prioridade** (urgência de correção).
5. **Relatório de ciclo de teste:** escopo executado, escopo não testado (com motivo), defeitos por severidade, riscos residuais e recomendação.

## Artefatos Disponíveis

| Tipo | Artefato | Observação |
| :--- | :--- | :--- |
| Charter exploratório | [SBTM-01: Controle de acesso (RBAC) e LGPD](./01-test-charters/charter-gestao-acessos-rbac.md) | Sessão de 90 min, 4 perfis |
| Relatório de defeito | [BUG-001: Responsável acessa dados cadastrais de alunos de terceiros via IDOR no endpoint de alunos](./02-bug-reports/BUG-001-vazamento-dados-api-idor.md) | Severidade **Crítica** (LGPD / controle de acesso) |
| Relatório de defeito | [BUG-002: Novo QR Code PIX não invalida a cobrança anterior e a tela mantém o código antigo](./02-bug-reports/BUG-002-pix-qrcode-expirado-duplicidade.md) | Severidade **Alta** (impacto financeiro e UX) |
| Relatório de defeito | [BUG-003: Botão "Confirmar Chamada" fora da área visível em turmas numerosas (1366×768), sem indicação de rolagem](./02-bug-reports/BUG-003-botao-confirmar-chamada-oculto-turma-numerosa.md) | Severidade **Média** (usabilidade / risco de perda de dados) |
| Casos de teste | [Casos de teste por perfil (17 casos)](./04-test-cases/README.md): [Secretaria](./04-test-cases/casos-secretaria.md) · [Professor](./04-test-cases/casos-professor.md) · [Coordenação](./04-test-cases/casos-coordenacao.md) · [Responsável](./04-test-cases/casos-responsavel.md) | AVL, transição de estado, tabela de decisão, matriz de rastreabilidade |
| Relatório de ciclo | [Relatório de Testes, Ciclo 01 (pré-produção)](./03-test-summary-reports/relatorio-executivo-ciclo-01.md) | Cobertura, fora de escopo, riscos e recomendação |

## Classificação de Severidade e Prioridade

| Severidade | Critério | Exemplo neste portfólio |
| :--- | :--- | :--- |
| **Crítica** | Violação de segurança/LGPD, perda ou corrupção de dados, ou funcionalidade central inoperante, sem alternativa | BUG-001 |
| **Alta** | Funcionalidade importante com impacto financeiro ou de negócio, com solução paliativa limitada | BUG-002 |
| **Média** | Funcionalidade afetada, com alternativa razoável ou impacto restrito | BUG-003 |
| **Baixa** | Cosmético, texto ou usabilidade menor, sem impacto no resultado | — |

**Prioridade** (Imediata / Alta / Média / Baixa) indica a ordem de correção e é definida com o negócio. Ela pode diferir da severidade.

## Terminologia
Os artefatos seguem o vocabulário do ISTQB (CTFL): *defeito* (a manifestação observada é a *falha*), *condição de teste*, *teste de confirmação*, *teste de regressão*, *critérios de saída* e *risco residual*. No dia a dia, "bug" é usado como sinônimo informal de defeito.
