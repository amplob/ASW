# Tema 5 — Conceptes clau

Extracció dels dos resums del tema 5 (*Design of Web Services*), **organitzada
per conceptes i no per ordre de transparències**. Sense referències a figures ni
a números de diapositiva: només el que s'ha de saber.

---

## 1. Què és un web service

**Lògica d'aplicació disponible per programa**, exposada **de manera ben
definida** sobre **protocols web estàndard**.

La definició del W3C hi afegeix el motiu: proporcionar **un mitjà estàndard
d'interoperar** entre aplicacions diferents que corren sobre **plataformes i
frameworks diferents**.

Les tres idees: accés **per programa** (no per una persona), interfície **ben
definida**, i **protocols estàndard**.

---

## 2. Estil d'API

Un **patró arquitectònic** que governa com interactuen clients i serveis sobre
el web. Defineix **com s'estructuren peticions i respostes** i **quins protocols
i tecnologies** s'utilitzen.

Importa perquè determina com es consumeix el servei i condiciona
**escalabilitat, mantenibilitat i rendiment**, i a la llarga l'arquitectura i la
viabilitat del producte.

### Els quatre estils

| Estil | Problema que resol | Mecanisme | Tecnologia |
| --- | --- | --- | --- |
| **RPC API** | Executar **procediments remots** sobre HTTP | Missatges que **identifiquen el procediment** i porten **un conjunt fix d'elements que mapegen als seus paràmetres** | SOAP, gRPC |
| **Message API** | Enviar **ordres, notificacions o informació** **evitant l'acoblament als procediments remots** | Missatges **que no deriven de cap signatura**; porten **temes, tasques i esdeveniments** | AMQP, MQTT |
| **Resource API** | **Manipular dades** remotes evitant l'acoblament a procediments i **minimitzant les APIs específiques de domini** | **Una URI per a cada cosa** i **HTTP com a protocol d'aplicació complet** | REST |
| **Flexible Query API** | Consultar o manipular dades **amb molta flexibilitat**, minimitzant **over-fetching i under-fetching** | El client **especifica l'estructura de la resposta** amb consultes sobre **un esquema fortament tipat** | GraphQL |

---

## 3. El concepte que unifica el tema: què selecciona el servei

Els tres primers estils es descriuen amb **la mateixa estructura**: un missatge
de petició amb un contingut, alguna cosa d'aquell contingut **selecciona** el
servei, i torna un missatge de resposta. L'única cosa que canvia és **què
selecciona**:

| Estil | Què porta la petició | Què selecciona el servei |
| --- | --- | --- |
| **Resource API** | **Mètode HTTP** *i* **URI** *i, opcionalment,* **media type** | **El mètode i la URI** |
| **RPC API** | **Nom del procediment** *i* **arguments** | **El nom del procediment** |
| **Message API** | **Identificador de topic, tasca o esdeveniment** *i* **contingut estructurat** | **El contingut del missatge** |

Dues conseqüències que es pregunten:

- En **Message API** el client **no queda acoblat a cap signatura**: es pot
  canviar el procediment de sota sense tocar el client. A més, **un sol servei
  encamina cap a molts procediments**, segons el que porti el missatge. En
  **RPC**, en canvi, el nom apunta **directament** a un procediment.
- La resposta del **Resource API** pot portar **media type i/o codi d'estat**.
  La de l'**RPC** porta **els resultats del procediment**. La del **Message
  API**, **contingut estandarditzat o propietari**.

---

## 4. REST

### El nom

**RE**presentational **S**tate **T**ransfer:

- **Representational** — les interaccions es fan amb **representacions** del
  recurs, mai amb el recurs mateix.
- **State** — la representació **codifica l'estat actual** del recurs.
- **Transfer** — les representacions viatgen **en els dos sentits**: a llegir i
  a crear o actualitzar.

REST **normalment vol dir REST sobre HTTP, però no és específic del protocol**.
Un servei implementat segons REST es diu **RESTful**.

### Les sis restriccions arquitectòniques

| Restricció | Contingut |
| --- | --- |
| **Uniform interface** | Cada recurs té **la seva URI**, i es manipula amb **els quatre mètodes bàsics**: PUT, GET, POST, DELETE |
| **Client-Server** | Separació de rols |
| **Stateless** | Cada petició passa **en aïllament complet**; el servidor **mai es basa en peticions anteriors** |
| **Cacheable** | Les respostes **han de poder cachejar-se** per clients i intermediaris |
| **Layered system** | El client **no pot saber** si parla amb el servidor final o amb un intermediari; es poden inserir proxies i caches |
| **Code on demand** *(opcional)* | El servidor pot **estendre temporalment** el client **enviant-li codi executable** |

**Només «code on demand» és opcional.** Les altres cinc són obligatòries.

### Recursos: els dos nivells d'abstracció

Un recurs és **qualsevol cosa prou important per ser referenciada com a cosa en
si mateixa**.

| Nivell | Què és | Operacions |
| --- | --- | --- |
| **Collection** | Representa **tota una classe o conjunt** d'individus | `listEntries()`, `addEntry()` |
| **Entry** | Representa **un individu** dins d'aquella classe | `getEntry()`, `updateEntry()`, `deleteEntry()` |

Les operacions **es distribueixen entre els recursos** i **es mapegen a un
conjunt uniforme i petit**.

### URIs

**Dues URIs base per recurs**: la col·lecció en **plural** (`/stocks`) i
l'individu amb el seu identificador (`/stocks/:id`).

| Cas | Forma |
| --- | --- |
| Consulta per atributs | `/dogs?color=red&state=running` |
| Versionat | `/v1/stocks` |
| Paginació | `/stocks?limit=25&offset=50` |
| Resposta que **no és un recurs** (calcular, convertir) | `/convert?from=EUR&to=CNY` — **aquí sí que s'usen verbs** |

### Els mètodes, segons on apuntin

El mateix verb vol dir **coses diferents** sobre la col·lecció i sobre
l'individu:

| | Sobre la **col·lecció** | Sobre l'**individu** |
| --- | --- | --- |
| **GET** | Llistar-ne els membres | Recuperar-ne una representació |
| **PUT** | **Substituir la col·lecció sencera** | Actualitzar-lo, **o crear-lo si no existeix** |
| **POST** | **Crear-hi una entrada nova**; l'ID s'assigna automàticament i es retorna | Tractar-lo **com una col·lecció per dret propi** i crear-hi una entrada |
| **DELETE** | **Esborrar la col·lecció sencera** | Esborrar-lo |

### Safe i idempotent

| Propietat | Qui | Significat |
| --- | --- | --- |
| **Safe** | **GET** | Només **recupera informació**; no canvia l'estat del servidor. Sense efectes secundaris més enllà dels inofensius, com logs o cache |
| **Idempotent** | **PUT**, **DELETE** | **N peticions idèntiques tenen el mateix efecte que una de sola** |
| També idempotent | **GET** | Per ser segur **també ha de ser idempotent**, perquè HTTP no té estat |
| **No idempotent** | **POST** | Repetir-lo **pot tornar a afectar l'estat** o causar més efectes |

### Representacions

**D'entrada**, del client al servidor:

| On | Per a què |
| --- | --- |
| **Path parameters** | **Només identificadors** de recurs |
| **Query parameters** | Normalment per a GET |
| **Body** | **Només per a POST i PUT**; mateix format que les respostes |
| **Headers** | Típicament **tokens d'autenticació** |

**De sortida**, del servidor al client:

- **Llegibles per humans però orientades a màquina**.
- **Una sola representació ha de portar tot el necessari** per cobrir una
  necessitat: **el client no hauria d'haver de demanar diverses representacions
  del mateix recurs** per fer una sola operació.
- **JSON** és el format més usat avui.

### Codis d'estat i capçaleres

**Correctes:** codi (`200 OK`, `201 Created`), capçaleres rellevants
(`Content-Type`) i la representació.

**GET condicional:** per a recursos que es demanen sovint i canvien poc,
`Last-Modified` i `If-Modified-Since` **estalvien temps i ample de banda** a
client i servidor.

**Errors:** codi, capçaleres i **un document que descrigui la condició d'error**.

| Codi | Quan |
| --- | --- |
| **400 Bad Request** | Falten paràmetres, formats o tipus incorrectes, **inconsistències entre paràmetres** |
| **401 Unauthorized** | **Autenticació absent o incorrecta** |
| **403 Forbidden** | **Privilegi no concedit** sobre una acció |
| **404 Not Found** | **L'individu no existeix** |
| **409 Conflict** | **Violació d'una regla de negoci** |

Les distincions que es pregunten: **401** és *«no sé qui ets»*; **403** és *«sé
qui ets i no pots»*; **409** no és un error de la petició, que és correcta, sinó
**de l'estat de negoci** que demana.

*(Avís: les transparències són inconsistents en un punt — en crear un recurs amb
POST hi apareix tant `301` com `201`. La resposta correcta és **`201 Created`**,
amb la capçalera `Location`.)*

### Richardson Maturity Model

| Nivell | Nom | Què té |
| --- | --- | --- |
| **0** | **HTTP Tunneling** | **Una sola URI**. És on viuen SOAP, XML-RPC i POX |
| **1** | **URI Tunneling** | **Moltes URIs**, **pocs verbs** |
| **2** | **CRUD API / Resource API** | **Moltes URIs i molts verbs** |
| **3** | **Hypermedia API** | **Nivell 2 + HATEOAS** |

Regla mnemotècnica: el **nivell 1 guanya les URIs**, el **2 guanya els verbs**,
el **3 guanya els enllaços**. La majoria d'APIs que es diuen REST es queden al
**nivell 2**.

### Com es dissenya un RESTful Web Service

Dos passos, i cadascun és aplicar un patró: **definir l'API** aplicant el patró
**Resource API**, i **refinar la interacció** triant **patrons de Client-Service
Interaction Style**.

El desenvolupament és un **blueprint de sis passos**: identificar recursos,
definir URIs, entendre què volen dir els quatre mètodes sobre cada recurs,
dissenyar i documentar les representacions d'entrada i sortida, fer servir codis
d'estat i capçaleres amb sentit, i **documentar l'API amb una notació estàndard**
com **OpenAPI**.

---

## 5. RPC

### El roadmap de disseny

1. **Identificar els serveis i les seves operacions**
2. **Definir el tipus d'interacció** entre client i servei
3. **Aplicar el patró DTO** en definir els paràmetres de les operacions
4. **Descriure els contractes** del servei

És el paral·lel del blueprint del REST, **amb l'eix girat**: allà es comença
identificant **recursos**, aquí **operacions**.

### Els quatre tipus de servei

| Tipus | Què encapsula |
| --- | --- |
| **Application services** | **Tecnologia i lògica d'aplicació** — utilitats i *wrappers* |
| **Entity-centric services** | **Entitats de negoci** |
| **Task-centric services** | Lògica **d'una tasca o procés de negoci concret** |
| **Orchestration services** | **La coordinació d'altres serveis** |

Els serveis es deriven **estudiant-ne les fonts**: models de procés de negoci,
models conceptuals i altres.

### Els quatre principis de disseny orientat a serveis

- Definir **un contracte de servei**
- **Granularitat pensada per a la reutilització**
- **Baix acoblament**
- **Serveis sense estat**

### El patró DTO

| | |
| --- | --- |
| **Context** | Els sistemes han de **comunicar dades als serveis de manera eficient** |
| **Problema** | Per **minimitzar el nombre de crides**, **cada crida ha de portar més informació** als paràmetres i al retorn |
| **Solució** | Definir **un grup de dades nou** que contingui **tot** el que s'ha de passar com a paràmetre o resultat: un **Data Transfer Object** |

La idea de fons: **una crida remota és cara**, així que val més una crida que
porta molt que moltes que porten poc. Els DTO **es componen**: un DTO pot ser un
conjunt d'un altre DTO.

### El contracte de servei

S'han de proporcionar **contractes formals** que descriguin els serveis i
defineixin **els termes de l'intercanvi d'informació**. Un contracte defineix:

| Element | Contingut |
| --- | --- |
| **Service endpoint** | El **punt de contacte**, amb la **localització física** del servei |
| **Service operations** | Les operacions ofertes |
| **Input i output message** | Els missatges d'entrada i sortida **de cada operació** |
| **Rules and characteristics** | Regles i característiques del servei i les operacions |

En els serveis **SOAP** el contracte es descriu amb **WSDL**. L'equivalent per a
REST és **OpenAPI**, i per a gRPC un fitxer **`.proto`**.

---

## 6. Patrons d'interacció client-servei

Són **transversals**: apareixen tant al disseny REST com al disseny RPC.

### Request/Response

Processar les peticions **quan es reben** i retornar el resultat **per la mateixa
connexió del client**. És el cas simple, i té **dos problemes** que cal saber
anomenar:

| Problema | Contingut |
| --- | --- |
| **High temporal coupling** | Les peticions **s'han de processar tan bon punt arriben**, amb els problemes de **càrrega, disponibilitat i escalabilitat** que comporta |
| **Client-side blocking** | **Per defecte el client es bloqueja** esperant la resposta |

Aquests dos problemes són, exactament, **la justificació del
Request/Acknowledge**.

### Request/Acknowledge

Protegeix el sistema de **pics de càrrega** i garanteix que les peticions es
processen **encara que els sistemes de sota no estiguin disponibles**. En rebre
una petició, **es reenvia a un procés en segon pla** i es retorna **un acusament
amb un identificador únic**.

**Dues variants:**

| Variant | Com es recull el resultat |
| --- | --- |
| **Poll** | **El client torna a preguntar** més tard |
| **Callback** *(webhook)* | **El servei truca el client**: el processador obté **la llista de serveis de callback** i hi envia la representació o el missatge |

El problema propi de la variant **poll** és **cada quant ha de preguntar el
client**; una resposta pot **incloure una estimació del temps que falta**.

**Com es materialitza el mateix patró en cada estil** — això és el que més es
pregunta:

| | **En REST** | **En RPC** |
| --- | --- | --- |
| Què torna la petició inicial | **`202 Accepted`** i **una URI** d'on recollir el resultat | **Un DTO d'acusament** amb un identificador |
| Com es recull el resultat | **`GET`** a aquella URI | **Una segona operació** que rep l'identificador |

El patró és el mateix; el que canvia és que **en RPC tot s'ha d'expressar com a
operacions**, perquè no hi ha ni URIs ni verbs.

### Media Type Negotiation

Oferir **diverses representacions del mateix recurs lògic** minimitzant el
nombre d'URIs. **Tres maneres:**

| Manera | Com funciona | Problema |
| --- | --- | --- |
| **Forced** | L'extensió de la URI fixa el format: `/resource.json` | **És una convenció, no un estàndard.** I **una URI hauria de representar recursos diferents, no formats diferents del mateix recurs** |
| **Bàsica** | El client llista els formats que entén a **`Accept`** i el servidor **tria**. **No calen missatges addicionals** | Si no pot satisfer-ne cap: **`406 Not Acceptable`** |
| **Avançada** | **Factors de qualitat** `q=X` indiquen el **grau relatiu de preferència** | **`q=0` vol dir que aquell contingut no és acceptable** |

### Linked Service i HATEOAS

Publicar **només les adreces d'uns pocs serveis arrel** i **incloure les adreces
dels serveis relacionats a cada resposta**; el client **les parseja** per
descobrir les URIs següents. Així queda **aïllat dels canvis d'ubicació i de
patrons d'URI**.

Es modelen **les relacions entre recursos** —contenció, referència— **amb
hiperenllaços dins de les representacions**.

**HATEOAS** — *Hypertext As The Engine Of Application State*: les
representacions contenen **enllaços als possibles estats següents**, **incloent
la indicació de com fer la transició**. A la pràctica, cada acció porta **el verb
i la URI**: no només diu *on* es pot anar, sinó **com** s'hi va. És el que
distingeix el **nivell 3** de Richardson.

---

## 7. SOAP + WSDL contra REST

Són **oposats exactes en tres dimensions**:

| Dimensió | **SOAP + WSDL** | **REST** |
| --- | --- | --- |
| **Representacions** | **1** format de missatge (SOAP) | **Molts**: XML, JSON, ATOM, HTML, CSV… |
| **Recursos** | **1** *communication endpoint* | **Moltes URIs** |
| **Interfície** | **Moltes operacions**, declarades al WSDL | **4 verbs HTTP** |

La frase per recordar-ho: **REST té moltes representacions, molts recursos i
poques operacions; SOAP té una representació, un endpoint i moltes operacions.**

Això lliga amb el Richardson Maturity Model: **un sol endpoint és el nivell 0**,
*HTTP Tunneling*, que és on viu SOAP. A SOAP **la URI no diu res**: totes les
operacions passen pel mateix lloc i el que canvia és **el cos del missatge**.

---

## 8. Message API

Evita l'acoblament **a les signatures dels procediments**. Els missatges porten
**temes, tasques a executar i esdeveniments**, i **el contingut del missatge
decideix** quin procediment s'executa, de manera que **un servei pot encaminar
cap a molts**. Tecnologies: **AMQP, MQTT**.

---

## 9. Flexible Query API: GraphQL

El client **especifica l'estructura de la resposta** amb una consulta sobre **un
esquema fortament tipat**; el servidor **la resol segons el seu esquema** i
retorna les dades en **format estandarditzat**. Així s'evita **l'over-fetching**
(rebre més del que cal) i **l'under-fetching** (haver de fer més crides).

Conceptes a tenir clars:

- **Una sola URI** per a tot el servei — com SOAP, i a diferència de REST
- Hi va **una consulta GraphQL** i en torna **JSON**, tot **sobre HTTP**
- El servei són **dues peces**: l'**esquema**, que és el contracte, i el
  **servidor**, que resol
- El servidor pot anar a buscar les dades **a bases de dades i a altres
  serveis**: **GraphQL és una capa de consulta, no un magatzem**
- **La resposta només porta els camps que la consulta demanava**, encara que el
  tipus de l'esquema en tingui molts més. Això **és** evitar l'over-fetching
- Tota resposta va embolcallada dins de **`data`**; els tipus amb **`!`** són
  **obligatoris** i els **entre claudàtors** són **llistes**

---

## 10. Principis de disseny de serveis

Formulats en el mandat que va originar l'arquitectura orientada a serveis
d'Amazon, i que resumeixen tot el tema:

- **Tots els equips exposen dades i funcionalitat a través d'interfícies de
  servei**, i es comuniquen **només** a través d'elles
- **Cap altra forma de comunicació entre processos**: ni enllaç directe, ni
  lectures directes del magatzem d'un altre equip, ni memòria compartida, **ni
  portes del darrere**. Només **crides a la interfície per la xarxa**
- **És indiferent la tecnologia** que es faci servir
- **Totes** les interfícies s'han de dissenyar des del principi per **poder-se
  externalitzar**, pensant que **algú de fora les farà servir**

Connecta amb els principis de disseny orientat a serveis —**contracte, baix
acoblament, sense estat**— i amb el pas de **descriure el contracte**. Si es
demana *«per què cal un contracte formal»*, aquesta és la resposta.

---

## 11. Les sigles

| Sigla | Vol dir | Què és |
| --- | --- | --- |
| **RPC** | **R**emote **P**rocedure **C**all | Una **idea**: cridar codi remot com si fos una funció local |
| **REST** | **RE**presentational **S**tate **T**ransfer | Un **estil arquitectònic** basat en recursos |
| **SOAP** | **S**imple **O**bject **A**ccess **P**rotocol | Un **protocol** que implementa l'estil RPC, amb missatges XML |
| **WSDL** | **W**eb **S**ervices **D**escription **L**anguage | El **document XML** que descriu un servei SOAP |
| **gRPC** | **g**RPC **R**emote **P**rocedure **C**alls | Un **framework** que implementa l'estil RPC sobre HTTP/2 amb Protocol Buffers |
| **DTO** | **D**ata **T**ransfer **O**bject | L'objecte que **agrupa** tot el que viatja en una crida |
| **HATEOAS** | **H**ypertext **A**s **T**he **E**ngine **O**f **A**pplication **S**tate | Les representacions **porten els enllaços** als estats següents |

**No estan al mateix nivell:** RPC i REST són **estils**; SOAP i gRPC són
**tecnologies** que implementen l'estil RPC; WSDL, OpenAPI i `.proto` són
**llenguatges de contracte**.

---

## 12. Les confusions que cal tenir resoltes

| Parella | La distinció |
| --- | --- |
| **401 / 403** | *No sé qui ets* / *sé qui ets i no pots* |
| **403 / 409** | Problema de **permisos** / problema d'**estat de negoci** |
| **Safe / idempotent** | **No canvia res** / **repetir-ho fa el mateix que fer-ho un cop** |
| **POST sobre col·lecció / sobre individu** | **Crear-hi una entrada** / tractar l'individu **com a col·lecció** i crear-hi una entrada |
| **PUT sobre col·lecció / sobre individu** | **Substituir-la sencera** / **actualitzar-lo o crear-lo** |
| **Collection / entry** | **El conjunt** / **un individu** del conjunt |
| **Nivell 2 / nivell 3** | Moltes URIs i molts verbs / **el mateix més HATEOAS** |
| **Poll / callback** | **El client torna a preguntar** / **el servei truca el client** |
| **Over-fetching / under-fetching** | **Rebre de més** / **haver de fer més crides** |
| **RPC / Message API** | Selecciona **el nom del procediment** / selecciona **el contingut del missatge** |
| **Estil / tecnologia / contracte** | RPC i REST / SOAP i gRPC / WSDL, OpenAPI i `.proto` |
