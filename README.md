# SP3 MCP

Conecta a IA (Claude) ao **Sistema SP3** (`controle.sp3company.com`). Você conversa com a IA e ela vê e atualiza suas atividades — sem abrir o sistema.

Exemplos: *"quais minhas atividades hoje?"*, *"quais estão paradas?"*, *"como está o financeiro?"*, *"gera contrato da Dentalkids"*.

## 1. Gere seu token

No sistema, vá em **Configurações → Conexão com IA (MCP)** e clique em **Gerar**. Copie o token (`sp3_...`) — ele aparece só uma vez.

## 2. Configure no Claude

### Claude Desktop
Edite o arquivo de config (no Mac: `~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "sp3": {
      "command": "npx",
      "args": ["-y", "github:shimavera/sp3-mcp"],
      "env": { "SP3_TOKEN": "COLE_SEU_TOKEN_AQUI" }
    }
  }
}
```

Reinicie o Claude Desktop.

### Claude Code
```bash
claude mcp add sp3 --env SP3_TOKEN=COLE_SEU_TOKEN_AQUI -- npx -y github:shimavera/sp3-mcp
```

## Ferramentas disponíveis

| Ferramenta | O que faz |
|---|---|
| `quem_sou_eu` | Confirma quem está conectado |
| `visao_geral` | Resumo: totais, suas pendências, por cliente |
| `minhas_atividades` | Suas atividades (filtra por status/cliente) |
| `atividades` | Atividades de toda a agência |
| `listar_clientes` | Clientes e projetos |
| `criar_cliente_e_projeto` | Cria cliente mínimo e projeto inicial (sócio) |
| `listar_tipos_tarefa` | Lista chaves, nomes e aliases do catálogo de tarefas |
| `criar_atividade` | Cria atividade classificada num projeto, com responsável e observações |
| `concluir_atividade` | Marca como concluída |
| `atualizar_status` | Muda o status |
| `comentar_atividade` | Comenta / anexa evidência |
| `atividades_paradas` | Atividades abertas com prazo vencido |
| `ver_financeiro` | MRR, recebíveis e cobranças do mês (sócio) |
| `preparar_contrato` | Dados cadastrais e comerciais para contrato (sócio) |
| `gerar_contrato` | Gera DOCX/PDF no Hermes (sócio) |
| `enviar_contrato_clicksign` | Faz upload do PDF no SP3 e envia para Clicksign com retorno dos IDs e status (sócio) |

## Registro de atividades

1. Confira se já existe uma atividade para o mesmo trabalho.
2. Consulte `listar_tipos_tarefa` e informe `tipo_chave` para reutilizar o tipo correspondente.
3. Quando faltar uma categoria, envie `novo_tipo` com um nome curto e reutilizável. O sistema cadastra o tipo junto com a primeira atividade.
4. Use `description` para escopo, quantidade, período, links e evidências. Informe o projeto e o responsável. Conclua após validar a entrega.

## Segurança

O token é pessoal e age **em seu nome** — tudo que você faz fica registrado como seu. Pode revogá-lo a qualquer momento em Configurações. Nunca compartilhe.

Financeiro e dados usados em contrato exigem token de sócio. O MCP não assina
automaticamente em nome de ninguém, mas pode criar e enviar um envelope
Clicksign para os signatários configurados. Ele não cria cobranças nem movimenta valores.

`criar_cliente_e_projeto` também exige token de sócio. O cliente é criado como
lead, sem contrato, cobrança ou ciclo financeiro. A mensalidade é opcional e
fica registrada no cadastro. Depois, use `criar_atividade` com o `project.id`
retornado. Cadastros ativos com o mesmo nome retornam conflito em vez de criar
duplicata.

## Hermes

No ambiente do Hermes, configure um token pessoal de sócio fora do repositório:

```bash
SP3_TOKEN=sp3_seu_token_pessoal
SP3_URL=https://controle.sp3company.com
SP3_CONTRACT_GENERATOR=/root/hermes-content-os/contracts/sp3/generate-sp3-contract.mjs
SP3_CONTRACT_CWD=/root/hermes-content-os
SP3_CONTRACT_OUTPUT_DIR=output/contracts
```

Com `SP3_CONTRACT_GENERATOR`, a ferramenta `gerar_contrato` executa o gerador
local do Hermes e retorna os caminhos do DOCX e PDF. O arquivo continua pendente
de revisão e assinatura humana.

## Variáveis

| Env | Obrigatório | Padrão |
|---|---|---|
| `SP3_TOKEN` | sim | — |
| `SP3_URL` | não | `https://controle.sp3company.com` |

Para um contrato de prestador, informe o PDF, o título, `signer_name` e `signer_email` em `enviar_contrato_clicksign`. Se o documento indicar o CPF ou a anuência em nome próprio, os campos opcionais são `signer_cpf` e `signer_also_consents`. O MCP mantém a mesma conexão autenticada ao Controle SP3 e o contrato fica em Assinaturas Eletrônicas.

`cadastrar_colaborador_sem_carteira` salva o nome e o e-mail de um colaborador com zero clientes vinculados. O acesso de login pode ser entregue depois pelo fluxo de redefinição de senha.
