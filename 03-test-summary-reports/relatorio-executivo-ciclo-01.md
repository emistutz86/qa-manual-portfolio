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
Foram encontrados **2 defeitos documentados** neste ciclo:

| ID | Título resumido | Severidade | Prioridade | Impeditivo p/ Go-Live |
| :--- | :--- | :---: | :---: | :---: |
| [BUG-001](../02-bug-reports/BUG-001-vazamento-dados-api-idor.md) | Responsável acessa dados de alunos de terceiros (IDOR em `GET /api/v1/alunos/{id}`) | **Crítica** | Imediata | ✅ Sim |
| [BUG-002](../02-bug-reports/BUG-002-pix-qrcode-expirado-duplicidade.md) | Novo PIX não invalida a cobrança anterior e a tela mantém o código antigo | **Alta** | Alta | ✅ Sim |

**Defeitos por severidade:** Crítica: 1 | Alta: 1 | Média: 0 | Baixa: 0.
Há ainda **1 observação de usabilidade** (OBS-01, seção 4) sem relatório de defeito formal.

## 2. Escopo Executado

| Módulo | Perfis envolvidos | Foco | Defeitos | Situação |
| :--- | :--- | :--- | :---: | :--- |
| Pessoas & Acesso (RBAC / LGPD) | Secretaria, Coordenação, Professor, Responsável | Isolamento de dados e autorização (UI + API) | BUG-001 | 🔴 Reprovado (Crítica) |
| Financeiro (cobrança PIX) | Responsável (Financeiro), Secretaria | Geração de novo PIX para parcela vencida | BUG-002 | 🔴 Reprovado (Alta) |
| Diário de Classe (chamada) | Professor | Lançamento de frequência | — (OBS-01) | 🟡 Aprovado com ressalva de usabilidade |
| Acadêmico (turmas e matrículas) | Secretaria, Coordenação | Fluxos principais | Nenhum registrado | ⚪ Sem defeitos documentados (cobertura parcial) |

**Legenda:** 🔴 Reprovado (defeito impeditivo) · 🟡 Aprovado com ressalva · ⚪ Sem defeitos documentados, mas sem evidência de cobertura completa.

> **Limitação:** este ciclo não possui métricas de execução (casos planejados × executados × aprovados × reprovados × bloqueados), porque os fluxos ainda não foram formalizados em casos de teste. O módulo Acadêmico **não deve ser interpretado como "estável"**, e sim como "sem defeitos documentados". Veja a seção 6.

## 3. Fora de Escopo neste Ciclo (não testado e motivo)

| Item não testado | Motivo | Risco associado |
| :--- | :--- | :--- |
| Conciliação automática por webhook do PIX | Sandbox do gateway indisponível em staging durante a janela de testes | **Alto:** baixa de pagamentos e conciliação sem validação (relaciona-se ao BUG-002) |
| Exportação de histórico escolar em PDF (turmas encerradas) | Dados de anos letivos encerrados ainda em migração | Médio |
| Testes de carga e desempenho | Fora do escopo funcional/exploratório desta rodada | Médio |
| Acessibilidade (WCAG), compatibilidade entre navegadores e responsividade mobile | Não planejados neste ciclo | Médio |
| Perfil "Admin/Gestão" | Não incluído na matriz de permissões deste ciclo | A definir com o cliente |

## 4. Observações de Usabilidade (Nielsen) e UX

| ID | Observação | Heurística violada | Severidade sugerida |
| :--- | :--- | :--- | :---: |
| OBS-01 | **Lançamento de frequência (Professor):** ao salvar a chamada de uma turma com mais de 35 alunos, em notebook (1366×768), o botão "Confirmar Chamada" fica oculto abaixo da dobra, sem indicação de rolagem. O usuário fica em dúvida se o salvamento é automático. | **Visibilidade do status do sistema** e **prevenção de erros** | Baixa a Média (risco de chamada não salva) |

*Encaminhamento:* converter OBS-01 em relatório de defeito (com captura de tela) antes do próximo ciclo.

## 5. Riscos Residuais

1. **Dados pessoais de menores (LGPD, art. 14 e art. 46):** enquanto o BUG-001 não for corrigido, há exposição de CPF, endereço e telefone de alunos a usuários não autorizados.
2. **Financeiro:** o BUG-002 pode gerar duas cobranças ativas para a mesma competência, e a conciliação por webhook não foi validada.
3. **Possível ocorrência em outros endpoints:** o BUG-001 pode se repetir em endpoints análogos (boletins, cobranças, documentos), que devem ser cobertos na regressão.
4. **Cobertura funcional parcial** de Acadêmico, Matrícula, Notas e Frequência, sem métricas de execução.

## 6. Critérios de Saída Propostos (para o Go-Live)

| # | Critério | Situação |
| :-: | :--- | :---: |
| 1 | Nenhum defeito de severidade Crítica em aberto | ❌ (BUG-001) |
| 2 | Nenhum defeito de severidade Alta em aberto nos fluxos de pagamento | ❌ (BUG-002) |
| 3 | Teste de confirmação dos defeitos corrigidos aprovado | ⏳ Pendente |
| 4 | Teste de regressão focada nas áreas impactadas aprovado | ⏳ Pendente |
| 5 | Validação do webhook PIX no sandbox do gateway | ⏳ Pendente (ambiente indisponível) |
| 6 | Casos de teste dos fluxos principais por perfil executados | ⏳ Pendente (a formalizar) |

**Decisão do ciclo:** critérios 1 e 2 não atendidos, logo **Go-Live não recomendado** neste momento.

## 7. Próximos Passos Recomendados

1. **Correção do BUG-001:** validar o vínculo aluno × responsável no endpoint `GET /api/v1/alunos/{id}`, retornando `403` ou `404`. Verificar o mesmo padrão em boletins, cobranças e documentos.
2. **Correção do BUG-002:** invalidar o `txid` anterior ao gerar um novo PIX e atualizar reativamente QR Code, "Copia e Cola" e cronômetro na tela.
3. **Teste de confirmação e regressão focada** (estimativa: **4 h**) após o deploy das correções, cobrindo BUG-001, BUG-002 e os endpoints análogos.
4. **Formalizar casos de teste** dos fluxos principais por perfil (matrícula, notas, chamada, boletim, 2ª via de PIX) para gerar métricas de execução no Ciclo 02.
5. Reagendar a validação do webhook PIX assim que o sandbox do gateway estiver disponível.
6. Converter OBS-01 em defeito formal e ampliar o escopo para responsividade e acessibilidade.
