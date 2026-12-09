# Casos de Teste: Perfil Secretaria

Voltar ao [índice](./README.md)

---

## TC-SEC-01. Cadastrar aluno com responsável (dados válidos e inválidos)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Pessoas & Acesso · **P2** |
| **Técnica** | Partição de Equivalência + Caso de Uso |
| **Risco** | R4 |
| **Pré-condições** | Usuário Secretaria autenticado. Ano letivo vigente com turma disponível. |
| **Dados de teste** | Válido: aluno "Aluno Teste Um", nascimento 10/05/2015, responsável "Resp. Teste" com CPF válido fictício. Inválidos: CPF com dígito verificador errado; CPF com letras; e-mail sem `@`; nascimento no futuro; CPF do responsável já cadastrado. |

**Passos**
1. Acessar **Pessoas > Alunos > Novo aluno**.
2. Preencher os dados do aluno e vincular um responsável novo.
3. Salvar.
4. Repetir o passo 2 e 3 com cada dado inválido, um de cada vez.

**Resultado esperado**
* Dados válidos: aluno e responsável criados e vinculados, com mensagem de sucesso. Responsável aparece no vínculo do aluno.
* Cada dado inválido: **bloqueia o salvamento**, com mensagem clara indicando o campo e o motivo. Nenhum registro parcial é criado.
* CPF duplicado: o sistema avisa e oferece reaproveitar o cadastro existente, sem duplicar a pessoa.
* Os dados exibidos pós-salvamento (CPF) seguem a regra de mascaramento definida (assumida, a validar com o PO).

**Status:** ✅ Aprovado

**Evidência (texto):** Dados válidos: aluno e responsável criados (`POST` retornou `201 Created`) e o vínculo aparece na ficha do aluno. As 5 entradas inválidas (CPF com dígito verificador errado, CPF com letras, e-mail sem `@`, nascimento futuro) foram bloqueadas com `400 Bad Request` e mensagem indicando o campo (`cpf`, `email`, `dataNascimento`); nenhum registro parcial surgiu na listagem. CPF duplicado: o sistema exibiu "CPF já cadastrado" e ofereceu reaproveitar a pessoa existente, sem duplicar. Após salvar, o CPF é exibido mascarado (`***.456.789-**`).

---

## TC-SEC-02. Ciclo de vida da matrícula (transição de estado)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Matrículas · **P1** |
| **Técnica** | Transição de Estado |
| **Risco** | R4 |
| **Pré-condições** | Aluno cadastrado, sem matrícula no ano letivo. Turma com vagas. |

**Estados assumidos (a validar com o PO):** Pré-matrícula → Ativa → Trancada → Cancelada (e Transferida).

**Passos / transições**

| # | Ação | Resultado esperado |
| :-: | :--- | :--- |
| 1 | Criar pré-matrícula | Estado "Pré-matrícula"; aluno **não** aparece na lista de chamada |
| 2 | Efetivar matrícula | Estado "Ativa"; aluno aparece na turma, no diário e no financeiro (parcelas geradas) |
| 3 | Trancar matrícula | Estado "Trancada"; aluno sai do diário **sem perder o histórico**; vaga conforme regra |
| 4 | **(inválida)** Tentar efetivar uma matrícula já "Ativa" na mesma turma | Bloqueio com mensagem; sem duplicidade |
| 5 | **(inválida)** Tentar matricular o mesmo aluno em duas turmas do mesmo ano/série | Bloqueio ou alerta conforme a regra |
| 6 | Cancelar matrícula | Estado "Cancelada"; cobranças futuras canceladas; histórico preservado; ação registrada em trilha de auditoria |

**Resultado esperado:** apenas as transições válidas são permitidas, e cada estado reflete corretamente nos módulos dependentes (Diário e Financeiro).

**Status:** ✅ Aprovado

**Evidência (texto):** Transições 1 a 3 e 6 funcionaram como esperado: a pré-matrícula não gerou o aluno na lista de chamada; ao efetivar, o aluno apareceu no Diário e foram geradas 12 parcelas; ao trancar, saiu do Diário com o histórico preservado; ao cancelar, as parcelas futuras ficaram "Canceladas" e a ação foi registrada na trilha de auditoria (usuário, data/hora). Transições inválidas (4 e 5) foram rejeitadas com `409 Conflict` e a mensagem "Aluno já possui matrícula ativa neste ano letivo", sem duplicidade.

---

## TC-SEC-03. Limite de vagas da turma (análise de valor limite)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Acadêmico / Matrículas · **P2** |
| **Técnica** | Análise de Valor Limite |
| **Risco** | R4 |
| **Pré-condições** | Turma "Turma Teste 5A" com capacidade configurada **N = 30** (valor assumido). |

**Dados de teste:** turma com **29**, **30** e **31** alunos (limite −1, limite, limite +1).

**Passos**
1. Com 29 matriculados, matricular mais 1 aluno (vai a 30).
2. Tentar matricular o 31º aluno.
3. Cancelar uma matrícula e tentar matricular novamente.

**Resultado esperado**
* 29→30: permitido.
* 30→31: **bloqueado** (ou exige autorização explícita registrada, conforme regra a validar). A mensagem informa a lotação.
* Após o cancelamento, a vaga é liberada e a nova matrícula é permitida.
* O contador de vagas da tela é consistente com a lista de alunos.

**Status:** ✅ Aprovado

**Evidência (texto):** Com 29 alunos, a matrícula do 30º foi aceita (contador `30/30`). A tentativa do 31º foi bloqueada com `409 Conflict` e a mensagem "Turma lotada (30/30)". Após cancelar uma matrícula, a vaga foi liberada (`29/30`) e a nova matrícula foi aceita. O contador da tela coincidiu com o número de linhas da lista de alunos nas três situações.

---

## TC-SEC-04. Consultar extrato financeiro e status das cobranças PIX
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Financeiro · **P1** |
| **Técnica** | Caso de Uso + Error Guessing |
| **Risco** | R2 |
| **Pré-condições** | Aluno com parcela vencida, que já teve um PIX gerado e expirado. Acesso a um segundo perfil (Responsável Financeiro) para gerar novo PIX. |

**Passos**
1. Como Responsável Financeiro, gerar um novo PIX para a parcela vencida (ver TC-RES-04).
2. Como **Secretaria**, abrir **Financeiro > Extrato do aluno** e localizar a parcela.
3. Verificar quantas cobranças PIX constam como **ativas/pendentes** para a mesma competência e o status da cobrança anterior.
4. Filtrar por situação (Pendente, Paga, Vencida, Cancelada/Expirada) e conferir os totais.

**Resultado esperado**
* Para a mesma competência, **apenas 1 cobrança PIX ativa**. A anterior consta como **Expirada/Cancelada**, com data/hora.
* O total em aberto não é duplicado.
* Os filtros e os totais refletem os status corretamente.

**Status:** ❌ Reprovado ([BUG-002](../02-bug-reports/BUG-002-pix-qrcode-expirado-duplicidade.md))

**Evidência (texto):** No extrato da Secretaria, a parcela da competência 03/2026 exibiu **2 cobranças PIX pendentes** (`txid` `a44019f21b…` e `e99182b74c…`). Esperado: 1 ativa e a anterior como Expirada/Cancelada. O total em aberto não foi duplicado, mas a listagem passou a mostrar duas linhas pendentes para a mesma competência.
