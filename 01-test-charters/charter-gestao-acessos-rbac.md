# Charter de Teste Exploratório — Controle de Acesso (RBAC) e Conformidade LGPD

* **Sessão:** SBTM-01 (Duração estimada: 90 minutos)
* **Módulos Alvo:** Pessoas & Acesso, Acadêmico (Notas/Frequência) e Financeiro
* **Ambiente:** Staging (Web + Inspeção de API REST via DevTools)

## Objetivo da Sessão (Missão)
Explorar os limites de permissão entre os perfis **Secretaria**, **Professor**, **Coordenação** e **Responsável**, verificando se o isolamento de dados sensíveis de alunos e responsáveis (LGPD) é respeitado tanto na renderização visual (Front-end) quanto nas validações de autorização dos endpoints (Back-end).

## Matriz Rápida de Verificação por Persona

| Ação / Recurso | Secretaria | Coordenação | Professor | Responsável |
| :--- | :---: | :---: | :---: | :---: |
| Ver dados pessoais completos e CPF de todos os alunos | ✅ Permitido | ⚠️ Parcial | ❌ Bloqueado | ❌ Só dependentes |
| Lançar/Editar notas e faltas no Diário de Classe | ❌ Somente leitura | ✅ Permitido | ✅ Só suas turmas | ❌ Bloqueado |
| Consultar inadimplência e emitir 2ª via PIX | ✅ Permitido | ❌ Bloqueado | ❌ Bloqueado | ✅ Só dependentes |
| Alterar parâmetros financeiros / conceder descontos | ⚠️ Conforme alçada | ❌ Bloqueado | ❌ Bloqueado | ❌ Bloqueado |

## Heurísticas e Cenários de Borda Executados
1. **Navegação Direta por URL (Deep Linking):** Copiar uma rota administrativa (`/admin/financeiro/relatorios`) e colar diretamente no navegador autenticado como `Professor` ou `Responsável`.
2. **Manipulação de IDs (IDOR na API):** Interceptar/observar chamadas `GET /api/v1/alunos/{id}` e `GET /api/v1/boletins/{id}` alterando o identificador para registros fora da turma do professor ou fora da família do responsável.
3. **Vazamento em Payloads JSON (Over-fetching):** Verificar na aba *Network* se endpoints de listagem simples (ex: lista de chamada do professor) trafegam campos sensíveis ocultos no JSON (como CPF do responsável, endereço residencial ou status de inadimplência).
4. **Expiração e Troca de Sessão:** Realizar logout de um perfil administrativo e login imediato com perfil restrito na mesma aba para validar limpeza completa de *LocalStorage / SessionStorage* e cache de estado do front-end.
