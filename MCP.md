# MCP remoto

**URL:** https://elitepolartelinha.com/mcp · POST JSON-RPC 2.0 · Streamable HTTP com resposta JSON, sem SSE. O servidor aceita 2025-11-25, 2025-06-18 e 2025-03-26. Use o cabeçalho Authorization com Bearer em cada requisição. Nunca envie a chave ao GitHub.

## Exemplo para OpenCode

Mescle a entrada `vitrine` com os servidores que já existem na configuração do cliente. A variável deve estar disponível para o processo que lê a configuração.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "vitrine": {
        "type": "remote",
        "url": "https://elitepolartelinha.com/mcp",
        "oauth": false,
        "headers": {"Authorization": "Bearer {env:VITRINE_API_KEY}"}
      }
    }
  }
}
```

Em outro cliente, use o campo de segredo ou de autenticação Bearer oferecido por ele. A sintaxe de variável acima é específica do OpenCode. Se o cliente não aceitar cabeçalhos privados, use a [API](API.md) em um ambiente seguro.

## Teste sem modificar dados

Após a inicialização do cliente, consulte `tools/list` para obter os nomes e esquemas permitidos pela chave. Exemplo de mensagem:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"listar_vitrines","arguments":{}}}
```

Confira primeiro `error` e depois `result.isError`. Em caso de rejeição, `result.structuredContent` contém `erro` e `status`. Em caso de sucesso, leia `result.structuredContent.vitrines`.

| Objetivo | Ferramentas |
|---|---|
| Vitrine | listar_vitrines, criar_vitrine, ler_vitrine, editar_vitrine, publicar_vitrine |
| Versões | historico_vitrine, restaurar_versao, descartar_rascunho |
| Mídias | listar_conteudo, como_enviar_arquivos, apagar_conteudo |
| Equipe | equipe_listar, equipe_convidar, equipe_remover |
| Relatórios | desempenho, avisos |
| Saldo e saques | financeiro, sacar |
| Conta | ler_conta, alterar_preferencias, alterar_dados_cadastrais, alterar_email, alterar_telefone, alterar_usuario, alterar_senha, ativar_recebimentos |

Use a [skill](skills/vitrine-studio/SKILL.md) para edição com controle de revisão. A restauração altera o rascunho. Apagar um arquivo o remove da biblioteca e dos planos. Prefira o painel para operações que exijam senha ou confirmação financeira.
