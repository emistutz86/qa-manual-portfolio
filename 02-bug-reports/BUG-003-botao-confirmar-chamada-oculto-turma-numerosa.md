# [BUG-003] Botão "Confirmar Chamada" fica fora da área visível em turmas numerosas (notebook 1366×768), sem indicação de rolagem

| Campo | Detalhe |
| :--- | :--- |
| **ID** | BUG-003 |
| **Status** | Novo |
| **Data / Autor** | 09/12/2026 · QA (autor do portfólio) |
| **Severidade** | **Média** (risco de a chamada não ser salva; há alternativa: rolar a página) |
| **Prioridade** | Média (corrigir antes do Go-Live, pois afeta o uso diário do Professor) |
| **Tipo** | Usabilidade / Interface |
| **Reprodutibilidade** | 5/5 (sempre que a turma tem mais de 35 alunos, na resolução indicada) |
| **Ambiente** | Staging (Web Angular v1.4.2 / API Spring Boot v1.4.0) · Chrome 131 · Windows 11 · 1366×768 · zoom 100% |
| **Perfil utilizado** | Professor (`professor.teste01@example.com`) |
| **Origem** | Caso de teste [TC-PRO-01](../04-test-cases/casos-professor.md) · Risco R3 · antes registrado como OBS-01 no [Relatório do Ciclo 01](../03-test-summary-reports/relatorio-executivo-ciclo-01.md) |
| **Heurística violada (Nielsen)** | #1 Visibilidade do status do sistema · #5 Prevenção de erros |

## Descrição
Ao lançar a frequência de uma turma com mais de 35 alunos em tela de notebook comum (1366×768), o botão **"Confirmar Chamada"** fica posicionado no fim da página, abaixo da dobra. Não há barra fixa, indicador de rolagem nem aviso de salvamento automático. O professor pode concluir que a chamada foi salva ao marcar presenças e sair da tela sem confirmar.

## Pré-condições
1. Professor autenticado, com turma de **38 alunos** (qualquer turma com mais de 35).
2. Navegador em 1366×768, zoom 100%.

## Passos para Reproduzir
1. Login com o perfil **Professor**.
2. Acessar **Diário > Frequência** e selecionar a turma de 38 alunos e a data da aula.
3. Marcar presença/falta de alguns alunos **sem rolar até o fim da lista**.
4. Observar a tela: procurar o botão de confirmação/salvamento.
5. Sair da tela (menu lateral) e voltar à mesma aula.

## Resultado Atual
* O botão "Confirmar Chamada" **não está visível** na área inicial, e não há indicação de que existe mais conteúdo abaixo.
* Não aparece aviso do tipo "alterações não salvas" ao sair da tela.
* Ao voltar à aula (passo 5), as marcações feitas **não estão salvas**.

## Resultado Esperado
1. O botão de confirmação fica **sempre acessível** (barra de ações fixa no rodapé ou no topo da lista).
2. O sistema informa o estado: "Chamada não confirmada" ou "Salvo automaticamente".
3. Ao sair com alterações pendentes, o sistema pede confirmação (*prevenção de erros*).
4. Ao salvar, mostra feedback claro de sucesso.

## Impacto
* **Dados acadêmicos:** chamadas perdidas ou incompletas afetam o cálculo de frequência (mínimo de 75%) e, em consequência, a situação final do aluno.
* **Retrabalho:** a secretaria/professor precisa corrigir a frequência depois.
* **Usuário:** insegurança no uso, em especial para professores menos habituados ao sistema.

## Sugestão de correção (não prescritiva)
Fixar a barra de ações ("Confirmar Chamada") com `position: sticky` no rodapé da lista, e/ou exibir um contador "X de 38 alunos marcados". Avaliar também a resolução 1366×768 como mínima suportada.

## Evidências
* **Evidência (texto):** Em turma de 38 alunos, a 1366×768 e zoom 100%, a tela inicial exibe as primeiras linhas da lista e nenhum botão de confirmação. O botão "Confirmar Chamada" só aparece após rolar a página até o último aluno. Não há barra de ações fixa, contador de marcações nem indicação de rolagem. Ao navegar para outra tela com marcações pendentes, nenhum aviso é exibido, e ao reabrir a aula as marcações não estão salvas. Reprodutibilidade: 5/5.
