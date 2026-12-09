# [BUG-002] Geração de novo QR Code PIX para mensalidade vencida não invalida cobrança anterior e causa divergência de status na tela

* **Severidade:** Alta (Impacto Financeiro e UX do Responsável)
* **Prioridade:** Alta (Corrigir antes do Go-Live)
* **Ambiente:** Staging (Web Angular v1.4.2 | API Spring Boot v1.4.0 | Chrome 131)
* **Perfil Utilizado:** Responsável Financeiro (`resp.financeiro02@example.com`)
* **Origem:** Casos de teste [TC-RES-04](../04-test-cases/casos-responsavel.md) e [TC-SEC-04](../04-test-cases/casos-secretaria.md) · Risco R2
* **Observação:** este relatório reúne dois comportamentos relacionados (estado obsoleto no front-end e não invalidação do `txid` anterior no back-end). Em um fluxo real, seriam abertos como dois defeitos vinculados.

## Descrição
Quando o Responsável acessa uma parcela com QR Code PIX já expirado e clica em **"Gerar Novo PIX"**, a API cria uma nova transação (`txid`), mas o front-end não atualiza o payload do código "Copia e Cola" exibido no modal sem que o usuário recarregue a página inteira (F5). Além disso, no banco/listagem da Secretaria, a mensalidade passa a exibir duas transações ativas simultâneas para a mesma competência.

## Pré-condições
1. Possuir um aluno matriculado com parcela financeira em aberto.
2. Possuir um QR Code PIX gerado anteriormente cujo tempo de expiração (`expiracaoSegundos`) já tenha sido ultrapassado.

## Passos para Reproduzir
1. Logar com o perfil **Responsável Financeiro**.
2. Navegar até **Financeiro > Mensalidades e Cobranças**.
3. Localizar a parcela com status `Aguardando Pagamento` (com PIX anterior expirado) e clicar em **Pagar com PIX**.
4. No modal aberto, clicar no botão **Atualizar / Gerar Novo QR Code**.
5. Clicar no botão **Copiar Código PIX (Copia e Cola)** e inspecionar o payload copiado (ou observar a aba *Network* no DevTools).
6. Em outra sessão, logar com o perfil **Secretaria** e consultar o extrato financeiro do respectivo aluno.

## Resultado Atual
* **No Front-end (Responsável):** A requisição `POST /api/v1/financeiro/cobrancas/{id}/pix` retorna `201 Created` com o novo `txid`, porém o estado do componente em tela mantém o código "Copia e Cola" antigo em cache, levando o usuário a tentar pagar um PIX expirado no app do banco.
* **No Back-end / Visão Secretaria:** A cobrança antiga não recebe status `CANCELADO/EXPIRADO`, gerando duplicidade de registros pendentes no painel administrativo da secretaria.

## Resultado Esperado
1. Ao gerar um novo PIX para a mesma parcela, o back-end deve invalidar/expirar formalmente o `txid` anterior antes de persistir o novo.
2. O front-end deve atualizar reativamente a imagem do QR Code, o código "Copia e Cola" e o cronômetro regressivo de expiração em tela imediatamente após o retorno `201 Created`.

## Evidências Técnicas (DevTools / API)
* **Endpoint:** `POST /api/v1/financeiro/cobrancas/8841/pix`
* **Response Status:** `201 Created`
* **Payload retornado pela API:** Novo `txid: "e99182b74c..."`
* **Valor copiado pelo botão da UI:** Permaneceu com `txid` anterior `"a44019f21b..."`
* **Evidência (texto):** O retorno da API trouxe o `txid` `e99182b74c...`, mas o botão "Copiar Código PIX" copiou o código associado ao `txid` anterior `a44019f21b...` até que a página fosse recarregada (F5). Na visão da Secretaria, a competência passou a exibir 2 cobranças PIX pendentes. Reprodutibilidade: 5/5.
