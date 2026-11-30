# Tema 5.2 — Design of Web Services (2/2)

Resum de `grau_asw05_02.pdf` (24 diapositives), **amb les figures incloses**.

Subtítol de la unitat: *RPC API. Message API. Flexible Query API.*

**On encaixa.** El tema 5 presentava **quatre estils d'API**. El 5.1 va dedicar
tota la unitat a **un** d'ells, el Resource API (REST). El 5.2 despatxa **els
altres tres**, i de forma molt desigual:

| Estil | Tractament al 5.2 |
| --- | --- |
| **RPC API** | **Tota la unitat**: patró, roadmap de 4 passos, patrons d'interacció, DTO, contracte i un exemple sencer (diapositives 3-16) |
| **Message API** | **Dues diapositives**: la fila de la taula i la figura (18-19) |
| **Flexible Query API** | **Tres diapositives**: la fila de la taula i dues de GraphQL (20-22) |

Les diapositives **2 i 17** són separadors: tornen a mostrar l'índex dels cinc
punts del tema, marcant on som.

---

## 1. RPC API

### La fila de la taula (diapositiva 3)

| | |
| --- | --- |
| **Problema** | *How can clients **execute remote procedures** over HTTP?* |
| **Descripció** | Defineix missatges que **identifiquen el procediment remot** a executar i inclouen **un conjunt fix d'elements que mapegen directament als paràmetres** d'aquell procediment |
| **Tecnologia** | **SOAP**, **gRPC** |

### La figura del patró (diapositiva 4)

```
                 Request Message Contains…
              ┌──────────────────────────────┐
              │      Procedure Name          │        Procedure name
  Client ────▶│            AND               │───▶    is used to
  Sends       │    Procedure Arguments       │        select…        ──▶ Service
  Request     └──────────────────────────────┘

                 Response Message Contains…
              ┌──────────────────────────────┐
  Client ◀────│      Procedure Results       │◀───    Returns Results
              └──────────────────────────────┘
```

> **La comparació que val la pena fer-se sola.** És **exactament la mateixa
> figura** que la del Resource API (tema 5.1, diapositiva 12), del mateix llibre
> de Daigneau. Només canvia **què selecciona el servei**:
>
> | Estil | Què va al missatge | Què selecciona el servei |
> | --- | --- | --- |
> | **Resource API** (5.1, d.12) | Mètode HTTP **AND** URI **AND OPCIONALMENT** media type | **El mètode i la URI** |
> | **RPC API** (5.2, d.4) | Procedure Name **AND** Procedure Arguments | **El nom del procediment** |
> | **Message API** (5.2, d.19) | Topic/Task/Event Identifier **AND** Structured Message Content | **El contingut del missatge** |
>
> Si et pregunten quina diferència hi ha entre els tres estils, **la resposta és
> aquesta taula**, no una llista de tecnologies.

---

## 2. El roadmap per dissenyar una RPC API (diapositiva 5)

```
1. Identificar els serveis i les seves operacions
2. Definir el tipus d'interacció entre client i servei
3. Aplicar el patró DTO en definir els paràmetres de les operacions
4. Descriure els contractes del servei
```

Fixa't que és **el bessó del blueprint de 6 passos del REST** (5.1, d.13), però
amb l'eix girat: allà es començava identificant **recursos**, aquí
**operacions**.

### Pas 1 · Identificar serveis i operacions (diapositiva 6)

**D'on surten:** *«study the sources from which services must be derived»* —
**BPM, models conceptuals** i altres.

**Els quatre tipus de servei** (cal saber classificar-los):

| Tipus | Què encapsula |
| --- | --- |
| **Application services** | **Tecnologia i lògica d'aplicació** — serveis d'utilitat i *wrappers* |
| **Entity-centric services** | **Entitats de negoci** |
| **Task-centric services** | Lògica **específica d'una tasca o d'un procés de negoci** |
| **Orchestration services** | La **coordinació d'altres serveis** |

**Els quatre principis de disseny orientat a serveis:**

- Definició d'**un contracte de servei**
- **Granularitat per a la reutilització**
- **Baix acoblament** (*low coupling*)
- **Serveis sense estat** (*stateless*)

### Pas 2 · El tipus d'interacció client/servei (diapositives 7-10)

Només se'n llisten **dos** dels quatre que sortien al 5.1 — els dos que tenen
sentit en un estil RPC:

| Patró | Problema | Descripció |
| --- | --- | --- |
| **Request/Response** | Quina és la manera **més simple** que un servei processi una petició i doni un resultat? | Processar les peticions **quan es reben** i retornar els resultats **per la mateixa connexió** |
| **Request/Acknowledge** | Com pot un servei **protegir-se de pics de càrrega** i garantir que les peticions es processen **fins i tot si els sistemes de sota no estan disponibles**? | En rebre una petició, **reenviar-la a un procés en segon pla** i retornar un **acusament amb un identificador únic** |

#### Els problemes del Request/Response (diapositiva 8)

Això és **nou respecte del 5.1** i és molt preguntable:

| Problema | Contingut |
| --- | --- |
| **High temporal coupling**<br>*(acoblament temporal alt)* | Les peticions **s'han de processar tan bon punt es reben**. Això genera problemes de **càrrega de treball, disponibilitat i escalabilitat** |
| **Client-side blocking** | **Per defecte, el client es bloqueja i espera** la resposta |

I aquests dos problemes són, exactament, **la justificació del
Request/Acknowledge**.

#### Les dues variants (diapositives 9 i 10)

**Són les mateixes dues figures que ja vas estudiar al tema 5.1**
(diapositives 28 i 30). No cal tornar-les a aprendre:

- **Poll** — `Client → Service 1` (Request) · `Service 1 → Queue/Database`
  (Store and Forward Request) · `Service 1 → Client` (Acknowledgment) ·
  `Request Processor` fa *Get Request*, *Process Request* i *Save* ·
  `Client → Service 2` (**Poll for Results**) · *Query for Data* · **Response**
- **Callback** — igual fins a l'acusament, però després el `Request Processor`
  fa *Process Request*, **Get List of Callback Services** i envia
  **Representation or Callback Message** al **Callback Service**

> **El que sí que canvia, i és el punt del tema:** al 5.1, en REST, el
> Request/Acknowledge s'implementava amb un **`202 Accepted` i una URI** per anar
> a buscar el resultat. **En una RPC API no hi ha URIs**, així que s'implementa
> **afegint una segona operació** que rep l'identificador de l'acusament. Ho
> veuràs literalment a la diapositiva 16.

### Pas 3 · El patró DTO (diapositiva 11)

Presentat amb l'estructura clàssica **context / problema / solució**:

| | |
| --- | --- |
| **Context** | Els sistemes necessiten **comunicar dades als serveis de manera eficient** |
| **Problema** | Per **minimitzar el nombre de crides** del sistema, **cada crida ha de portar més informació** als paràmetres i al valor de retorn |
| **Solució** | Definim **un grup de dades nou** que conté **totes les dades** que s'han de passar com a paràmetre o com a resultat. Els objectes d'aquest tipus de grup s'anomenen **Data Transfer Objects (DTO)** |

La idea de fons: **una crida remota és cara**, així que val més una crida que
porta molt que moltes que porten poc. El DTO és l'embolcall que ho fa possible.

### Pas 4 · Descriure el contracte del servei (diapositiva 12)

*«Formal contracts should be provided to describe services and to define terms
of information exchange.»*

**Un contracte de servei defineix:**

| Element | Contingut |
| --- | --- |
| **Service endpoint** | El **punt de contacte** del servei, indicant-ne **la localització física** |
| **Service operations** | Les operacions |
| **Input and output message** | Els missatges d'entrada i sortida **de cada operació** |
| **Rules and characteristics** | Regles i característiques del servei i de les seves operacions |

I la frase final: **en el cas dels serveis SOAP, el contracte es descriu amb
WSDL.**

---

## 3. SOAP+WSDL contra RESTful (diapositiva 13)

Una **figura de tres eixos** que val per tota una pregunta d'examen. Els eixos
són **Representations**, **Resources** i **Interface**, i cada estil hi té tres
punts:

```
                        ▲ Representations
                        │
          ● REST ───────┤  Many Message Formats
                        │  (XML, JSON, ATOM, HTML, CSV, …)
                        │
          ● SOAP ───────┤  1 Message Format (SOAP)
                        │
    1 Communication     │
      "Endpoint"  ●SOAP │
                   ╲    │    ● REST
                    ╲   │   4 HTTP Verbs
                     ╲  │   (GET, PUT, POST, DELETE)
                      ╲ │              ╲
         ● REST        ╲│               ╲  Many Operations (WSDL)  ● SOAP
      Many URIs ◀───────┘                ╲───────────────────────────▶
     Resources                                              Interface
```

Llegit en una taula:

| Eix | **SOAP + WSDL** | **REST** |
| --- | --- | --- |
| **Representations** | **1** format de missatge (SOAP) | **Molts**: XML, JSON, ATOM, HTML, CSV… |
| **Resources** | **1** *communication endpoint* | **Moltes URIs** |
| **Interface** | **Moltes operacions** (definides al WSDL) | **4 verbs HTTP**: GET, PUT, POST, DELETE |

> **La frase per recordar-ho:** REST té **moltes representacions, molts recursos
> i poques operacions**. SOAP té **una representació, un endpoint i moltes
> operacions**. Són **oposats exactes als tres eixos**. I això connecta
> directament amb el **Richardson Maturity Model** del 5.1: el nivell 0 (*HTTP
> Tunneling*, un sol endpoint) **és on viu SOAP**.

---

## 4. L'exemple sencer: un convertidor de divises

Tres diapositives que apliquen tot el roadmap al mateix cas.

### El model (diapositiva 14)

```
  ┌─────────────────────┐  *            1  ┌──────────────────────────────┐
  │   ExchangeRate      ├───────────────────┤        Currency              │
  ├─────────────────────┤   fromCurrency    ├──────────────────────────────┤
  │ dateTime : DateTime │  *            1   │ currencyCode : CurrencyCode  │
  │ rate : float        ├───────────────────┤                              │
  └─────────────────────┘   toCurrency      └──────────────────────────────┘

                                   ┌──────────────────────┐
                                   │   «enumeration»      │
                                   │   CurrencyCode       │
                                   ├──────────────────────┤
                                   │ USD                  │
                                   │ EUR                  │
                                   │ …                    │
                                   └──────────────────────┘

  ┌──────────────────────────────────────────────────────────────────┐
  │                          «interface»                             │
  │                       CurrencyConverter                          │
  ├──────────────────────────────────────────────────────────────────┤
  │ getExchangeRate( err : ExchangeRateRequest ) : ExchangeRateResponse
  │ getAllExchangeRates() : AllExchangeRatesResponse                 │
  │ getAllCurrencyCodes() : AllCurrencyResponse                      │
  └──────────────────────────────────────────────────────────────────┘
```

Dos detalls de la figura: **`ExchangeRate` es relaciona dues vegades amb
`Currency`** —una com a `fromCurrency` i una com a `toCurrency`, totes dues amb
multiplicitat `* … 1`—, i **el servei s'ofereix com a `«interface»`**, no com a
classe. *(Al paràmetre de `getExchangeRate` les transparències hi posen `err`;
és evidentment una errada per `er` o `req`.)*

### Amb Request/Response (diapositiva 15)

**RPC API + DTO + Request/Response**

| Operació | Input | Output | Descripció |
| --- | --- | --- | --- |
| `getExchangeRate` | `ExchangeRateRequest =`<br>`<from: CurrencyCode,`<br>` to: CurrencyCode>` | `ExchangeRateResponse =`<br>`<from: CurrencyCode, to: CurrencyCode,`<br>` rate: Float, date: DateTime>` | Retorna el canvi entre dues divises |
| `getAllExchangeRates` | — | `AllExchangeRatesResponse =`<br>`Set(ExchangeRateResponse)` | Retorna els canvis entre cada parell de divises |
| `getAllCurrencyCodes` | — | `AllCurrencyResponse =`<br>`Set(currencyCode: CurrencyCode)` | Retorna tots els codis de divisa |

La diapositiva té **una fletxa que apunta a les columnes Input i Output amb
l'etiqueta «DTOs»**: és exactament on apareix el patró DTO. Fixa't que els DTO
**es componen**: `AllExchangeRatesResponse` és un `Set` d'un altre DTO.

### Amb Request/Acknowledge, variant Poll (diapositiva 16)

**RPC API + DTO + Request/Acknowlege::Poll**

> *Let us suppose that the operation **`getAllExchangeRates`** takes some time to
> be processed.*

| Operació | Input | Output | Descripció |
| --- | --- | --- | --- |
| `getAllExchangeRates` | — | **`getAllExchangeRatesACK = <id: String>`** | Retorna **l'acusament** que la petició d'obtenir els canvis es processarà |
| `getResult` | **`getAllExchangeRatesACK = <id: String>`** | `AllExchangeRatesResponse =`<br>`Set(ExchangeRateResponse)` | Retorna **el resultat de la petició anterior** |

La diapositiva dibuixa **una fletxa verda** que uneix l'**output** de la primera
operació amb l'**input** de la segona, i una **fletxa vermella amb l'etiqueta
«DTO»** apuntant a `ExchangeRateResponse`.

> **Això és el cor del tema.** La mateixa operació que a la diapositiva 15
> retornava el resultat, ara **retorna només un identificador**, i **apareix una
> operació nova**, `getResult`, que el consumeix. Compara-ho amb REST:
>
> | | **REST** (5.1, d.29) | **RPC** (5.2, d.16) |
> | --- | --- | --- |
> | Què torna la petició inicial | **`202 Accepted`** + **una URI** | Un **DTO d'acusament** amb un `id` |
> | Com es recull el resultat | **`GET`** a aquella URI | **Una segona operació**, `getResult(id)` |
>
> El patró és el mateix; **el que canvia és que en RPC tot s'ha d'expressar com
> a operacions, perquè no hi ha ni URIs ni verbs.**

---

## 5. Message API (diapositives 18-19)

### La fila de la taula

| | |
| --- | --- |
| **Problema** | Com poden els clients enviar **ordres, notificacions o altra informació** a sistemes remots sobre HTTP **evitant l'acoblament directe als procediments remots**? |
| **Descripció** | Defineix missatges **que no deriven de les signatures** dels procediments remots. Poden portar informació sobre **temes concrets, tasques a executar i esdeveniments** |
| **Tecnologia** | **AMQP**, **MQTT**, … |

### La figura (diapositiva 19)

```
                 Request Message Contains…
              ┌──────────────────────────────┐
              │  Topic, Task, or Event       │                      ┌───────────┐
              │        Identifier            │   Message Contents   │ Procedure │
  Client ────▶│            AND               │──▶ are used to    ──▶├───────────┤
  Sends       │  Structured Message Content  │    select…           │ Procedure │
  Request     └──────────────────────────────┘        Service       ├───────────┤
                                                                    │ Procedure │
                 Response Message Contains…                         └───────────┘
              ┌──────────────────────────────┐
  Client ◀────│ Standardized or Proprietary  │◀── Returns Results
              │          Content             │
              └──────────────────────────────┘
```

> **Les dues coses que només es veuen a la figura:**
>
> 1. El que selecciona **no és un nom de procediment, és el contingut del
>    missatge**. Per això el client **no queda acoblat** a cap signatura: pots
>    canviar el procediment de sota sense tocar el client.
> 2. **El servei apunta a diversos `Procedure`**. Un sol servei encamina cap a
>    molts procediments segons el *topic*, la *task* o l'*event* que porti el
>    missatge. En la figura de l'RPC API, en canvi, **el servei era un de sol i
>    el nom hi apuntava directament**.

---

## 6. Flexible Query API: GraphQL (diapositives 20-22)

### La fila de la taula

| | |
| --- | --- |
| **Problema** | Com poden els clients consultar o manipular dades **amb molta flexibilitat** minimitzant l'**over-fetching i l'under-fetching**? |
| **Descripció** | Permet que el client **especifiqui l'estructura de la resposta** definint consultes **en un esquema fortament tipat**. El servidor les resol **segons el seu esquema** i retorna les dades en format estandarditzat |
| **Tecnologia** | **GraphQL** |

### L'arquitectura (diapositiva 21)

```
  ┌──────────────┐   GraphQL Query    ┌─────────────────────────────┐      ┌──────┐
  │   Clients    │ ─────────────────▶ │  ●URI  GraphQL   │ GraphQL  │ ───▶ │  DB  │
  │ (navegador,  │        HTTP        │        Schema    │  Server  │      └──────┘
  │   mòbil)     │ ◀───────────────── │                  │   ⚙⚙     │ ───▶ ☁ altres
  └──────────────┘   JSON Response    └─────────────────────────────┘        serveis
                                              GraphQL Service
```

Quatre coses que la figura deixa clares:

- **Una sola URI** per a tot el servei — igual que SOAP, i a diferència de REST
- Hi va una **GraphQL Query** i en torna **JSON**, tot **sobre HTTP**
- El **GraphQL Service** són **dues peces**: l'**Schema** (el contracte) i el
  **Server** (qui resol)
- El servidor pot anar a buscar les dades **a una base de dades i a altres
  serveis**: GraphQL **és una capa de consulta, no un magatzem**

### L'exemple (diapositiva 22)

**Query → Schema → Resposta.** El client demana **només els camps que vol**:

```graphql
getfilm (id: ".../film/100")
{
  title
  date
  director {
    director_name
  }
  genre {
    film_genre_name
  }
}
```

**Schema** (el contracte fortament tipat):

```graphql
type film {
  genre : [film_genre]
  director : director
  title : String
  actor : [actor]
  date : String
  country : country
  … }

type director {
  director_name : String
  … }

type film_genre {
  film_genre_name : String
  … }

type Query {
  allfilms: [film]
  getfilm(id: String!): film }
```

**Resposta JSON** — i aquí és on es veu el moll de l'os:

```json
{
  "data": {
    "getfilm": {
      "title": "Disraeli",
      "date": "1929",
      "director": { "director_name": "Alfred Green" },
      "genre": [
        { "film_genre_name": "Indie" },
        { "film_genre_name": "Biopic" },
        { "film_genre_name": "Drama" }
      ]
    }
  }
}
```

> **El que has de saber veure-hi:** el tipus `film` de l'esquema té `genre`,
> `director`, `title`, `actor`, `date`, `country`… i **la resposta només porta
> els quatre camps que la query demanava**. Ni `actor` ni `country` hi són. Això
> és **evitar l'over-fetching**, i és el motiu de ser de tot l'estil. I fixa't
> que **tota resposta va embolcallada dins de `"data"`**, i que els tipus que
> acaben en `!` (`String!`) són **obligatoris** i els entre claudàtors
> (`[film_genre]`) són **llistes**.

---

## 7. L'API Mandate de Jeff Bezos (diapositiva 23)

Un text de l'any 2002 que la unitat posa com a cloenda. En resum:

- **Tots els equips exposaran les seves dades i funcionalitat a través
  d'interfícies de servei.**
- Els equips **s'han de comunicar entre ells a través d'aquestes interfícies**.
- **No s'admet cap altra forma de comunicació entre processos**: ni enllaç
  directe, ni lectures directes del magatzem de dades d'un altre equip, ni
  memòria compartida, **ni cap porta del darrere**. L'única comunicació permesa
  és **via crides a la interfície del servei per la xarxa**.
- **És igual quina tecnologia facis servir.**
- **Totes** les interfícies, sense excepció, s'han de dissenyar des del principi
  per **poder-se externalitzar**: l'equip ha de planificar poder exposar-la a
  desenvolupadors **del món exterior**. Sense excepcions.
- I el tancament: *«Anyone who doesn't do this will be fired. Thank you; have a
  nice day!»*

> **Per què és aquí i no és anècdota.** És la justificació de tot el tema 5:
> **el contracte primer**, acoblament només a través d'ell, i disseny pensant
> que **algú de fora el farà servir**. Connecta amb els principis del pas 1
> (contracte, baix acoblament, *stateless*) i amb el pas 4 (descriure el
> contracte). Si et demanen «per què cal un contracte formal», aquesta és la
> resposta llarga.

---

## 8. El que jo em miraria dues vegades

- **La taula dels tres mecanismes de selecció** (secció 1): mètode+URI contra
  nom de procediment contra contingut del missatge. És la manera més ràpida de
  distingir els tres estils.
- **El roadmap de 4 passos de l'RPC API**, i que és el paral·lel del blueprint
  de 6 passos del REST.
- **Els quatre tipus de servei** (application, entity-centric, task-centric,
  orchestration) i **els quatre principis** (contracte, granularitat, baix
  acoblament, sense estat).
- **Els dos problemes del Request/Response**: *high temporal coupling* i
  *client-side blocking*.
- **Com es fa el Request/Acknowledge en RPC**: afegint una operació `getResult`
  que rep l'`id` de l'acusament — **no** amb un `202` i una URI, que és la versió
  REST.
- **El DTO**: context/problema/solució, i que la raó és **minimitzar el nombre
  de crides**.
- **La figura dels tres eixos** SOAP vs REST: representacions, recursos,
  interfície. Un és invers de l'altre als tres.
- **Que WSDL descriu contractes de serveis SOAP**, i que GraphQL fa servir **una
  sola URI**.
- **Over-fetching**: saber assenyalar a l'exemple de GraphQL quins camps de
  l'esquema **no** apareixen a la resposta.

---

## 9. Referències (diapositiva 24)

- Robert Daigneau. *Service Design Patterns. Fundamental Design Solutions for
  SOAP/WSDL and RESTful Web Services*. Addison Wesley, 2012. — **És la font de
  les figures de l'RPC API (d.4) i del Message API (d.19)**, igual que ho era de
  les del tema 5.1
- <https://www.w3schools.com/xml/xml_services.asp>
