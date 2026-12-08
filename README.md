# mercatus-platform

Definições da plataforma do Mercatus que valem para qualquer ambiente: o realm do
provedor de identidade, o catálogo de tópicos Kafka e os databases dos serviços. Não
contém ferramentas de execução (Compose, scripts de ambiente, segredos de
desenvolvimento): cada ambiente aplica estes arquivos com a sua própria ferramenta e
fornece os valores das variáveis.

```text
keycloak/mercatus-realm.json   realm "mercatus": papéis, clientes, audiences
kafka/topics.txt               tópicos: nome e número de partições
postgres/create-databases.sql  um database por serviço e o do Keycloak
```

## O que cada serviço precisa

| Serviço | Database | Kafka | Cliente no realm |
|---|---|---|---|
| `catalog-service` | `catalog` | — | — (só valida tokens) |
| `customer-service` | `customer` | — | `customer-service` (Admin API do Keycloak) |
| `inventory-service` | `inventory` | consome `inventory.commands.v1`, publica `inventory.events.v1` e `inventory.commands.v1-dlt` | — |
| `order-service` | `order` | publica `inventory.commands.v1` e `inventory.events.v1-dlt`, consome `inventory.events.v1` | `order-service` (chama Catalog e Customer) |
| `api-gateway` | — | — | — (só valida tokens) |

Todos validam JWT emitidos pelo realm `mercatus` e exigem o próprio nome no claim
`aud`. As tabelas de cada database são criadas pelo Flyway do próprio serviço.

## PostgreSQL

`postgres/create-databases.sql` cria `catalog`, `customer`, `inventory`, `"order"` (aspas
porque `order` é palavra reservada) e `keycloak`. Nenhum serviço lê o database de outro.

## Kafka

`kafka/topics.txt` tem uma linha por tópico: `<nome> <partições>`. O fator de
replicação é do ambiente. A criação automática de tópicos deve ficar desligada, para que
só os tópicos declarados existam.

Cada tópico consumido tem um tópico `<nome>-dlt` (*dead letter topic*), com o **mesmo
número de partições**: o consumidor publica ali, na mesma partição e com a mesma chave e
valor, a mensagem que não conseguiu processar, com o erro e a origem (tópico, partição,
offset) nos headers `kafka_dlt-*`.

| Tópico | Partições | Chave | Conteúdo |
|---|---|---|---|
| `inventory.commands.v1` | 1 | `orderId` | comandos do Order para o Inventory (`ReserveInventory`, `ReleaseReservation`) |
| `inventory.events.v1` | 1 | `orderId` | eventos do Inventory (`InventoryReserved`, `InventoryReservationFailed`, `ReservationReleased`, `ReservationExpired`) |
| `inventory.commands.v1-dlt` | 1 | `orderId` | comandos que o Inventory não conseguiu processar |
| `inventory.events.v1-dlt` | 1 | `orderId` | eventos que o Order não conseguiu processar |

## Keycloak: realm `mercatus`

`keycloak/mercatus-realm.json` é importado pelo Keycloak (`--import-realm`) e não tem
usuários nem segredos. O Keycloak substitui estas variáveis pelo valor do ambiente:

| Variável | Uso |
|---|---|
| `ORDER_SERVICE_CLIENT_SECRET` | secret do cliente `order-service` |
| `CUSTOMER_SERVICE_CLIENT_SECRET` | secret do cliente `customer-service` |
| `MERCATUS_WEB_REDIRECT_URI` | único endereço de retorno (e de pós-logout) aceito pelo cliente `mercatus-web` |
| `MERCATUS_WEB_ORIGIN` | origem liberada para CORS no cliente `mercatus-web` |

A importação só acontece quando o realm ainda não existe; para aplicar uma mudança do
arquivo, o realm precisa ser recriado (o que apaga os usuários).

| Item | Valor |
|---|---|
| Papéis de realm | `CUSTOMER`, `OPERATOR`, `ADMIN` (composto: inclui `OPERATOR`), `SERVICE` |
| Papel padrão (`default-roles-mercatus`) | `CUSTOMER`, mais `view-profile` e `manage-account` do cliente `account` (página "minha conta") e os papéis internos `offline_access` e `uma_authorization` do Keycloak |
| Cadastro | autocadastro na página de login, só com e-mail e senha |
| Login | pelo e-mail (*email as username*: o Keycloak guarda o e-mail também como `username`); e-mail único no realm |
| Perfil de usuário | só `username` e `email` (o nome do cliente é guardado pelo Customer) |
| Validade do access token | 5 minutos |
| Cliente `mercatus-web` | público, para o login de usuários: só Authorization Code com PKCE `S256` obrigatório, sem *direct access grants* (password grant) nem fluxo implícito |
| Cliente `order-service` | confidencial, só *service accounts* (client credentials), papel `SERVICE` |
| Cliente `customer-service` | confidencial, só *service accounts*, com o papel `manage-users` do cliente `realm-management` (bloquear e liberar login pela Admin API) |

### Papéis

Os papéis chegam no token em `realm_access.roles`. Como `ADMIN` é composto, o token do
administrador traz `ADMIN` e `OPERATOR`. Todo usuário novo recebe o papel padrão e, com
ele, `CUSTOMER`, nunca um papel de operador. `OPERATOR` e `ADMIN` são dados por um
administrador (no console: *Users* → usuário → *Role mapping* → *Assign role*); numa conta
de funcionário, tira-se também `default-roles-mercatus`, para que ela não tenha
`CUSTOMER`. O papel vale a partir do próximo token emitido.

### Audiences e scopes

Cada token diz para quem foi emitido no claim `aud`, e cada serviço aceita só tokens que
tragam o próprio nome. As audiences vêm de mappers no próprio cliente:

| Cliente | `aud` | Pode chamar |
|---|---|---|
| `mercatus-web` | `api-gateway`, `catalog-service`, `customer-service`, `inventory-service`, `order-service` | a API pelo gateway ou cada serviço direto |
| `order-service` | `catalog-service`, `customer-service` | só Catalog e Customer |
| `customer-service` | `realm-management` (vem do papel `manage-users`) | só a Admin API do Keycloak |

Os clientes recebem só os client scopes que usam: `basic` (`sub`), `roles`
(`realm_access`) e, no `mercatus-web`, `email`. Nenhum scope opcional. Por isso os tokens
não trazem `preferred_username`, `acr` nem dados de perfil.

### Token de usuário (Authorization Code + PKCE)

O app nunca recebe a senha: ele manda o usuário à página de login do Keycloak e recebe
de volta, no endereço de retorno, um código de uso único, que troca pelo token. O PKCE
protege essa troca: o app gera um segredo aleatório (`code_verifier`), envia na URL de
login só o resumo dele (`code_challenge = base64url(sha256(code_verifier))`) e apresenta
o segredo original na troca; quem interceptar o código não consegue trocá-lo.

Com `ISSUER` = `<url do Keycloak>/realms/mercatus` e `REDIRECT` = o valor de
`MERCATUS_WEB_REDIRECT_URI`:

1. Gere o par PKCE:

   ```bash
   VERIFIER=$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=\n')
   CHALLENGE=$(printf '%s' "$VERIFIER" | openssl dgst -sha256 -binary | openssl base64 | tr '+/' '-_' | tr -d '=\n')
   ```

2. Abra no navegador a URL de login (ou de cadastro: troque `/auth` por
   `/registrations`):

   ```bash
   echo "$ISSUER/protocol/openid-connect/auth?client_id=mercatus-web&response_type=code&scope=openid&redirect_uri=$(printf '%s' "$REDIRECT" | jq -sRr @uri)&code_challenge_method=S256&code_challenge=$CHALLENGE&state=manual&prompt=login"
   ```

3. Depois do login, o navegador vai para o endereço de retorno com `code` na URL
   (`...?state=...&code=...`); troque-o pelo token em até um minuto:

   ```bash
   curl -s "$ISSUER/protocol/openid-connect/token" \
     -d grant_type=authorization_code -d client_id=mercatus-web \
     -d redirect_uri="$REDIRECT" -d code_verifier="$VERIFIER" -d code=<code>
   ```

O código vale uma única vez; repetir a troca, usar outro `code_verifier` ou outro
`redirect_uri` devolve `400 invalid_grant`. O `prompt=login` força a página de login
mesmo com uma sessão aberta.

### Token de serviço (client credentials)

```bash
curl -s "$ISSUER/protocol/openid-connect/token" \
  -d grant_type=client_credentials -d client_id=order-service \
  -d client_secret="$ORDER_SERVICE_CLIENT_SECRET"
```

O campo `access_token` da resposta vai no header `Authorization: Bearer <token>`.

## Limites atuais

- Ainda não há ambiente além do local: estes arquivos são aplicados hoje só pelo
  ambiente de desenvolvimento. Credencial de database por serviço, segredos em cofre,
  replicação dos tópicos e TLS no Keycloak ficam para quando houver deploy.
- Mudanças no realm exigem recriá-lo (a importação não atualiza um realm existente).
