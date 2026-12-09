# Relatório de Testes, Ciclo 01 (Pré-Produção)

> [!NOTE]
> Relatório **demonstrativo**, com dados fictícios, elaborado a partir do contexto de um sistema de gestão escolar.

| Item | Detalhe |
| :--- | :--- |
| **Período** | Dezembro/2026 |
| **Ambiente** | Staging (Web Angular v1.4.2 / API Spring Boot v1.4.0) |
| **Tipo de teste** | Manual, funcional e exploratório (SBTM), em nível de sistema, com foco em perfis de usuário |
| **Abordagem** | Baseada em risco (*risk-based testing*): prioridade para dados pessoais (LGPD) e financeiro |
| **Recomendação** | 🔴 **Go-Live NÃO recomendado** até a correção e o teste de confirmação de **2 defeitos impeditivos** (BUG-001 e BUG-002) |

## 1. Resumo Executivo
Foram encontrados **3 defeitos documentados** neste ciclo (2 impeditivos para o Go-Live):

| ID | Título resumido | Severidade | Prioridade | Impeditivo p/ Go-Live |
| :--- | :--- | :---: | :---: | :---: |
| [BUG-001](../02-bug-reports/BUG-001-vazamento-dados-api-idor.md) | Responsável acessa dados de alunos de terceiros (IDOR em `GET /api/v1/alunos/{id}`) | **Crítica** | Imediata | ✅ Sim |
| [BUG-002](../02-bug-reports/BUG-002-pix-qrcode-expirado-duplicidade.md) | Novo PIX não invalida a cobrança anterior e a tela mantém o código antigo | **Alta** | Alta | ✅ Sim |
| [BUG-003](../02-bug-reports/BUG-003-botao-confirmar-chamada-oculto-turma-numerosa.md) | Botão "Confirmar Chamada" fora da área visível em turmas numerosas (1366×768) | **Média** | Média | ⚠️ Recomendado corrigir antes do Go-Live |

**Defeitos por severidade:** Crítica: 1 | Alta: 1 | Média: 1 | Baixa: 0.

## 2. Escopo Executado

| Módulo | Perfis envolvidos | Casos de teste | Defeitos | Situação |
| :--- | :--- | :--- | :---: | :--- |
| Pessoas & Acesso (RBAC / LGPD) | Secretaria, Coordenação, Professor, Responsável | TC-PRO-03 ✅ · TC-RES-02 ❌ · TC-RES-05 ✅ · TC-RES-06 ✅ | BUG-001 | 🔴 Reprovado (Crítica) |
| Financeiro (cobrança PIX) | Responsável (Financeiro), Secretaria | TC-SEC-04 ❌ · TC-RES-03 ⛔ · TC-RES-04 ❌ | BUG-002 | 🔴 Reprovado (Alta) |
| Diário de Classe (frequência) | Professor | TC-PRO-01 ❌ | BUG-003 | 🟡 Aprovado com ressalva (usabilidade, Média) |
| Avaliação e Notas | Professor, Coordenação | TC-PRO-02 ✅ · TC-PRO-04 ✅ · TC-COO-02 ✅ · TC-COO-03 ✅ | Nenhum | 🟢 Aprovado |
| Acadêmico (cadastro, matrículas e turmas) | Secretaria, Coordenação | TC-SEC-01 ✅ · TC-SEC-02 ✅ · TC-SEC-03 ✅ · TC-COO-01 ✅ | Nenhum | 🟢 Aprovado |
| Portal do Responsável (boletim e frequência) | Responsável | TC-RES-01 ✅ | Nenhum | 🟢 Aprovado |

**Legenda:** ✅ Aprovado · ❌ Reprovado · ⛔ Bloqueado · 🔴 Reprovado (defeito impeditivo) · 🟡 Aprovado com ressalva · 🟢 Aprovado.

### Métricas de execução (casos de teste)
Os fluxos foram formalizados em [17 casos de teste](../04-test-cases/README.md), com matriz de rastreabilidade risco → caso → defeito. A evidência de cada caso está registrada em texto nos arquivos de casos.

| Planejados | Executados | Aprovados | Reprovados | Bloqueados | Não executados |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 17 | 16 | 12 | 4 | 1 | 0 |

* **Taxa de aprovação:** 12 de 16 executados (75%).
* **Reprovados (4 casos, 3 defeitos):** TC-RES-02 (BUG-001), TC-RES-04 e TC-SEC-04 (BUG-002, mesmo defeito visto por dois perfis) e TC-PRO-01 (BUG-003).
* **Bloqueado:** TC-RES-03 (sandbox do gateway indisponível).
* **Casos de prioridade P1:** 12 no total. 7 aprovados, 4 reprovados e 1 bloqueado.

## 3. Fora de Escopo neste Ciclo (não testado e motivo)

| Item não testado | Motivo | Risco associado |
| :--- | :--- | :--- |
| Conciliação automática por webhook do PIX | Sandbox do gateway indisponível em staging durante a janela de testes | **Alto:** baixa de pagamentos e conciliação sem validação (relaciona-se ao BUG-002 e ao TC-RES-03) |
| Exportação de histórico escolar em PDF (turmas encerradas) | Dados de anos letivos encerrados ainda em migração | Médio |
| Testes de carga e desempenho | Fora do escopo funcional/exploratório desta rodada | Médio |
| Acessibilidade (WCAG), compatibilidade entre navegadores e responsividade mobile (além do TC-RES-01) | Não planejados neste ciclo | Médio |
| Perfil "Admin/Gestão" | Não incluído na matriz de permissões deste ciclo | A definir com o cliente |

## 4. Defeito de Usabilidade (Nielsen) e UX

| ID | Descrição | Heurística violada | Severidade |
| :--- | :--- | :--- | :---: |
| [BUG-003](../02-bug-reports/BUG-003-botao-confirmar-chamada-oculto-turma-numerosa.md) | **Lançamento de frequência (Professor):** em turma com mais de 35 alunos, em notebook (1366×768), o botão "Confirmar Chamada" fica abaixo da dobra, sem indicação de rolagem nem aviso de alterações não salvas. | **Visibilidade do status do sistema** e **prevenção de erros** | Média |

## 5. Riscos Residuais

1. **Dados pessoais de menores (LGPD, art. 14 e art. 46):** enquanto o BUG-001 não for corrigido, há exposição de CPF, endereço e telefone de alunos a usuários não autorizados.
2. **Financeiro:** o BUG-002 pode gerar duas cobranças ativas para a mesma competência, e a conciliação por webhook não foi validada (TC-RES-03 bloqueado).
3. **Possível ocorrência em outros endpoints:** o BUG-001 pode se repetir em endpoints análogos (boletins, cobranças, documentos), que devem ser cobertos na regressão.
4. **Perda de chamadas** (BUG-003): pode afetar o cálculo de frequência mínima e a situação final do aluno.
5. **Cobertura limitada a 17 casos:** os fluxos fora desses casos (atividades, cursos extras, descontos e bolsas) não foram exercitados neste ciclo.

## 6. Critérios de Saída Propostos (para o Go-Live)

| # | Critério | Situação |
| :-: | :--- | :---: |
| 1 | Nenhum defeito de severidade Crítica em aberto | ❌ (BUG-001) |
| 2 | Nenhum defeito de severidade Alta em aberto nos fluxos de pagamento | ❌ (BUG-002) |
| 3 | Teste de confirmação dos defeitos corrigidos aprovado | ⏳ Pendente |
| 4 | Teste de regressão focada nas áreas impactadas aprovado | ⏳ Pendente |
| 5 | Validação do webhook PIX no sandbox do gateway (TC-RES-03) | ⏳ Pendente (ambiente indisponível) |
| 6 | 100% dos casos P1 aprovados | ❌ 7 de 12 (4 reprovados, 1 bloqueado) |
| 7 | Defeitos de severidade Média tratados ou aceitos formalmente pelo PO | ⏳ Pendente (BUG-003) |

**Decisão do ciclo:** critérios 1, 2 e 6 não atendidos, logo **Go-Live não recomendado** neste momento.

## 7. Próximos Passos Recomendados

1. **Correção do BUG-001:** validar o vínculo aluno × responsável no endpoint `GET /api/v1/alunos/{id}`, retornando `403` ou `404`. Verificar o mesmo padrão em boletins, cobranças e documentos.
2. **Correção do BUG-002:** invalidar o `txid` anterior ao gerar um novo PIX e atualizar reativamente QR Code, "Copia e Cola" e cronômetro na tela.
3. **Correção do BUG-003:** barra de ações fixa para a chamada e aviso de alterações não salvas.
4. **Teste de confirmação e regressão focada** (estimativa: **4 h**) após o deploy das correções, reexecutando TC-RES-02, TC-RES-04, TC-SEC-04 e TC-PRO-01, e cobrindo os endpoints análogos ao BUG-001.
5. **Reexecutar o TC-RES-03** assim que o sandbox do gateway estiver disponível, validando o webhook PIX.
6. Ampliar o escopo no Ciclo 02: atividades, cursos extras, descontos/bolsas, responsividade e acessibilidade.
