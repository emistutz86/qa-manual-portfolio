# [BUG-001] Perfil "Responsável" consegue visualizar dados financeiros e cadastrais de alunos de terceiros ao alterar ID na URL

* **Severidade:** Crítica (Violação de LGPD / Controle de Acesso)
* **Prioridade:** Imediata (Blocker para Go-Live)
* **Ambiente:** Staging (Web v1.4.2 | Chrome 131 / Windows 11)
* **Perfil Utilizado:** Responsável (`responsavel.teste01@example.com`)
* **Origem:** Caso de teste [TC-RES-02](../04-test-cases/casos-responsavel.md) · Risco R1 · Charter SBTM-01

## Descrição
Embora a interface liste apenas os dependentes vinculados ao responsável logado, ao acessar a tela de detalhes do aluno e alterar manualmente o parâmetro `alunoId` na URL, a aplicação carrega os dados pessoais (CPF, endereço, telefone) e histórico financeiro de alunos pertencentes a outras famílias.

## Passos para Reproduzir
1. Realizar login com o perfil **Responsável** (`responsavel.teste01@example.com`, vinculado apenas ao aluno ID `1042`).
2. Navegar até **Meus Dependentes > Detalhes do Aluno** (`https://staging.edumodelo.example/portal/alunos/1042`).
3. Na barra de endereços do navegador, alterar a URL para `https://staging.edumodelo.example/portal/alunos/1043` e pressionar Enter.
4. Observar os dados renderizados na tela e o retorno na aba *Network* do DevTools.

## Resultado Atual
A API `GET /api/v1/alunos/1043` retorna `200 OK` com o JSON completo do aluno de outra família, e o front-end renderiza as informações normalmente.

## Resultado Esperado
A API deve validar o vínculo entre o token JWT do usuário autenticado e o registro solicitado, retornando `403 Forbidden` (ou `404 Not Found`), e o front-end deve redirecionar para uma tela de acesso negado.

## Evidências Técnicas
* **Endpoint afetado:** `GET /api/v1/alunos/{id}`
* **Status recebido:** `200 OK` (Esperado: `403 Forbidden`)
* **Evidência (texto):** Com a sessão do Responsável vinculado apenas ao aluno `1042`, a requisição `GET /api/v1/alunos/1043` retornou `200 OK` com o JSON completo do aluno de outra família, incluindo `cpf`, `endereco` e `telefone`, e a tela de detalhes foi renderizada normalmente. O mesmo ocorreu ao consultar o histórico financeiro desse aluno pela tela. Reprodutibilidade: 5/5.