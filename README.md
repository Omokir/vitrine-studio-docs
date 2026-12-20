# Vitrine Studio para agentes de IA

Conecte um assistente à sua vitrine para preparar textos, organizar planos e consultar resultados. Este repositório contém apenas documentação e instruções públicas.

**[Prompt para copiar](PROMPT.md) · [Skill](skills/vitrine-studio/SKILL.md) · [MCP](MCP.md) · [API HTTP](API.md) · [Referência atual do servidor](https://elitepolartelinha.com/desenvolvedores)**

## Primeira conexão

1. Abra [Conta → Agentes de IA](https://elitepolartelinha.com/painel?tela=conta&secao=agentes). Crie uma chave com validade curta e apenas as permissões necessárias. Para listar vitrines, selecione **Vitrines**. Essa permissão também permite editar e publicar.
2. Guarde a chave quando ela aparecer. Configure-a no gerenciador de segredos do cliente como `VITRINE_API_KEY`. Não cole o valor em conversas, repositórios, URLs ou capturas de tela.
3. Use **Copiar prompt** no painel ou copie o bloco em [PROMPT.md](PROMPT.md). Cole no assistente. Se ele não tiver acesso à internet, anexe os arquivos Markdown deste repositório.
4. Confira o nome e o link das vitrines retornadas. Escolha uma e peça, por exemplo: “Sugira uma bio de até 100 caracteres. Mostre a proposta antes de salvar.”

Se o aplicativo aceitar skills, importe a pasta [skills/vitrine-studio](skills/vitrine-studio) com o arquivo SKILL.md. Em outros aplicativos, use esse arquivo como instruções de projeto. A skill orienta o agente; a conexão e a chave são configuradas separadamente.

## Acesso e revogação

Use uma chave por integração. **Relatórios** permite consultar desempenho e avisos. **Financeiro** consulta saldo e saques. **Conta** e **Saque** são sensíveis; deixe-os desmarcados para editar uma vitrine. Para interromper o acesso, revogue a chave no painel. Se ela aparecer em uma conversa ou arquivo público, revogue-a imediatamente e gere outra.
