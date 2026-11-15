# Tema 5.1 — Design of Web Services (1/2)

Resum de `grau_asw05_01.pdf` (39 diapositives), **amb les figures incloses**.

Subtítol de la unitat: *Introduction to Web Services. Resource API with REST:
RESTful Web Services.*

**Índex del tema 5 sencer** (diapositiva 2). Aquesta primera part cobreix els
dos primers punts; la resta va a la part 2/2:

- Introduction to Web Services — **Web Service API styles**
- **Resource API with REST: RESTful Web Services**
- RPC API
- Message API
- Flexible Query API

---

## 1. Què és un web service

**Definició literal** (diapositiva 3):

> *A Web service is a **programmatically available application logic** exposed
> in a **well-defined manner** over **standard Web protocols**.*

I la del **W3C**:

> *Web services provide a standard means of **interoperating** between different
> software applications, running on a variety of **platforms** and/or
> **frameworks**.*

Les tres paraules que compten: **lògica d'aplicació** accessible **per programa**
(no per una persona), exposada de manera **ben definida** i sobre **protocols
web estàndard**.

---

## 2. Web Service API Styles

### Què és un estil d'API (diapositiva 4)

> *Is an **architectural pattern** that governs the interaction patterns between
> clients and services over the web.*

- Defineix **com s'estructuren** les peticions i les respostes.
- Determina **quins protocols i tecnologies** es fan servir.

**Per què importa:** determina com els clients consumeixen el servei; influeix
en **escalabilitat, mantenibilitat i rendiment**; i impacta l'arquitectura, la
velocitat de desenvolupament i la **viabilitat a llarg termini**.

### Els quatre estils (diapositives 5 i 6) — la taula clau

| Patró | Problema que resol | Descripció | Tecnologia |
| --- | --- | --- | --- |
| **RPC API** | Com poden els clients **executar procediments remots** sobre HTTP? | Defineix missatges que **identifiquen el procediment** a executar i inclouen un conjunt fix d'elements que **mapegen directament als paràmetres** d'aquell procediment | **SOAP**, **gRPC** |
| **Message API** | Com poden els clients enviar **ordres, notificacions o informació** a sistemes remots sobre HTTP **evitant l'acoblament directe** als procediments remots? | Defineix missatges que **no deriven de les signatures** de procediments remots. Poden portar informació sobre temes concrets, tasques a executar i esdeveniments | **AMQP**, **MQTT** |
| **Resource API** | Com pot un client **manipular dades** d'un sistema remot, evitar l'acoblament a procediments i **minimitzar la necessitat d'APIs específiques de domini**? | Assigna **una URI** a tots els procediments, instàncies de dades i fitxers. Aprofita **HTTP com a protocol d'aplicació complet** per definir comportaments estàndard | **REST** |
| **Flexible Query API** | Com poden els clients consultar o manipular dades **amb molta flexibilitat** minimitzant l'**over-fetching i l'under-fetching**? | Permet que el client **especifiqui l'estructura de la resposta** definint consultes en un **esquema fortament tipat**. El servidor les resol segons el seu esquema i retorna dades en format estandarditzat | **GraphQL** |

> **Enllaç amb les presentacions de classe:** aquesta taula situa quatre de les
> nou presentacions. **SOAP & WSDL** és l'RPC API; **GraphQL** és el Flexible
> Query API; i el que anomeneu REST a tot arreu és el Resource API. Les paraules
> *over-fetching* i *under-fetching* de la darrera fila són exactament les de la
> presentació de GraphQL.

---

## 3. REST

### Què vol dir el nom (diapositiva 8)

**RE**presentational **S**tate **T**ransfer — *architectural style for designing
networked applications*. Les tres parts del nom, una per una:

- **Representational** — les interaccions entre clients i serveis es fan a
  través de **«representacions»** dels recursos (mai del recurs en si).
- **State** — la representació **codifica l'estat actual** del recurs.
- **Transfer** — les representacions es transfereixen **en els dos sentits**:
  del servidor al client per llegir, i del client al servidor per actualitzar i
  crear.

Dues precisions de la diapositiva:

- **REST normalment vol dir REST sobre HTTP, però no és específic del
  protocol.**
- **«RESTful»** s'usa per referir-se als serveis web implementats segons REST.

### Les restriccions arquitectòniques (diapositives 9 i 10) — 6

| # | Restricció | Contingut |
| --- | --- | --- |
| 1 | **Uniform interface** | Cada recurs té **la seva URI específica**, i es manipulen amb els **quatre mètodes bàsics d'HTTP**: PUT, GET, POST i DELETE |
| 2 | **Client-Server** | — |
| 3 | **Stateless** | Cada petició HTTP passa **en aïllament complet**. El servidor **mai es basa en informació de peticions anteriors** |
| 4 | **Cacheable** | Les respostes **han de poder ser cachejades** per clients i intermediaris |
| 5 | **Layered system** | Un client **no pot saber** si està connectat directament al servidor final o a un intermediari. Es poden inserir proxies, caches, etc. per a rendiment i seguretat |
| 6 | **Code on demand** *(opcional)* | Els servidors poden **estendre o personalitzar temporalment** la funcionalitat del client **transferint codi executable** (p. ex. JavaScript) |

> **El detall que es pregunta:** **«Code on demand» és l'única opcional.** Les
> altres cinc són obligatòries per poder dir que una API és RESTful.

---

## 4. Com es dissenya un RESTful Web Service (diapositiva 11)

Dos passos, i cadascun és **aplicar un patró**:

```
1. Definir l'API del servei        →  aplicar el patró d'estil  RESOURCE API
2. Refinar el tipus d'interacció   →  triar i aplicar patrons
   entre client i servei              CLIENT-SERVICE INTERACTION STYLE
```

### El patró Resource API (diapositiva 12, figura)

```
                 Request Composed Of…
            ┌──────────────────────────────┐
            │ Standardized Server Method   │
            │ (GET, PUT, POST, DELETE)     │
            │            AND               │
 Client ───▶│            URI               │──▶ s'usen per
 Sends      │     AND OPTIONALLY           │    seleccionar
 Request    │ Standardized or Proprietary  │    el Service
            │          Media Type          │
            └──────────────────────────────┘

                Response may include…
            ┌──────────────────────────────┐
 Client ◀───│ Standardized or Proprietary  │◀── Service
 (Returns   │          Media Type          │    Returns
  Results)  │          AND / OR            │    Results
            │ Standardized Status Code     │
            └──────────────────────────────┘
```

**Mètode + URI (+ media type opcional)** seleccionen el servei. La resposta porta
**media type i/o codi d'estat**.

---

## 5. El blueprint de 6 passos (diapositiva 13)

1. **Identificar** els recursos a exposar com a serveis
2. Definir **URIs «boniques»** per adreçar-los
3. **Entendre què vol dir** fer GET, POST, PUT i DELETE a cada recurs
4. **Dissenyar i documentar** les representacions d'entrada i de sortida
5. Fer servir **codis d'estat i capçaleres amb sentit** a les respostes
6. **Documentar l'API** amb una notació estàndard (p. ex. **OpenAPI**)

### Pas 1 · Identificar recursos (diapositiva 14)

> *A resource is **anything that is important enough to be referenced as a thing
> itself**.*

Normalment hi ha **dos nivells d'abstracció**:

| Nivell | Què és | Operacions |
| --- | --- | --- |
| **Collection** | Un recurs que representa **tota una classe o conjunt** d'individus | `listEntries()`, `addEntry()` |
| **Entry** | Un recurs que representa **una instància** dins d'aquella classe | `getEntry()`, `updateEntry()`, `deleteEntry()` |

La idea de fons: *«les operacions es distribueixen entre els recursos (la
col·lecció, cada entrada) i es mapegen a **un conjunt uniforme i petit** d'operacions».*

### Pas 2 · URIs «boniques» (diapositiva 15)

**Només dues URIs base per recurs:**

| Cas | Forma | Exemple |
| --- | --- | --- |
| Col·lecció | **nom en plural** | `/stocks` |
| Entrada | col·lecció + identificador | `/stocks/:stock_id` → `/stocks/IBM` |

I els casos addicionals:

| Cas | Forma |
| --- | --- |
| **Consulta per atributs** | `/dogs?color=red&state=running&location=park` |
| **Versionat** | `/v1/stocks` |
| **Paginació** | `/stocks?limit=25&offset=50` |
| **Resposta que no és un recurs** (calcular, convertir…) | `/convert?from=EUR&to=CNY&amount=100` — **aquí sí, verbs i no noms** |

### Pas 3 · Entendre els mètodes HTTP (diapositives 16-18)

**La matriu** (diapositiva 17). Les mateixes quatre paraules volen dir coses
diferents segons si apunten a la col·lecció o a una entrada:

| | `GET` | `PUT` | `POST` | `DELETE` |
| --- | --- | --- | --- | --- |
| **`/stocks`**<br>*(col·lecció)* | Llistar els membres de la col·lecció | **Substituir la col·lecció sencera** per una altra | **Crear una entrada nova.** L'ID s'assigna automàticament i normalment es retorna | **Esborrar la col·lecció sencera** |
| **`/stocks/IBM`**<br>*(entrada)* | Recuperar una representació del membre, en un media type adequat | **Actualitzar** el membre, **o crear-lo si no existeix** | Tractar el membre **com una col·lecció per dret propi** i crear-hi una entrada | Esborrar el membre |

**Seguretat i idempotència** (diapositiva 18) — això cau segur:

| Propietat | Mètodes | Què vol dir |
| --- | --- | --- |
| **Safe** | `GET` | Només per **recuperar informació**; no ha de canviar l'estat del servidor. Sense efectes secundaris més enllà dels inofensius (logs, cache) |
| **Idempotent** | `PUT`, `DELETE` | **Múltiples peticions idèntiques tenen el mateix efecte que una de sola** |
| També idempotent | `GET` | **Per ser segur, també ha de ser idempotent**, ja que HTTP no té estat |
| **NO necessàriament idempotent** | `POST` | Enviar el mateix POST diverses vegades **pot afectar l'estat o causar efectes addicionals** cada cop |

**El mapatge mental a SQL** (figura de la diapositiva 16):

```
GET  /stock/IBM  →  SELECT * FROM stocks WHERE id='IBM'
POST /stock      →  INSERT INTO stocks        (+ Location: /stock/Nokia)
PUT  /stock/IBM  →  UPDATE stocks WHERE id='IBM'
```

> ⚠️ **Inconsistència a les transparències:** la figura de la diapositiva 16
> etiqueta la resposta al `POST` com a **`301 Location:`**, però `301` és *Moved
> Permanently*. El codi habitual en crear un recurs és **`201 Created`** amb la
> capçalera `Location`, i de fet la diapositiva 21 llista `201 ("Created")` com a
> exemple de resposta correcta. Si et cau, respon **201**.

### Pas 4 · Representacions (diapositives 19-20)

**D'entrada** (*ingoing* — del client al servidor):

| On | Per a què |
| --- | --- |
| **Path parameters** | **Només per a identificadors** de recurs |
| **Query parameters** | Normalment per a peticions `GET` |
| **Body data** | **Només per a `POST` i `PUT`.** Normalment en el mateix format que les respostes |
| **Header parameters** | Típicament, **tokens d'autenticació** |

**De sortida** (*outgoing* — del servidor al client):

- Han de ser **llegibles per humans però orientades a màquina**.
- Han de ser **útils** i exposar dades interessants:
  - Una sola representació ha de contenir **tota la informació necessària** per
    cobrir una necessitat.
  - **Un client no hauria d'haver d'obtenir diverses representacions del mateix
    recurs** per fer una sola operació.
- **Avui, JSON és el format més usat.**

### Pas 5 · Codis d'estat i capçaleres (diapositives 21-24)

**Respostes correctes** (21). Cal assegurar que les peticions es converteixen
bé en respostes, amb: **codi de resposta** (`200 OK`, `201 Created`), **algunes
capçaleres** (`Content-Type: image/png` per a la imatge d'un mapa) i la
**representació**.

I un conjunt de capçaleres per **estalviar temps i ample de banda** al client i
al servidor: el **GET condicional** per a recursos que es demanen sovint i no
canvien, amb `Last-Modified` i `If-Modified-Since`.

**Errors** (22, 24). El client ha de rebre informació clara: **codi de resposta**
(3xx, 4xx, 5xx), **algunes capçaleres** i **un document que descrigui la condició
d'error**.

**Els errors més comuns a la documentació d'una API** (diapositiva 24):

| Codi | Quan |
| --- | --- |
| **400 Bad Request** | Falten paràmetres obligatoris · formats o tipus incorrectes · **inconsistències entre paràmetres**, p. ex. `end_date < start_date` |
| **401 Unauthorized** | **Autenticació absent o incorrecta** (tokens, api-keys…) |
| **403 Forbidden** | **Privilegi no concedit.** Exemple: esborrar el comentari d'algú altre |
| **404 Not Found** | Llegir, actualitzar o esborrar **un individu desconegut**: no hi ha ningú amb aquell id. `GET /tweets/4343` |
| **409 Conflict** | **Violació d'una regla de negoci.** Exemple: intentar votar dues vegades el mateix comentari |

> **La distinció que es pregunta: 401 contra 403.** El **401** és *«no sé qui
> ets»* — l'autenticació falta o és incorrecta. El **403** és *«sé qui ets i no
> tens dret a fer això»*. I el **409** no és un error de la petició: la petició
> és correcta, el que no es pot és **l'estat de negoci** que demana.

### Pas 6 · Documentar amb notació estàndard (diapositiva 25)

**OpenAPI.** És el mateix que ja vam veure a les presentacions de classe: el
contracte llegible per màquina que habilita documentació interactiva, generació
de codi i proves de contracte.

---

## 6. Client-Service Interaction Style patterns

El segon pas del disseny: **refinar el tipus d'interacció**. Quatre patrons
(diapositiva 26).

| Patró | Problema | Descripció |
| --- | --- | --- |
| **Request/Response** | Quina és la manera **més simple** que un servei processi una petició i doni un resultat? | Processar les peticions **quan es reben** i retornar els resultats **per la mateixa connexió** del client |
| **Request/Acknowledge** | Com pot un servei **protegir-se de pics de càrrega** i garantir que les peticions es processen **fins i tot si els sistemes de sota no estan disponibles**? | En rebre una petició, **reenviar-la a un procés en segon pla** i retornar un **acusament de rebuda amb un identificador únic** de la petició |
| **Media Type Negotiation** | Com pot un servei oferir **múltiples representacions del mateix recurs lògic** minimitzant el nombre d'URIs diferents? | Permetre que el client indiqui **preferències de media type a les capçaleres**. Enviar les peticions a serveis capaços de produir el format desitjat |
| **Linked Service** | Un cop processada una petició, com pot el client **descobrir els serveis relacionats** i quedar **aïllat dels canvis d'ubicació i de patrons d'URI**? | **Publicar només les adreces d'uns pocs serveis arrel.** Incloure les adreces dels serveis relacionats **a cada resposta**. El client les parseja per descobrir les URIs següents |

### Request/Response (diapositiva 27)

El cas normal. Client i Service, **una sola connexió**: va la petició, el servei
la processa, i la resposta torna **per aquella mateixa connexió**.

### Request/Acknowledge — dues variants

**Variant Poll** (diapositives 28-29):

```
Client ──Request──▶ Service 1 ──Store and Forward──▶ Queue or Database
Client ◀─Acknowledgment── Service 1
                           Request Processor ──Get Request── Queue
                           Request Processor ──Process Request (ell mateix)
                           Request Processor ──Save──▶ Database
Client ──Poll for Results──▶ Service 2 ──Query for Data──▶ Database
Client ◀────Response──────── Service 2
```

Detalls de la diapositiva 29:

- El servidor pot respondre amb **`202 Accepted`** donant **una URI d'on es podrà
  recuperar la resposta més tard**.
- **El problema del patró: cada quant ha de preguntar el client?** Una resposta a
  `/slow/x` podria **incloure una estimació del temps de finalització** si encara
  no ha acabat.

**Variant Callback — el *webhook*** (diapositiva 30):

```
Client ──Request──▶ Service 1 ──Store and Forward──▶ Queue or Database
Client ◀─Acknowledgment── Service 1
                           Request Processor ──Get Request── Queue
                           Request Processor ──Process Request
                           Request Processor ──Get List of Callback Services
                           Request Processor ──Representation or Callback──▶ Callback Service
                                                      ( webhook )
```

> **La diferència, en una frase:** amb **poll**, el client **torna a preguntar**
> més tard; amb **callback**, és **el servei qui truca el client**. El segon és
> el que anomenem **webhook**.

### Media Type Negotiation — tres maneres (diapositives 31-34)

**1 · Forced Media Type Negotiation** (32)

La URI apunta a un format concret amb **l'extensió**:

```
GET /resource.html
GET /resource.xml
GET /resource.json
```

Tres avisos de la diapositiva:

- ⚠️ **És una pràctica convencional, no un estàndard.**
- Què passa si el recurs **no es pot representar** en el format demanat?
- **Una URI hauria de representar recursos diferents, no formats diferents del
  mateix recurs.**

**2 · Media Type Negotiation** (33)

El client **llista els formats que entén** a la capçalera `Accept`, i el servidor
**tria el més adequat**:

```
GET /resource
Accept: text/html, application/xml, application/json

200 OK
Content-Type: application/json
```

- **No calen missatges addicionals** per negociar.
- Si el servidor **no pot produir cap dels formats demanats**, respon
  **`406 Not Acceptable`**.

**3 · Advanced Media Type Negotiation** (34)

Amb **factors de qualitat**, `Media/Type; q=X`, el client indica el **grau
relatiu de preferència**. **Si `q=0`, aquell contingut no és acceptable.**

```
Accept: text/html, text/*; q=0.1
   → prefereix HTML, però qualsevol altre format de text li val amb prioritat baixa

Accept: application/xhtml+xml; q=0.9, text/html; q=0.5, text/plain; q=0.1
   → prefereix XHTML, després HTML, i text pla com a últim recurs
```

### Linked Service i HATEOAS (diapositives 35-37)

```
Client ──Invoke Service──▶ Web Service 1
Client ◀─Response with Addresses── Web Service 1
Client ──Parse Response (ell mateix)
Client ──Invoke Service──▶ Web Service 2
Client ◀─Response with Addresses── Web Service 2
```

La idea (36): **modelar les relacions entre recursos** —de contenció, de
referència— **amb hiperenllaços dins de les seves representacions**, que es poden
seguir per obtenir més detall.

**HATEOAS** — *Hypertext As The Engine Of Application State*:

> *Les representacions poden contenir **enllaços als possibles estats següents**
> de l'aplicació, **incloent-hi la indicació de com fer la transició** quan se'n
> tria una.*

**Exemple real** (37), una resposta de Twitter:

```json
GET /tweets/391678195147079681
Accept: application/json

200 OK
Content-Type: application/json
{ "created_at": "Sat Oct 19 21:32:13 +0000 2013",
  "id": 391678195147079700,
  "text": "bla, bla, bla",
  "actions": [
    { "action": "Retweet",
      "method": "post",
      "href": "/tweets/391678195147079681/retweets" },
    … ] , … }
```

Fixa't que cada acció porta **el verb (`method`) i la URI (`href`)**: no només
diu *on* es pot anar, sinó **com** s'hi va.

---

## 7. El Richardson Maturity Model (diapositiva 38)

Els quatre nivells de «com de RESTful» és una API:

| Nivell | Nom | Què té |
| --- | --- | --- |
| **0** | **HTTP Tunneling** | **Una sola URI** (un endpoint). Variants: `POST` + càrrega útil (**SOAP**, XML-RPC, POX), o `GET uri?method=nom&par1=val1&par2=val2` |
| **1** | **URI Tunneling** | **Moltes URIs**, **pocs verbs** (`GET`, `POST`). Exemples: Twitter v1.1 (desaprovada), Flickr |
| **2** | **CRUD API / Resource API** | **Moltes URIs** (col·leccions i individus) **i molts verbs** (`GET`, `POST`, `PUT`, `DELETE`) |
| **3** | **Hypermedia API** | **Nivell 2 + HATEOAS** |

> **Com recordar-ho:** el nivell 1 guanya **les URIs**, el nivell 2 guanya **els
> verbs**, i el nivell 3 guanya **els enllaços**. La majoria d'APIs que es diuen
> REST es queden al **nivell 2**.

---

## 8. El que jo em miraria dues vegades

- **Les sis restriccions de REST, i que «code on demand» és l'única opcional.**
- **La matriu de mètodes HTTP sobre col·lecció i sobre entrada** — el mateix verb
  vol dir coses diferents segons on apunti. `PUT` sobre la col·lecció la
  **substitueix sencera**; `DELETE` sobre la col·lecció **l'esborra sencera**.
- **Safe i idempotent**: `GET` és segur i idempotent, `PUT` i `DELETE` són
  idempotents, **`POST` no ho és**.
- **401 contra 403 contra 409.**
- **Poll contra callback (webhook)**, i el `202 Accepted` amb la URI de
  recuperació.
- **El `406`** quan no es pot satisfer l'`Accept`, i **`q=0`** com a «això no
  m'val».
- **Els quatre nivells de Richardson**, i que el nivell 3 és el que afegeix
  HATEOAS.
- **La taula dels quatre estils d'API** amb la seva tecnologia: RPC → SOAP i
  gRPC, Message → AMQP i MQTT, Resource → REST, Flexible Query → GraphQL.

---

## 9. Referències (diapositiva 39)

- Leonard Richardson i Sam Ruby. *RESTful Web Services*. O'Reilly, 2007.
- Robert Daigneau. *Service Design Patterns. Fundamental Design Solutions for
  SOAP/WSDL and RESTful Web Services*. Addison Wesley, 2012. — **És d'on surten
  les figures del Resource API i dels patrons d'interacció.**
- <https://martinfowler.com/articles/richardsonMaturityModel.html>
