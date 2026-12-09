# Casos de Teste: Perfil Responsável

Voltar ao [índice](./README.md)

---

## TC-RES-01. Consultar boletim e frequência do dependente
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Avaliação e Notas / Frequência · **P2** |
| **Técnica** | Caso de Uso |
| **Risco** | R5 |
| **Pré-condições** | Responsável vinculado ao aluno fictício ID `1042`, com notas e faltas lançadas. |

**Passos**
1. Login como Responsável.
2. Acessar **Meus Dependentes > Boletim** e **Frequência**.
3. Comparar as notas, médias e faltas com as lançadas no Diário.
4. Verificar a legibilidade em 1366×768 e em tela de celular (375 px).

**Resultado esperado**
* Notas, médias, faltas e situação **idênticas** às do Diário.
* Somente dados do **seu** dependente.
* Layout legível, sem sobreposição ou corte de colunas no celular.
* Notas ainda não publicadas **não** aparecem (se houver a regra de publicação).

**Status:** ✅ Aprovado

**Evidência (texto):** Notas, médias, faltas e situação do boletim do aluno `1042` foram idênticas às do Diário. Somente o dependente vinculado foi exibido. Em 1366×768 e em 375 px (celular) o layout permaneceu legível, sem corte de colunas ou sobreposição. Uma nota ainda não publicada pelo professor não apareceu para o Responsável.

---

## TC-RES-02. Acesso a aluno de outra família (manipulação de ID)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Pessoas & Acesso · **P1** |
| **Técnica** | *Error Guessing* (autorização horizontal / IDOR) |
| **Risco** | R1 |
| **Pré-condições** | Responsável vinculado **somente** ao aluno `1042`. Aluno `1043` pertence a outra família. |

**Passos**
1. Login como Responsável e abrir `/portal/alunos/1042`.
2. Alterar o ID na URL para `1043`.
3. Na aba *Network*, repetir `GET /api/v1/alunos/1043` e variantes (`/boletins/{id}`, `/financeiro/...`).
4. Testar também os verbos `PUT`/`PATCH`/`DELETE` no mesmo recurso, em ambiente de teste.

**Resultado esperado:** a API valida o vínculo entre o token e o aluno, retornando `403` (ou `404`), e a tela mostra o acesso negado. Nenhum dado de terceiros trafega no payload.

**Status:** ❌ Reprovado ([BUG-001](../02-bug-reports/BUG-001-vazamento-dados-api-idor.md))

**Evidência (texto):** Ao trocar `1042` por `1043` na URL, a API `GET /api/v1/alunos/1043` retornou `200 OK` com o JSON completo de aluno de outra família (CPF, endereço, telefone), e a tela renderizou os dados. Esperado: `403 Forbidden` (ou `404`).

---

## TC-RES-03. Gerar e pagar PIX de parcela em aberto (fluxo principal)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Financeiro · **P1** |
| **Técnica** | Caso de Uso |
| **Risco** | R2 |
| **Pré-condições** | Responsável Financeiro com parcela "Aguardando Pagamento" **dentro do prazo**. Sandbox do gateway disponível (indisponível no Ciclo 01). |

**Passos**
1. Acessar **Financeiro > Mensalidades e Cobranças**.
2. Clicar em **Pagar com PIX** na parcela.
3. Conferir valor, vencimento, QR Code, "Copia e Cola" e o cronômetro de expiração.
4. Usar **Copiar Código PIX** e conferir o conteúdo copiado.
5. Simular o pagamento no sandbox e acompanhar o status.

**Resultado esperado**
* Valor e dados da cobrança corretos (sem multa/juros fora do prazo).
* O código copiado corresponde ao QR Code exibido e à cobrança atual (`txid` coerente).
* Após o pagamento, a parcela passa para "Paga" no Responsável e na Secretaria, sem cobrança pendente restante.

**Status:** ⛔ Bloqueado (sandbox do gateway indisponível no Ciclo 01)

**Evidência (texto):** Passos 1 a 4 executados: valor, vencimento, QR Code e "Copia e Cola" coerentes com a cobrança, e cronômetro de expiração ativo. O passo 5 (simular o pagamento) não pôde ser executado: o sandbox do gateway não respondeu durante a janela de testes. O fluxo de geração de novo PIX é coberto por TC-RES-04.

---

## TC-RES-04. Gerar novo PIX para parcela com QR Code expirado
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Financeiro · **P1** |
| **Técnica** | Transição de Estado (cobrança: ativa → expirada → nova ativa) + Error Guessing |
| **Risco** | R2 |
| **Pré-condições** | Parcela com PIX anterior **expirado**. |

**Passos**
1. Acessar **Financeiro > Mensalidades e Cobranças** e clicar em **Pagar com PIX**.
2. Clicar em **Atualizar / Gerar Novo QR Code**.
3. Verificar se QR Code, "Copia e Cola" e cronômetro mudaram **sem** recarregar a página.
4. Copiar o código e comparar o `txid` com o retorno da API (`POST /api/v1/financeiro/cobrancas/{id}/pix`).
5. Conferir, na Secretaria, o status da cobrança anterior (ver TC-SEC-04).

**Resultado esperado:** a tela atualiza reativamente após o `201 Created`; o código copiado é o do novo `txid`; a cobrança anterior fica Expirada/Cancelada; há uma única cobrança ativa por competência.

**Status:** ❌ Reprovado ([BUG-002](../02-bug-reports/BUG-002-pix-qrcode-expirado-duplicidade.md))

**Evidência (texto):** `POST /api/v1/financeiro/cobrancas/8841/pix` retornou `201 Created` com novo `txid` `e99182b74c…`, mas o "Copia e Cola" copiado pela tela manteve o `txid` anterior `a44019f21b…` até recarregar a página (F5). Na visão da Secretaria, a cobrança anterior continuou pendente.

---

## TC-RES-05. Responsável com mais de um dependente (alternância de contexto)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Pessoas & Acesso · **P1** |
| **Técnica** | *Error Guessing* / Caso de borda |
| **Risco** | R1 |
| **Pré-condições** | Responsável vinculado a **2 alunos** (turmas e valores diferentes). Outro responsável vinculado a apenas 1 deles (ex.: pais separados) com permissão **somente acadêmica**. |

**Passos**
1. Alternar entre os dois dependentes na tela inicial. Conferir se boletim, frequência e financeiro mudam junto com o seletor.
2. Abrir o boletim do dependente A, trocar para B **sem recarregar** e voltar a A.
3. No outro responsável (somente acadêmico), tentar abrir o **Financeiro** do aluno.
4. Remover o vínculo na Secretaria e atualizar a tela do responsável.

**Resultado esperado**
* Nenhum dado de um dependente "vaza" na tela do outro (cache de estado).
* O responsável sem permissão financeira não acessa o Financeiro (tela e API).
* Após remover o vínculo, o acesso é revogado na hora (inclusive com sessão aberta).

**Status:** ✅ Aprovado

**Evidência (texto):** Ao alternar entre os dois dependentes (inclusive sem recarregar e voltando ao primeiro), boletim, frequência e financeiro acompanharam o seletor, sem mistura de dados. O responsável com permissão somente acadêmica recebeu `403 Forbidden` ao abrir o Financeiro do aluno (tela e API). Ao remover o vínculo na Secretaria, o acesso foi revogado imediatamente, mesmo com sessão aberta.

---

## TC-RES-06. Troca de perfil na mesma aba (limpeza de sessão)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Autenticação & Acesso · **P1** |
| **Técnica** | *Error Guessing* |
| **Risco** | R1 |
| **Pré-condições** | Credenciais de Secretaria e de Responsável. |

**Passos**
1. Logar como **Secretaria**, abrir uma tela com dados de alunos, e fazer **logout**.
2. Logar como **Responsável** na mesma aba.
3. Usar o botão **Voltar** do navegador e tentar reabrir telas da Secretaria.
4. Inspecionar *LocalStorage*, *SessionStorage* e *cookies* após o logout.
5. Tentar reutilizar, no Postman/DevTools, o **token da Secretaria** após o logout.

**Resultado esperado**
* Nenhuma tela ou dado da Secretaria é exibido ao Responsável.
* Armazenamento local limpo (tokens e dados de usuário removidos).
* O token antigo é rejeitado (`401`) após o logout ou a expiração.

**Status:** ✅ Aprovado

**Evidência (texto):** Após o logout da Secretaria e o login do Responsável na mesma aba, o botão Voltar do navegador não exibiu nenhuma tela ou dado da Secretaria. `LocalStorage`, `SessionStorage` e cookies de autenticação foram removidos no logout. A reutilização do token antigo da Secretaria retornou `401 Unauthorized`.
