# API HTTP v1

Base: `https://elitepolartelinha.com/api/v1`. Use HTTPS, `Authorization: Bearer <segredo>` e, em envios JSON, `Content-Type: application/json`. Guarde o segredo no servidor ou no cliente de IA confiável. Não o inclua em JavaScript público.

## Ler e escolher uma vitrine

```sh
curl -sS https://elitepolartelinha.com/api/v1/vitrines \
  -H "Authorization: Bearer $VITRINE_API_KEY"
```

A resposta contém `storefronts`. Exemplo parcial fictício:

```json
{"storefronts":[{"slug":"loja-original","publicSlug":"nova-loja","name":"Minha loja","role":"owner","published":true}]}
```

O endereço é /p/nova-loja. Use o **slug interno** loja-original no cabeçalho. Sem o cabeçalho, as rotas de edição usam a vitrine principal.

```sh
curl -sS https://elitepolartelinha.com/api/v1/draft \
  -H "Authorization: Bearer $VITRINE_API_KEY" \
  -H "X-Studio-Storefront: loja-original"
```

## Editar e publicar

1. Guarde o JSON completo de GET /draft. Altere apenas os campos desejados em `page`, por exemplo `page.bio`. Preserve `slug`, `revision` e o restante da página.
2. Envie o objeto atualizado em POST /draft, com os mesmos cabeçalhos e Content-Type JSON. O retorno contém a nova revisão. Leia novamente para conferir.
3. Se o dono autorizar a publicação, envie o objeto completo conferido em POST /publish. Isso coloca **todo o rascunho** no ar. Para trocar o endereço, use Editar link no painel do dono.

## Rotas por permissão

Caminhos relativos à base. A [tabela do servidor](https://elitepolartelinha.com/desenvolvedores#api) acompanha a versão publicada.

| Permissão | Método | Caminhos |
|---|---|---|
| vitrines | GET | /vitrines, /draft, /history, /delivery, /preview-access, /equipe |
| vitrines | POST | /vitrines, /draft, /publish, /history/restore, /draft/discard, /preview |
| vitrines | POST | /media, /video, /delivery/start, /delivery/chunk, /delivery/finish, /delivery/delete |
| vitrines | POST | /equipe/convidar, /equipe/remover, /equipe/responder, /equipe/sair |
| relatorios | GET | /performance, /notifications |
| relatorios | POST | /notifications/read |
| financeiro | GET | /finance |
| saque | POST | /finance/withdraw |
| conta | GET | /account, /account/sessions |
| conta | POST | /finance/activation, /account/email, /account/password, /account/phone, /account/username, /account/personal, /account/preferences, /account/avatar, /account/sessions/revoke |
| conta | POST | /account/2fa/setup, /account/2fa/enable, /account/2fa/disable, /account/2fa/recovery |

- Criar: POST /vitrines com `{"slug":"minha-loja","name":"Minha loja"}`. Use 3 a 40 letras minúsculas, números ou hífens, com letra ou número nas extremidades.
- Relatório: GET /performance?days=7&vitrine=loja-original. Use `days` igual a 1, 2, 7 ou 30, ou `period=yesterday`, ou `start=AAAA-MM-DD&end=AAAA-MM-DD`. O filtro `vitrine=*` agrega as vitrines do titular.
- Arquivos: [exemplos de upload](https://elitepolartelinha.com/desenvolvedores#arquivos). Inicie com nome, tamanho em bytes e MIME em `name`, `size`, `type`. Envie partes binárias com `id` e `offset`, finalize com `{"id":"ID"}` e consulte /delivery até o estado ready. Não associe arquivos com falha.

## Planos e VIP

Em `page.plans`, preserve a lista completa. Cada plano usa `id` estável, `name`, `cents` inteiro (2490 representa R$ 24,90), `duration` como texto de "1" a "120" meses ou "lifetime", `benefits` e `visible`. Categorias: subscriptions, promotions, super.

- `planType: "deliverable"`: IDs de arquivos em `deliverables`.
- `planType: "fee"`: IDs de planos vendidos à parte em `vipPlans`. Mantenha os destinos ocultos com `visible: false`. O passe não entrega arquivos. Para publicar uma taxa visível, escolha ao menos um destino. Preço mínimo de R$ 1,00 para o passe e produtos exclusivos.
- VIPs encadeados exigem os passes anteriores ativos. Evite ciclos e vendas adicionais nos planos do catálogo. Arquivos comprados separadamente mantêm o prazo contratado.

## Falhas

Erros HTTP normalmente trazem `{"error":"mensagem"}`. 400: valide os campos. 401: verifique a credencial. 403: revise a permissão. 404: confira a vitrine e o acesso. 409: leia a mensagem; em conflito de revisão, recarregue, compare e reaplique apenas o necessário. 429: aguarde; limite de 120 requisições por minuto por chave. Em falhas de rede ou 5xx, consulte o estado antes de repetir ações.
