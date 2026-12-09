# Casos de Teste: Perfil Professor

Voltar ao [índice](./README.md)

---

## TC-PRO-01. Lançar chamada em turma numerosa (notebook 1366×768)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Diário de Classe / Frequência · **P1** |
| **Técnica** | Caso de Uso + Checklist de usabilidade (heurísticas de Nielsen) |
| **Risco** | R3 |
| **Pré-condições** | Professor autenticado, com turma de **38 alunos** (valor ≥ 35). Resolução 1366×768, zoom 100%, Chrome 131. |

**Passos**
1. Acessar **Diário > Frequência** e escolher a turma e a data da aula.
2. Marcar presença/falta para todos os alunos, descendo a lista.
3. Ao final da lista, localizar o controle para **concluir/salvar** a chamada.
4. Salvar e recarregar a página.

**Resultado esperado**
* O botão **"Confirmar Chamada"** está visível ou é claramente acessível (barra fixa, ou indicação de rolagem).
* Há feedback de sucesso após salvar.
* Após recarregar, as presenças e faltas permanecem como lançadas.
* Se houver salvamento automático, o sistema comunica isso ao usuário.

**Status:** ❌ Reprovado ([BUG-003](../02-bug-reports/BUG-003-botao-confirmar-chamada-oculto-turma-numerosa.md))

**Evidência (texto):** Em turma de 38 alunos, a 1366×768, o botão "Confirmar Chamada" não aparece na área inicial e não há barra fixa nem indicação de rolagem. Ao sair da tela sem rolar até o fim, não houve aviso de alterações não salvas e as marcações não foram persistidas ao reabrir a aula.

---

## TC-PRO-02. Lançar nota (valor limite e formato)
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Avaliação e Notas · **P1** |
| **Técnica** | Análise de Valor Limite + Partição de Equivalência |
| **Risco** | R3 |
| **Pré-condições** | Professor autenticado, avaliação aberta na sua turma. Escala assumida de **0 a 10**, com 1 casa decimal (a validar com o PO). |

**Dados de teste**

| Entrada | Classe | Esperado |
| :--- | :--- | :--- |
| `-0,1` | Inválida (abaixo) | Rejeitada |
| `0` | Limite inferior | Aceita |
| `0,1` | Válida | Aceita |
| `9,9` / `10` | Válida / limite superior | Aceita |
| `10,1` | Inválida (acima) | Rejeitada |
| `7,55` | Casas decimais excedentes | Rejeitada ou arredondada conforme a regra, **informando ao usuário** |
| `7,5` e `7.5` (vírgula × ponto) | Formato | Mesmo valor armazenado |
| `abc`, vazio, `7,5,5` | Formato inválido | Rejeitada, com mensagem; vazio ≠ zero |
| `N/A`/ausente (se existir) | Aluno ausente | Tratado conforme a regra |

**Passos**
1. Acessar **Notas > turma > avaliação**.
2. Para cada valor da tabela, digitar em uma linha de aluno e salvar.
3. Recarregar e conferir o valor persistido e a média calculada.

**Resultado esperado:** valores inválidos são rejeitados com mensagem clara (sem erro 500); valores válidos persistem **exatamente** como exibidos; o cálculo da média usa a regra de arredondamento documentada.

**Status:** ✅ Aprovado

**Evidência (texto):** `-0,1` e `10,1` foram rejeitados com `400 Bad Request` e a mensagem "A nota deve estar entre 0 e 10" (sem erro `500`). `0`, `0,1`, `9,9` e `10` foram aceitos e persistiram idênticos após recarregar a página. `7,5` e `7.5` gravaram o mesmo valor (`7.5`). `7,55` foi rejeitado com "Use no máximo 1 casa decimal". `abc`, `7,5,5` e campo vazio foram rejeitados, e o campo vazio **não** foi gravado como zero. A média foi calculada conforme a regra de arredondamento documentada.

---

## TC-PRO-03. Isolamento: professor acessa apenas as suas turmas
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Pessoas & Acesso / Acadêmico · **P1** |
| **Técnica** | *Error Guessing* (autorização horizontal) |
| **Risco** | R1 |
| **Pré-condições** | Professor A (turmas 5A e 5B) e Professor B (turma 6A). Sessão do Professor A. |

**Passos**
1. Como Professor A, abrir a lista de chamada da turma 5A e anotar a URL e o ID.
2. Alterar o ID/URL para a turma 6A (do Professor B), pela barra de endereços.
3. Na aba *Network*, repetir a chamada de API de listagem e de gravação com o ID da turma 6A.
4. Conferir se a **lista de chamada** traz campos sensíveis (CPF do responsável, endereço, inadimplência).

**Resultado esperado**
* Passos 2 e 3: acesso **negado** (`403`/`404`), com tela de acesso negado. Nenhum dado nem gravação.
* Passo 4: a resposta traz **somente** os campos necessários à chamada (minimização de dados, LGPD).

**Status:** ✅ Aprovado

**Evidência (texto):** Como Professor A, o acesso à turma 6A (do Professor B) por URL retornou a tela "Acesso negado". As chamadas de API de listagem e de gravação com o ID da turma 6A retornaram `403 Forbidden`, sem dados no corpo. O payload da lista de chamada da turma própria trouxe apenas `id`, `nome` e `matricula`, sem CPF do responsável, endereço ou status de inadimplência.

---

## TC-PRO-04. Editar nota após o fechamento do período
| Campo | Detalhe |
| :--- | :--- |
| **Módulo / Prioridade** | Avaliação e Notas · **P2** |
| **Técnica** | Transição de Estado (período aberto → fechado) |
| **Risco** | R3 |
| **Pré-condições** | Período (bimestre) com status **Fechado** e notas já consolidadas. |

**Passos**
1. Como Professor, tentar alterar uma nota do período fechado (pela tela).
2. Tentar o mesmo pela API (reenviando a requisição de gravação).
3. Reabrir o período como perfil autorizado (Coordenação) e repetir a edição.

**Resultado esperado (regra assumida, a validar com o PO)**
* Professor não consegue editar nota de período fechado, nem pela tela nem pela API.
* A reabertura exige perfil autorizado e fica **registrada em trilha de auditoria** (quem, quando, valor anterior e novo).
* Após a reedição, a média e o boletim são recalculados de forma consistente.

**Status:** ✅ Aprovado

**Evidência (texto):** No período fechado, a tela do Professor exibiu os campos de nota desabilitados com a mensagem "Período encerrado", e a regravação via API retornou `403 Forbidden`. A Coordenação reabriu o período e editou a nota de 6,4 para 6,8; a trilha de auditoria registrou usuário, data/hora, valor anterior, valor novo e justificativa. A média e o boletim foram recalculados de forma consistente.
