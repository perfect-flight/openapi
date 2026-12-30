# Changelog

Todas as mudanças relevantes desta documentação são registradas aqui.

O formato segue o [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). As
versões abaixo correspondem às tags de release (semver) criadas no merge à
`main`; a versão da API (`info.version` do `openapi.yaml`) é mantida fixa em
`1.0.0` conforme a [estratégia de versionamento da Redocly](https://redocly.com/docs-legacy/api-registry/resources/versioning-strategies).

## [Unreleased]

### Added
- `totalFuelingTime` em cada `schedule` das aplicações: tempo total de
  abastecimento, em segundos.
- `GET /product-presets`, `GET /product-presets/{productPresetId}`,
  `POST /product-presets` e `PUT /product-presets/{productPresetId}`: consultam,
  cadastram e atualizam manejos (grupos de produtos com doses).
- `PUT /seasons/{seasonId}` e `PUT /products/{customerProductId}`: atualizam
  safras e produtos. Só os campos enviados são alterados.
- `POST /aerial-companies`, `PUT /aerial-companies/{aerialCompanyId}` e
  `POST /aerial-companies/{aerialCompanyId}/pilots`: cadastram e atualizam
  provedores de serviços e criam pilotos.
- `POST /operational-services` e `PUT /operational-services/{operationalServiceId}`:
  cadastram e atualizam serviços.
- `GET /restriction-fields` e `GET /restriction-fields/{restrictionFieldId}`:
  consultam as áreas de restrição do cliente. O `id` devolvido é o
  `restrictionFieldId` de `preFlightRestrictionField` no `POST /pre-flight`.
  A listagem é paginada (`page`, `pageSize` até 100) e aceita
  `withBoundaries=false` para vir sem as geometrias.
- As áreas de restrição agora documentam `droneWarningDistance`, também em
  `restrictionFields` de `GET /applications` e
  `GET /applications/{applicationId}`.
- O `type` das áreas de restrição agora lista `neighboring_crop`, `airports`
  e `experimental_area`.

### Changed
- `POST /farms`: quando o nível onde a fazenda será criada (a raiz ou a fazenda
  pai em `parentFarmId`) já tem fazendas, só é aceito o `namespace` que elas já
  usam; outro valor responde 400 com o namespace esperado. A primeira fazenda
  do nível aceita qualquer valor. O campo `namespace` agora é descrito como o
  tipo da propriedade, com exemplo `Fazenda`.

### Deprecated
- `scheduleFlight[].totalFuelingTime`: use `totalFuelingTime` do `schedule`.
  Voos novos ou reprocessados retornam `0`.

### Removed
- `POST /pre-flight`: `status` saiu da documentação. Uma ordem de serviço nova
  sempre começa como `waiting_job`, e o campo é ignorado se enviado.

### Fixed
- `POST /pre-flight`: `preFlightTractor` saiu da documentação. O campo não
  existe na API e era ignorado.

## [0.7.0] - 2026-12-10

### Added
- `GET /products` e `POST /products`: a resposta agora documenta
  `stockQuantity` e `minStockQuantity`.
- `GET /applications` e `GET /applications/{applicationId}`: a resposta agora
  documenta `inspectionExpiresAt`, e `inspectionStatus` pode valer `expired`
  quando a inspeção não é feita no prazo.
- `inspectionFlags` agora lista os alertas `restriction_overlap_warning`,
  `restriction_buffer_overlap_warning`, `insufficient_product_stock_warning`
  e `swath_width_out_of_range_warning`.
- A lista de culturas (`crop`) agora inclui `okra`, `cassava`, `tomato`,
  `mg4_forage`, `mg12_forage`, `buffel_forage`, `paiaguas_forage`,
  `massai_forage`, `miyagi_forage` e `brachiaria_ruziziensis`.
- `POST /pre-flight`: `preFlightRestrictionField` agora documenta
  `droneWarningDistance`, a distância de alerta para operações com drone.

### Fixed
- `POST /pre-flight`: `warningDistance` não tem padrão `0`. Se omitido, vale a
  distância cadastrada na área de restrição. Valores negativos são recusados
  com `400`.

## [0.6.1] - 2026-12-10

### Changed
- `POST /pre-flight`: `preFlightField` passa a ser obrigatório e deve ter ao
  menos um talhão. Sem ele, a API responde `400`.
- `POST /pre-flight`: o mapa de colo e a miniatura da ordem de serviço agora
  são gerados automaticamente após a criação, de forma assíncrona.

## [0.6.0] - 2026-12-09

### Added
- `GET /applications/{applicationId}` agora aceita `withBoundaries`. Com
  `false`, a resposta vem sem as geometrias (`boundaries`), como na listagem.

## [0.5.4] - 2026-12-08

### Changed
- `POST /pre-flight`: `boundaries` passa a ser obrigatório em cada item de
  `preFlightField`. Sem ele, a API responde `400`.

## [0.5.3] - 2026-12-08

### Changed
- `POST /pre-flight`: a descrição de `preFlightSeasonId` agora deixa claro que
  é o `id` da safra.

## [0.5.2] - 2026-12-08

### Added
- `POST /products` agora documenta os campos opcionais `stockQuantity` e
  `minStockQuantity`.

### Fixed
- `POST /products` (cadastro de produto do cliente) não aceita mais `alias`
  nem `manufacturerName` no corpo da requisição. Esses dois campos já eram
  sempre substituídos pelos dados do produto do catálogo referenciado em
  `productId`; o valor enviado nunca era usado.

## [0.5.1] - 2026-12-08

### Added
- `POST /pre-flight` agora documenta o campo opcional `hasTrack` (padrão
  `false`).

### Changed
- `POST /pre-flight`: `preFlightSeasonId` passa a ser documentado como
  obrigatório. `status` é opcional e, se omitido, assume `waiting_job`.

## [0.5.0] - 2026-12-03

### Added
- Todas as operações agora documentam a resposta `502`
  (`BadGatewayException`), devolvida quando um serviço do qual a API depende
  está temporariamente indisponível. Isso inclui a validação do token de
  acesso, que antes respondia `401` nesse caso.

## [0.4.0] - 2026-10-14

### Added
- O parâmetro `filter` de `GET /applications` agora também aceita
  `updatedAt`.

## [0.3.0] - 2026-10-02

### Added
- `GET /applications` agora aceita o parâmetro `filter`, com filtros no
  formato `filter[<campo>][<operador>]=<valor>` (ex.:
  `filter[status][in]=active,in_analysis`) sobre `status`,
  `applicationType`, `processedAt`, `createdAt` e `season.crop`.

## [0.2.0] - 2026-09-24

### Added
- `ApplicationDto` (`GET /applications`, `GET /applications/{applicationId}`)
  agora documenta diversos campos já retornados pela API e que faltavam na
  doc, entre eles `processedAt` e `lastReprocessedAt`, os campos de
  inspeção (`inspectionFlags`, `inspectionStatus`, `inspectionReason`,
  `inspectionObservation`, `notChargeable`, `deletedObservation`), `farms`,
  `restrictionFields`, `applicationTrack`, `runway`,
  `applicationOperationalServices`, `speedDataByGroup`, `images` e as
  variações de velocidade planejada/realizada (`plannedAverageSpeed`,
  `flowRangeVariation`, `heightRangeVariation`). Os objetos aninhados
  (`schedules`, `products`, `logs`, `serviceOrder`) também ganharam vários
  campos que a API já retorna e não estavam documentados.
- `VehicleDto` (`GET /vehicles`) agora documenta `idealHeight`,
  `idealSpeed`, `idealSwathWidth`, e os campos de integração com a nuvem do
  fabricante DGPS (`externalVehicleId`, `connector`).
- `VehicleModelDto` agora documenta o campo `type`.
- `FarmDto` (`GET /farms`) agora documenta os campos de hierarquia
  (`hasChildren`, `childrenAmount`, `parentFarmId`, `farmNameHierarchy`).
- `ProductDto`/`ProductCreatedDto` (`product`) e `SuggestedProductDto`
  (`suggested products`) agora documentam `formulation`,
  `toxicityCategory` e `colorBand`; `ProductDto`/`ProductCreatedDto` também
  passam a documentar `serviceType`.
- `AerialCompanyDto` (usado em `pilot` e `vehicle`) agora documenta `state`,
  `city` e `mapaRegistration`.
- `AerialCompanyDto` (`GET /vehicles`), `SeasonDto` (`GET /seasons`,
  `GET /seasons/{seasonId}`), `SeasonCreatedDto` (`POST /seasons`) e
  `ProductCreatedDto` (`POST /products`) agora documentam o campo `customer`
  (novo schema `CustomerDto`), já retornado pela API e ausente da doc
  anterior.
- `ApplicationFieldDto` agora documenta o campo aninhado `applicationTrack`,
  já retornado pela API.
- `FarmDto` agora documenta o campo aninhado `parentFarm`, presente apenas
  em `GET /farms/{farmId}` (ausente da listagem `GET /farms`).
- `SeasonCreatedDto` (resposta de `POST /seasons`) agora documenta
  `deletedAt`.

### Fixed
- `GET /applications` estava documentado como retornando um array de
  aplicações direto; corrigido para o formato real, um objeto
  `{applications, total}`.
- `GET /seasons`, `GET /products`, `GET /pilots` e `GET /vehicles` estavam
  documentados incorretamente (array simples, ou tupla `[itens, total]` no
  caso de `/pilots`); corrigidos para o formato real, um envelope por
  endpoint (`{seasons, total}`, `{products, total}`, `{pilots, total}`,
  `{vehicles, total}`).
- `ProductDto`/`ProductCreatedDto` documentavam um objeto `amount` aninhado;
  corrigido para os campos reais, soltos: `currency` e `cost`.
- `ServiceOrderDto`: 23 campos numéricos de totais estavam documentados como
  sempre presentes (`nullable: false`) mas fora do `required`; corrigido,
  adicionados ao `required`.
- `ApplicationScheduleDto`: mesma correção que `ServiceOrderDto`, para 18
  campos de totais.
- `ApplicationScheduleDto.vehicle` estava documentado como sempre presente
  (`required`); corrigido para opcional, já que é uma relação que pode não
  existir.
- `ApplicationFieldDto.name` estava com `nullable: false` mas fora do
  `required`; corrigido.
- `ApplicationTrackDto.updatedAt` estava documentado como opcional;
  corrigido para sempre presente (`required`).
- A descrição de `layers` (`ApplicationDto.layers`) estava copiada de
  `flowRateDataByGroup` ("flow rate data of application"); corrigida.
- `CreatePreFlightDto.slug`: descrição atualizada para refletir o
  comportamento real da API — o campo continua opcional, e quando omitido
  (ou vazio) a API gera um default no formato `OS-{timestamp}`. A descrição
  agora também aponta onde obter um slug válido pré-existente
  (`GET /applications/{applicationId}.serviceOrder.slug`).
- O `type` de cada item de `layers` (`ApplicationDto.layers`) estava
  documentado com um conjunto de valores e uma convenção de nomenclatura
  (`AppliedOverlap`) diferentes dos realmente usados pela API
  (`APPLIED_OVERLAP`), e faltavam vários valores possíveis; corrigido para
  os 27 valores reais. `layers` também ganhou os campos `length`,
  `createdAt` e `updatedAt`, que já eram retornados.
- A resposta de `POST /fields` estava documentada com um `farmId` plano;
  corrigida para o formato real: `farm` aninhado, contendo apenas
  `{id, name}`.
- `PreFlightCreatedDto.slug` estava documentado como podendo vir ausente —
  a API corrigiu o bug que fazia a resposta de sucesso sempre vir vazia, e
  o campo agora é documentado como sempre presente.
- `CreateProductDto.productId` estava documentado como opcional; corrigido
  para obrigatório, confirmado como regra de negócio (todo produto de
  cliente precisa estar vinculado a um produto do catálogo).

## [0.1.0] - 2026-08-26

### Added
- `GET /applications` agora documenta os parâmetros `order` (direção de
  ordenação por `createdAt`, default `asc`) e `withBoundaries` (default
  `true`; quando `false`, omite o campo `boundaries` de cada item de
  `fields`, deixando listagens grandes mais leves).

### Fixed
- `ApplicationFieldDto.boundaries` estava documentado como sempre presente;
  corrigido para opcional, já que `GET /applications` pode omiti-lo
  (`withBoundaries=false`).

## [0.0.9] - 2026-08-05

### Added
- Documentada a compressão automática de resposta (gzip/Brotli): basta o
  cliente enviar `Accept-Encoding`, o que a maioria dos clientes HTTP já faz
  por padrão.

### Fixed
- `FieldDto.boundaries` estava documentado como sempre presente; corrigido
  para opcional, já que `GET /fields` pode omiti-lo (`withBoundaries=false`).
  A descrição de `boundaries` em `FieldDto` e `FarmDto` agora deixa explícito
  esse comportamento.

## [0.0.8] - 2026-08-05

### Added
- `GET /fields` e `GET /farms` agora documentam o parâmetro `withBoundaries`
  (default `true`): quando `false`, omite/deixa de agregar o campo
  `boundaries` de cada item, deixando listagens grandes mais leves.

## [0.0.7] - 2026-08-04

### Added
- `FieldDto` agora documenta o objeto `farm` (`id` e `name` da fazenda do
  talhão), já retornado por `GET /fields/{fieldId}`, `GET /fields` e
  `GET /farms/{farmId}/fields`.
- `GET /fields/{fieldId}` agora documenta o parâmetro `withDeleted`, já
  aceito pela API.

### Fixed
- `GET /fields` e `GET /farms/{farmId}/fields` estavam documentados com
  `withDeleted`, `page` e `pageSize`, mas a API ignorava os três parâmetros;
  agora funcionam.

## [0.0.6] - 2026-08-04

### Fixed
- Enum `serviceType` de produto (`GET /suggested-products`) estava sem o valor
  `biological_application`, já presente na API.

## [0.0.5] - 2026-08-03

### Fixed
- Busca de veículos (`GET /vehicles`) corrigida e agora aceita filtros por
  `name`, `type` e `serialNumber`.

## [0.0.2] - 2026-06-26

### Added
- Guia de autenticação: passo a passo para gerar o token de acesso (OAuth2
  _client credentials_), uso de escopos, ciclo de vida do token e rotação de
  credenciais — com diagrama de sequência do fluxo.

## [0.0.1] - 2026-06-26

### Changed
- Todas as operações agora têm `operationId` e todas as tags têm descrição.
- `info` passou a declarar `license`.

### Fixed
- Exemplo de data inválido em `finishedIn` (`2024-06-31`, dia inexistente).
- Schema de `bbox` (`LayersDto`) corrigido para `array` de `number`.
- URL de contato da API.
