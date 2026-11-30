# Funcions serverless i funcions a l'edge

Presentació 2 · ASW · **14 (±1) minuts** · 18 diapositives

Alex Blanco · Simona Duelt · Raúl Guasch · Jan Santaliestra · Marc Planas

Aquest document és **la font de veritat del deck**: cada secció és una
diapositiva, amb el que hi va escrit i el que es diu a sota. D'aquí surt el
`.pptx`.

### Encàrrec

| | |
| --- | --- |
| **Cal tractar** | El model **FaaS** · les **arrencades en fred** · el **model de costos** · la diferència entre **funcions regionals i funcions a l'edge** |
| **Fora d'abast** | IaaS · contenidors · Kubernetes · edge computing per a IoT |

### La tesi que defensem

> Serverless va moure la unitat de desplegament **de la màquina a la funció**.
> Això compra elasticitat i *escalar a zero*, i es paga amb **una arrencada en
> fred** i **un model de programació sense estat**. Les funcions a l'edge van un
> pas més enllà —al PoP de la CDN— i canvien **el runtime sencer** per una
> arrencada quasi nul·la. Però el 2025-26 ha ensenyat on és el límit: **estar a
> prop de l'usuari no val res si les dades són lluny**. La indústria ha fet
> marxa enrere en l'edge i ha convergit a **cobrar temps de CPU en lloc de temps
> de rellotge**.

### Disseny visual: tonalitats clares

Mateixa tipografia i mateixa graella que la presentació 1, **però tot en clar**.
El que a la presentació 1 era fosc (`#15202B` a la portada i a conclusions,
`#1B2733` als blocs de codi i a les bandes de reclam) passa a clar:

| Element | Presentació 1 (fosca) | Presentació 2 (clara) |
| --- | --- | --- |
| Fons de pàgina | `#F7F8F6` | `#F7F8F6` |
| Fons de portada i conclusions | `#15202B` | `#ECEEE9` |
| Targetes | `#ECEEE9` | `#FFFFFF` + filet `#DFE3DC` |
| Blocs de codi | `#1B2733` / text `#E6EDF3` | `#EFF1EC` / text `#1F2933` + filet d'accent |
| Banda de reclam | `#15202B` / text clar | `#E8EEF9` / text `#1E3A8A` |
| Text principal · secundari | `#15202B` · `#4A5568` | `#15202B` · `#4A5568` |
| Accent A — *regional* | `#2563EB` | `#2563EB` |
| Accent B — *edge* | `#D97706` / `#B45309` | `#D97706` / `#B45309` |
| Tipografia | IBM Plex Sans · JetBrains Mono | *igual* |

Els dos accents tenen significat fix a tot el deck: **blau = regional**,
**taronja = edge**. Això fa que les taules comparatives s'entenguin sense
llegir-les.

---

## Diapositiva 1 · Portada

**Títol:** Funcions serverless i funcions a l'edge
**Subtítol:** Qui engega el servidor quan ningú el manté
**Etiqueta:** ASW · PRESENTACIÓ 2
**Autors:** Alex Blanco · Simona Duelt · Raúl Guasch · Jan Santaliestra · Marc Planas
**Peu:** Grau en Enginyeria Informàtica · FIB · UPC

*Orador: Alex · 0:30*

---

## Diapositiva 2 · Què és, i per què cal

### Les dues definicions

**Serverless** — model d'execució al cloud en què **el proveïdor gestiona
completament els servidors**: capacitat, arrencada, escalat i pegats. Hi ha
servidors; el que no hi ha és **ningú de l'equip que els administri**.

**FaaS** (*Function as a Service*) — la concreció de serverless per a còmput:
**la unitat de desplegament és una funció**, no una màquina ni un procés. La
desplegues, i el proveïdor l'executa **quan arriba un esdeveniment**.

### On som, al mapa de l'assignatura

Això ja surt a les transparències. Tema 3, diapositiva 35, la figura dels models
de servei:

```
        Cloud Clients
              ▲▼
  SaaS   ★    SaaS
        FaaS / Serverless     ← SOM AQUÍ
  PaaS   ★    PaaS
        CaaS / Containers     ← fora d'abast
  IaaS   ★    IaaS            ← fora d'abast

   ★ = els 3 models del NIST
   «upper levels: less to manage — lower levels: more control»
```

**Banda de reclam:** FaaS va **entre PaaS i SaaS**: és el punt del mapa on menys
has de gestionar sense deixar d'escriure codi propi. Parlem d'aquesta capa i de
la seva variant a l'edge. No parlem de IaaS, de contenidors ni de Kubernetes
—les capes de sota—, ni d'edge per a IoT.

*Orador: Alex · 1:00*

> **El que es diu:** la paraula *serverless* és una mentida útil: no vol dir que
> no hi hagi servidors, vol dir que no són teus. I la pregunta que respon FaaS no
> és «on corre això», sinó «què és la cosa més petita que puc desplegar». La
> resposta d'IaaS era una màquina; la de FaaS és una funció.

---

## Diapositiva 3 · Com hi hem arribat

Dues columnes paral·leles, com la diapositiva 3 de la presentació 1.

### Funcions regionals *(accent blau)*

| Any | Fita |
| --- | --- |
| **2008** | Google App Engine: el primer *«puja codi, no màquines»* de gran escala |
| **2014** | **AWS Lambda**. És l'acta de naixement del FaaS tal com l'entenem |
| **2016** | Azure Functions i Google Cloud Functions. El model es generalitza |
| **2018** | **Firecracker**: la microVM amb què AWS aïlla cada entorn |
| **2019** | *Provisioned concurrency*: pagar per tenir entorns ja encesos |
| **2020** | Facturació **al mil·lisegon** (abans, arrodonit a 100 ms) |
| **2022** | **SnapStart**: arrencar des d'una instantània, no des de zero |
| **2024** | SnapStart arriba a **Python i .NET** |
| **2026** | **Lambda Web Functions** (oct.) i SnapStart per a imatges de contenidor (jul.) |

### Funcions a l'edge *(accent taronja)*

| Any | Fita |
| --- | --- |
| **2017** | **Lambda@Edge**: executar codi als PoP de CloudFront |
| **2018** | **Cloudflare Workers** en general availability: *isolates* de V8, no contenidors |
| **2021** | **CloudFront Functions**: encara més petit i més barat que Lambda@Edge |
| **2022** | Vercel Edge Functions en general availability. Punt àlgid de l'entusiasme |
| **2023** | *Smart Placement*: moure la funció **cap a la base de dades** |
| **2025** | **Vercel retira les Edge Functions** com a producte propi |
| **2026** | **Next.js 16.3** deixa d'acceptar `runtime = 'edge'` |

**Banda de reclam:** Les dues columnes no acaben igual. La regional segueix
creixent. L'edge té el seu punt àlgid el 2022 i **retrocedeix**. A la
diapositiva 12 veurem per què.

*Orador: Alex · 1:00*

---

## Diapositiva 4 · El model FaaS

### Les cinc característiques

| | |
| --- | --- |
| **La unitat és la funció** | Desplegues un *handler*, no un servei ni una imatge |
| **Dirigit per esdeveniments** | HTTP, cua, fitxer nou, cron, canvi a la BD. Si no passa res, no corre res |
| **Sense estat** | Entre invocacions no pots comptar amb res a memòria ni a disc. L'estat va fora |
| **Efímer** | L'entorn d'execució es crea, es congela i es destrueix sense avisar |
| **Escalat automàtic, **inclòs a zero**** | De 0 a milers d'instàncies i tornar a 0. No hi ha capacitat a reservar |

### El cicle de vida d'una invocació

```
  ┌─ FRED ──────────────────────────────────────────┐
  │  1  Descarregar el codi                         │
  │  2  Arrencar la microVM i el runtime            │  ← L'ARRENCADA
  │  3  Executar el codi d'INIT (fora del handler)  │     EN FRED
  └─────────────────────────────────────────────────┘
                        ↓
  ┌─ CALENT ────────────────────────────────────────┐
  │  4  Executar el HANDLER        ← una per petició│
  │  5  Congelar l'entorn (freeze)                  │
  │     · arriba una petició  → torna al 4, sense fred
  │     · inactiu molt temps  → es destrueix l'entorn
  └─────────────────────────────────────────────────┘
```

**Banda de reclam:** Els passos 1-3 es paguen **un cop per entorn**; el pas 4,
**un cop per petició**. Tot el disseny d'una funció surt d'aquesta frase.

*Orador: Simona · 1:15*

> **El que es diu:** la conseqüència pràctica del punt 3 és la regla d'or del
> FaaS: **tot el que es pugui reaprofitar, fora del handler**. Connexions, clients
> d'SDK, models carregats. Dins del handler només el que depèn de la petició.

---

## Diapositiva 5 · Exemples de codi

Dues columnes. **La mateixa llengua, dos runtimes diferents.**

### Funció regional — AWS Lambda *(accent blau)*

```js
// ── INIT ── un cop per entorn d'execució
const db = connect(process.env.DB_URL);

// ── HANDLER ── un cop per petició
export const handler = async (event) => {
  const { id } = event.pathParameters;
  const post = await db.get(id);
  return {
    statusCode: 200,
    body: JSON.stringify(post)
  };
};
```

Rep **un objecte `event`** i retorna **un objecte**. A sota hi ha Node sencer:
`fs`, `net`, qualsevol paquet d'npm.

### Funció a l'edge — Cloudflare Worker *(accent taronja)*

```js
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    const hit = await env.KV.get(url.pathname);
    if (hit) return new Response(hit);

    const res = await fetch(ORIGEN + url.pathname);
    ctx.waitUntil(env.KV.put(url.pathname,
                  await res.clone().text()));
    return res;
  }
};
```

Rep **un `Request`** i retorna **un `Response`**: APIs del navegador, no de Node.
`ctx.waitUntil` deixa feina enllestint-se **després** d'haver contestat.

**Banda de reclam:** La diferència no és la sintaxi, és **la forma**. La regional
parla el llenguatge del seu proveïdor; la de l'edge parla el llenguatge del Web.
I això últim no és estètica: a l'edge **no hi ha sistema de fitxers ni sockets
TCP**, perquè no hi ha Node a sota.

*Orador: Simona · 1:00*

---

## Diapositiva 6 · Arrencades en fred

### Què és, exactament

El temps dels **passos 1 a 3**: el que triga el proveïdor a tenir un entorn
d'execució llest quan **no n'hi havia cap disponible**. No és latència de xarxa
ni temps de la teva lògica: és **muntatge d'infraestructura que es cobra en
latència**.

### Ordres de magnitud *(xifres de tercers, no de cap proveïdor)*

| Runtime | Arrencada en fred |
| --- | --- |
| Node, Python | ~100 – 400 ms |
| Java, .NET | ~500 ms – 2 s i més |
| **Cloudflare Workers** (isolate) | **< 5 ms**, sovint < 3 ms |

### Què l'empitjora

- **Mida del paquet**: 250 MB descomprimits és el límit de Lambda; cada MB es
  descarrega i es descomprimeix
- **Runtimes amb màquina virtual pròpia**: la JVM i el CLR han d'arrencar *dins*
  de l'entorn
- **Treball pesat a l'INIT**: llegir secrets, obrir connexions, carregar un model
- **Trànsit irregular**: amb poques peticions, **cada petició és un fred**

**Banda de reclam:** El problema real **no és la mitjana, és la cua**. Amb
trànsit alt i estable, els freds són una fracció mínima de les peticions; però
són **els teus p99**. I l'usuari que espera dos segons no sap que ha caigut en
una cua estadística.

*Orador: Simona · 1:00*

---

## Diapositiva 7 · Com es combaten

Quatre targetes, de la més cara a la més elegant.

| Tècnica | Què fa | El preu que paga |
| --- | --- | --- |
| **Provisioned concurrency** | Mantén *N* entorns ja inicialitzats | **Pagues per tenir-los encesos: has matat l'escalar a zero** |
| **SnapStart** | Executa l'INIT en publicar la versió, en fa una **instantània Firecracker** xifrada i en guarda la memòria i el disc; després **reprèn** entorns nous des d'aquesta instantània | Java 11+, Python 3.12+, .NET 8+. Incompatible amb provisioned concurrency, EFS i `/tmp` > 512 MB. **Best-effort: no garanteix eliminar els freds** |
| **Aprimar i endarrerir** | Paquet petit, `import` mandrós, inicialitzar a la primera petició que ho necessiti | Codi més complicat de llegir |
| **Canviar de model d'aïllament** | Un **isolate de V8** dins d'un procés que ja corre, no una microVM nova | Només JS/TS i Wasm, i 128 MB. *(Diapositiva 11)* |

**Antipatró a anomenar:** el *keep-warm ping* —un cron que pica la funció cada 5
minuts— **no escala**: escalfa un entorn, i la petició 2 concurrent troba fred
igualment.

**Detall fi de SnapStart:** com que **una sola instantània sembra molts entorns**,
tot el que s'hagi calculat a l'INIT queda duplicat: llavors de nombres aleatoris,
credencials, identificadors. Per això hi ha *hooks*
(`@register_before_snapshot` / `@register_after_restore` a Python,
`RegisterBeforeSnapshot()` / `RegisterAfterRestore()` a .NET).

*Orador: Raúl · 1:00*

> **El que es diu:** fixeu-vos en la ironia de la primera fila. La solució que
> ven el proveïdor per al cold start consisteix a **pagar per capacitat
> encesa**, que és exactament el que serverless prometia que no hauries de fer.

---

## Diapositiva 8 · El model de costos

### Les dues fórmules que es fan servir avui

```
A)  TEMPS DE RELLOTGE   —  Lambda Event Functions
    cost = peticions × preu/petició
         + (GB de memòria × segons de durada) × preu/GB-s

    512 MB durant 200 ms  →  0,5 GB × 0,2 s = 0,1 GB-s


B)  TEMPS DE CPU        —  Cloudflare Workers · Lambda Web Functions
                           · Vercel Fluid (Active CPU)
    cost = peticions × preu/petició
         + CPU realment consumida × preu/CPU-ms
         + memòria mentre l'entorn visqui

    ⚠ L'ESPERA D'I/O NO ES COBRA
```

### Preus de referència *(novembre 2026 — verifiqueu-los el dia abans)*

| | AWS Lambda *(Event)* | Cloudflare Workers *(Standard)* |
| --- | --- | --- |
| Peticions | **$0,20** / milió | **$0,30** / milió per sobre de la quota |
| Còmput | **$0,0000166667** / GB-s (x86)<br>Arm/Graviton ≈ 20% menys | **$0,02** / milió de CPU-ms per sobre de la quota |
| Inclòs | **1 M peticions + 400.000 GB-s** cada mes, permanent | **$5/mes** mínim, amb 10 M peticions + 30 M CPU-ms |
| Granularitat | **1 ms** | CPU-ms |
| Pla gratuït | — | 100.000 peticions/dia, 10 ms de CPU per invocació |

### Un exemple fins al final

```
100 M peticions/mes · 512 MB · 200 ms cadascuna

peticions   100 M → 100 × $0,20            =  $ 20,00
còmput      100 M × 0,1 GB-s = 10 M GB-s
            10.000.000 × $0,0000166667     =  $166,67
                                              ────────
                                               $186,67   (≈ $180 amb el pla gratuït)
```

**Banda de reclam:** **Escalar a zero és la propietat que ho justifica tot.** Un
servei amb trànsit irregular —o cap— costa literalment **zero**. Una màquina
encesa costa igual a les 4 de la matinada que a l'hora punta.

*Orador: Raúl · 1:00*

---

## Diapositiva 9 · Quan surt car

| Parany | Per què passa |
| --- | --- |
| **Trànsit alt i pla** | Els $187 de l'exemple anterior són **moltes vegades** una màquina petita encesa tot el mes. Si la càrrega és constant i previsible, serverless és el model equivocat |
| **Esperar I/O amb el model A** | Una funció que està 400 ms esperant una consulta **paga els 400 ms de memòria**. Per això existeix el model B |
| **Provisioned concurrency** | Treu la propietat que justificava el preu |
| **Arquitectures xerraires** | Una petició que encadena 6 funcions paga **6 invocacions i 6 arrencades possibles** |
| **El que no surt a la fórmula** | Transferència de dades, API Gateway, logs, traces i mètriques. Sovint sumen més que el còmput |

**Banda de reclam:** El punt de creuament és el que cal saber: **serverless no és
barat, és proporcional**. Guanya quan el trànsit és irregular, puntual o
imprevisible; perd quan és constant.

*Orador: Raúl · 0:45*

---

## Diapositiva 10 · Regionals vs funcions a l'edge

La taula central de la presentació.

| | **Regional** *(blau)* | **A l'edge** *(taronja)* |
| --- | --- | --- |
| **On corre** | **Una** regió que tries tu (`eu-west-1`) | **Tots** els PoP de la CDN, el més proper a l'usuari |
| **Qui l'encamina** | Tu, amb l'adreça del servei | La CDN, per **DNS o anycast** |
| **Arrencada en fred** | 100 ms – 2 s | Pràcticament inexistent |
| **Runtime** | Node, Python, Java, Go, .NET, Rust… **sencers** | **Només JS/TS i Wasm**, amb APIs del Web |
| **Memòria** | 128 MB – **10 GB** | ~**128 MB** |
| **Durada màxima** | **1.800 s** (30 min) | **5 min de CPU** (30 s per defecte); 10 ms al pla gratuït |
| **Sistema de fitxers** | `/tmp`, 512 MB – 10 GB | **No n'hi ha** |
| **A prop de…** | **les dades** | **l'usuari** |
| **Bo per a** | Lògica de negoci, feina pesada, accés a la BD | Redireccions, A/B, autenticació de vora, capçaleres, geolocalització, personalització de la cache |

### El cas d'AWS: fins i tot l'edge té dos nivells

**No va a la diapositiva: és a les notes de l'orador.** La taula principal ja omple la diapositiva, i saturar-la penalitza a la rúbrica. Serveix per respondre si pregunten per AWS en concret.

| | **CloudFront Functions** | **Lambda@Edge** |
| --- | --- | --- |
| Esdeveniments | **Només de *viewer*** | Els **quatre** (viewer/origin × request/response) |
| Durada | **Submil·lisegon** | **30 s** de timeout |
| Memòria | **2 MB** | 128 MB (viewer) · fins a 10 GB (origin) |
| Mida del codi | **10 KB** | Com una Lambda |
| Xarxa | **1 crida**, i només a un origen de la mateixa distribució | **A on vulguis** |

*Orador: Jan · 1:00*

> **El que es diu:** la fila que cal subratllar és l'última de la primera taula.
> Tota la resta són límits tècnics que es poden anar movent amb el temps. **«A
> prop de les dades» contra «a prop de l'usuari» és un compromís d'arquitectura**,
> i no es mou.

---

## Diapositiva 11 · Per dins: microVM contra isolate

Dues targetes, i al mig la frase que les lliga.

### microVM — Firecracker *(blau)*

```
  ┌───────────────────────────────┐
  │  microVM  (kernel propi)      │
  │   └ runtime (Node, JVM…)      │
  │       └ el teu codi           │
  └───────────────────────────────┘
   aïllament per maquinari
   arrencar = engegar un sistema
```

- Aïllament **a nivell de maquinari**
- **Qualsevol** llenguatge, fins a 10 GB
- Arrencar costa **centenars de ms**

### isolate — V8 *(taronja)*

```
  ┌───────────────────────────────┐
  │  procés de V8 JA ENGEGAT      │
  │   ├ isolate · isolate ·       │
  │   └ isolate ← el teu codi     │
  └───────────────────────────────┘
   aïllament per programari
   arrencar = reservar memòria
```

- Aïllament **per programari**, procés compartit entre clients
- **Només JS/TS i Wasm**, ~128 MB
- Arrencar costa **un parell de ms**

**Banda de reclam — la precisió que cal fer:** quan es diu *«zero cold start»*
no és literalment zero. La formulació honesta és la de la literatura acadèmica:
el fred és **imperceptible per al client si carregar el codi, crear l'isolate i
inicialitzar l'àmbit global triga menys que el *handshake* de TLS** que s'està
fent en paral·lel. És zero **percebut**, no zero.

*Orador: Jan · 0:50*

> **El que es diu:** això explica tota la taula anterior d'una sola tirada. Les
> limitacions de l'edge —només JavaScript, 128 MB, sense fitxers, sense sockets—
> **no són immaduresa del producte**. Són el preu exacte de no arrencar una
> màquina. Has canviat generalitat per temps d'arrencada.

---

## Diapositiva 12 · El parany de l'edge: on són les dades

### El problema

La funció corre al PoP més proper a l'usuari. **La base de dades, no.**

```
   Usuari a Sydney          Funció al PoP de Sydney        BD a Frankfurt
        │                           │                           │
        │──── 5 ms ────────────────▶│                           │
        │                           │──── ~270 ms ─────────────▶│
        │                           │◀──────────────────────────│
        │                           │──── ~270 ms ─────────────▶│   × 3 consultes
        │                           │◀──────────────────────────│
        │◀──────────────────────────│
                      has guanyat 5 ms i n'has perdut 800
```

Has acostat **el còmput** a l'usuari i has deixat **les dades** a l'altra punta
del món. Cada anada i tornada paga la travessia sencera.

### La resposta del sector: *Smart Placement*

Cloudflare mesura la durada de les peticions des de diferents llocs, compara el
guany contra la latència de reenviament, i **mou el Worker** si hi ha un lloc
clarament més ràpid. Al seu propi assaig, un Worker amb **3 anades i tornades** a
una BD a Frankfurt va **4-8× més ràpid** des de Sydney amb Smart Placement actiu.

Lletra petita: necessita trànsit constant des de diversos llocs, l'anàlisi pot
trigar fins a 15 minuts, i **només val per als `fetch` handlers**.

**Banda de reclam — i aquí ve la ironia:** què fa Smart Placement, exactament?
**Treu la funció de l'edge i la posa al costat de la base de dades.** La
solució oficial al problema de l'edge és **deixar de córrer a l'edge**.

*Orador: Jan · 0:50*

---

## Diapositiva 13 · Punts forts

### Serverless / FaaS *(blau)*

- **Escalar a zero**: sense trànsit, cost zero. Res més ho fa
- **Elasticitat sense feina**: de 0 a milers d'instàncies sense configurar res
- **Operació delegada**: capacitat, pegats, reinicis i disponibilitat són del proveïdor
- **Granularitat del cost**: pagues per 1 ms, no per hora de màquina
- **Encaixa amb el que ja hi ha**: cues, esdeveniments, cron, webhooks

### Funcions a l'edge *(taronja)*

- **Arrencada quasi nul·la**: el problema central del FaaS, resolt per construcció
- **Latència de primera passa mínima**: desenes de ms per a tothom, arreu
- **Desplegament global per defecte**: no tries regió perquè no n'hi ha una
- **APIs del Web**: el mateix `Request`/`Response` del navegador
- **Barates per unitat**: facturen CPU, i aquestes funcions en consumeixen molt poca

*Orador: Marc · 0:40*

---

## Diapositiva 14 · Punts febles i crítiques

### Les compartides

| Crítica | Contingut |
| --- | --- |
| **Arrencades en fred** | Totes les mitigacions tenen contrapartida; cap les elimina |
| **Sense estat per força** | Tot l'estat va fora, i això afegeix latència i un altre servei a pagar |
| **Dependència del proveïdor** | El *handler*, els disparadors, els permisos i l'observabilitat són propietaris. És **el *lock-in* més fort del cloud** |
| **Desenvolupar i depurar** | Reproduir en local un entorn efímer i dirigit per esdeveniments és incòmode |
| **Cost imprevisible** | Un bucle o un disparador mal posat es tradueix en una factura, no en una caiguda |
| **Observabilitat** | Sense procés que visqui, els logs i les traces són l'única finestra. I es paguen |

### Les de l'edge

- **El runtime és un subconjunt**: ni `fs`, ni sockets TCP, ni paquets natius d'npm
- **128 MB i CPU comptada**: res de feina pesada
- **La latència de les dades** se't menja el guany *(diapositiva 12)*
- **Aïllament més feble**: procés compartit, no maquinari
- **I la crítica més dura: el sector ha fet marxa enrere.** Vercel ha **retirat
  les Edge Functions** com a producte, la seva documentació **recomana migrar
  d'edge a Node.js** *«for improved performance and reliability»*, i des de
  **Next.js 16.3** `runtime = 'edge'` **ja no s'accepta**: les rutes corren a
  Node

*Orador: Marc · 0:50*

> **El que es diu:** l'última fila no és opinió nostra, és el que han fet. Quan
> la plataforma que més va empènyer les funcions a l'edge et diu que migris cap
> enrere, val la pena preguntar-se per què. La resposta és la diapositiva 12.

---

## Diapositiva 15 · Quan fer servir cadascun

| Si… | Tria |
| --- | --- |
| Trànsit irregular, puntual o imprevisible | **FaaS regional** |
| Feina dirigida per esdeveniments: cues, fitxers, webhooks, cron | **FaaS regional** |
| Necessites llenguatge sencer, molta memòria o estones llargues | **FaaS regional** |
| Treballes molt amb la base de dades | **FaaS regional**, a la regió de la BD |
| Decisions de **vora**: redirigir, autenticar, triar variant A/B, reescriure capçaleres, triar la clau de cache | **Edge** |
| Volums enormes de feina diminuta | **Edge** |
| Trànsit constant i previsible 24×7 | **Res d'això.** Una màquina o un contenidor encesos |

**Banda de reclam:** La regla d'una línia: **a l'edge, el que es pot decidir
mirant només la petició. A la regió, el que necessita les dades.**

*Orador: Marc · 0:35*

---

## Diapositiva 16 · Conclusions i valoració

**Les dues frases:**

> Serverless canvia la màquina per la funció: ho paga amb **l'arrencada en fred**
> i amb **no poder guardar estat**.
> L'edge canvia **el runtime sencer** per no arrencar mai: ho paga amb **estar
> lluny de les dades**.

### La nostra recomanació

Comenceu **regional, a la regió de la base de dades**. Pugeu a l'edge **només el
que decideix sense consultar dades**. I si el trànsit és constant i previsible,
plantegeu-vos si tocava serverless.

### El que ens ha sorprès

**La solució oficial al problema de l'edge és deixar de córrer a l'edge.** Smart
Placement treu la funció del PoP i la posa al costat de la base de dades. La
indústria va trigar tres anys a descobrir que **la latència que importa no és la
del primer salt, és la de les dades**.

### La nostra predicció

Dues coses que ja estan passant:

1. **La facturació convergeix cap al temps de CPU.** Cloudflare Workers, Vercel
   Fluid i les **Lambda Web Functions** (octubre de 2026) cobren CPU i no
   rellotge. L'espera d'I/O deixa de pagar-se, i amb això desapareix el parany
   de costos més gros del model.
2. **L'edge no mor: s'especialitza.** Es queda amb el que sempre li va bé
   —decisions de vora i personalització de la cache— i deixa l'aplicació a les
   funcions regionals, cada cop amb entorns més duradors i amb més peticions
   concurrents per entorn.

*Orador: Marc · 0:50*

---

## Diapositiva 17 · Referències

**Documentació oficial**

- AWS — *AWS Lambda Pricing*; *Lambda quotas*; *Improving startup performance
  with Lambda SnapStart*; *AWS Lambda Web Functions* (octubre de 2026)
- AWS — *Differences between CloudFront Functions and Lambda@Edge*; *Amazon
  CloudFront Quotas*
- Cloudflare — *Workers · Pricing*; *Workers · Limits*; *Workers ·
  Configuration · Placement*
- Cloudflare — *Announcing Workers Smart Placement* (blog d'enginyeria)
- Vercel — *Edge Runtime*; *Edge Functions (Deprecated)*; *Edge Middleware and
  Edge Functions are now powered by Vercel Functions* (changelog)
- Next.js — *Edge Runtime Deprecated* (`nextjs.org/docs/messages/edge-runtime-deprecated`)

**Acadèmic**

- *New Kids: An Architecture and Performance Investigation of Second-Generation
  Serverless Platforms* — arXiv. D'aquí surt la formulació del fred
  *percebut* contra TLS

**Assignatura**

- ASW — tema 3, diapositiva 35 (models de servei: FaaS entre PaaS i SaaS) i
  diapositiva 25 (la CDN pot executar *edge functions*)

*No es parla · 0:00*

---

## Diapositiva 18 · Distribució de tasques

| Membre | Preparació | Exposició |
| --- | --- | --- |
| **Alex Blanco** | Recerca de la cronologia de les dues columnes i de fonts; muntatge i maquetació de les transparències | Introducció i evolució |
| **Simona Duelt** | Estudi del model FaaS i del cicle de vida; exemples de codi provats a Lambda i a Workers | El model FaaS i les arrencades en fred |
| **Raúl Guasch** | Preus oficials dels dos proveïdors, verificació de les quotes i càlcul de l'exemple de cost | Mitigacions i model de costos |
| **Jan Santaliestra** | Comparativa regional/edge, microVM contra isolate, i el cas de Smart Placement | Regionals contra edge |
| **Marc Planas** | Punts forts i febles, recerca de la retirada de les Edge Functions, conclusions i revisió final | Valoració i conclusions |

---

# Annexos (no van al deck)

## A · Repartiment i temps

| # | Diapositiva | Orador | Temps | Acumulat |
| --- | --- | --- | --- | --- |
| 1 | Portada | Alex | 0:30 | 0:30 |
| 2 | Què és, i per què cal | Alex | 1:00 | 1:30 |
| 3 | Com hi hem arribat | Alex | 1:00 | 2:30 |
| 4 | El model FaaS | Simona | 1:15 | 3:45 |
| 5 | Exemples de codi | Simona | 1:00 | 4:45 |
| 6 | Arrencades en fred | Simona | 1:00 | 5:45 |
| 7 | Com es combaten | Raúl | 1:00 | 6:45 |
| 8 | El model de costos | Raúl | 1:00 | 7:45 |
| 9 | Quan surt car | Raúl | 0:45 | 8:30 |
| 10 | Regionals vs edge | Jan | 1:00 | 9:30 |
| 11 | microVM contra isolate | Jan | 0:50 | 10:20 |
| 12 | El parany de les dades | Jan | 0:50 | 11:10 |
| 13 | Punts forts | Marc | 0:40 | 11:50 |
| 14 | Punts febles i crítiques | Marc | 0:50 | 12:40 |
| 15 | Quan fer servir cadascun | Marc | 0:35 | 13:15 |
| 16 | Conclusions i valoració | Marc | 0:50 | **14:05** |
| 17 | Referències | — | — | — |
| 18 | Distribució de tasques | — | — | — |

**Frases de relleu**

- Alex → Simona: *«…i si la unitat és la funció, cal veure com s'executa de
  debò. Simona.»*
- Simona → Raúl: *«…aquests són els mil·lisegons que es perden. Ara, què costen.
  Raúl.»*
- Raúl → Jan: *«…i tot això és a una regió. Què passa si el portem arreu? Jan.»*
- Jan → Marc: *«…amb això sobre la taula, fem balanç. Marc.»*

**Nota sobre la rúbrica:** el criteri d'excel·lència d'exposició oral és **«un
màxim de dos alumnes han exposat oralment»**. Amb cinc oradors aquest criteri no
se satisfà (és 1 dels 7 de l'apartat del 25%). Si el voleu complir, el
repartiment natural és **Simona les diapositives 1-9** (7:45) i **Jan les 10-16**
(6:20), amb els altres tres a preparació; la taula de la diapositiva 18 es
manté igual, canviant la columna *Exposició*.

## B · Preguntes que et poden fer

**«Serverless és més barat?»**
No sempre. És **proporcional**. Guanya amb trànsit irregular i amb pics; perd amb
trànsit constant, on una màquina encesa és molt més barata. El punt de creuament
depèn de memòria, durada i volum.

**«Com es manté una sessió si no hi ha estat?»**
No es manté a la funció: va fora. Un magatzem de clau-valor, una cache o un token
signat al client. Enllaça amb el **state maintenance** del tema 3: aquí no cal
*session affinity* perquè **cap entorn és "el teu"**.

**«Si l'edge no té arrencada en fred, per què no ho posem tot a l'edge?»**
Per tres coses: el runtime és un subconjunt (ni fitxers, ni sockets TCP, ni
paquets natius), la memòria i la CPU són petites, i sobretot **les dades són
lluny**. És la diapositiva 12.

**«Quina diferència hi ha entre FaaS i PaaS?»**
A PaaS desplegues **una aplicació que viu**; a FaaS, **una funció que es
convoca**. A PaaS tries quantes instàncies vols; a FaaS no hi ha instàncies a
triar, i poden ser zero. Al mapa del tema 3, FaaS és just **per damunt** de PaaS.

**«Això no és CaaS amb un altre nom?»**
No. A CaaS la unitat és **una imatge de contenidor que has construït tu**, i
decideixes rèpliques. A FaaS la unitat és **el handler**, i l'empaquetatge és del
proveïdor. CaaS va entre IaaS i PaaS; FaaS entre PaaS i SaaS.

**«Provisioned concurrency no és trair la idea?»**
Sí, i val la pena dir-ho obertament: és pagar per capacitat encesa, que és el que
serverless prometia evitar. És el reconeixement que per a camins crítics de
latència el model pur no arriba.

**«Per què Cloudflare cobra CPU i AWS cobrava rellotge?»**
Perquè el model d'aïllament ho permet. Un isolate no reserva una màquina: mentre
espera I/O, el procés atén altres isolates, així que l'espera no té cost per al
proveïdor. Amb una microVM dedicada, l'espera **ocupa** la microVM. Que les
Lambda Web Functions hagin passat a CPU indica que han canviat també el model
d'execució: **fins a 128 peticions concurrents per entorn**.

**«L'edge és mort, doncs?»**
No: s'ha especialitzat. Com a lloc on posar *l'aplicació* ha reculat. Com a lloc
on prendre **decisions de vora** —redirigir, autenticar, triar variant, triar
clau de cache— és exactament l'eina adequada, i això no ha canviat.

## C · Xifres a reverificar el dia abans

Els preus i les quotes es mouen. Abans de presentar, confirmeu a les pàgines
oficials:

1. **Lambda**: $0,20/M peticions i $0,0000166667/GB-s, i el preu d'Arm
2. **Lambda**: el timeout màxim. La pàgina de quotes actual diu **1.800 s (30
   min)**; hi ha pàgines d'AWS que encara diuen 900 s (15 min), que és la xifra
   antiga o d'un context més estret. **Si us pregunten, digueu 30 minuts i que
   abans eren 15**
3. **Cloudflare**: els $5/mes, els 10 M de peticions i els 30 M de CPU-ms inclosos
4. **Lambda@Edge**: el timeout. La pàgina de quotes actual diu **30 s**; hi ha
   entrades de blog antigues d'AWS amb 1 s i 5 s per a esdeveniments de *viewer*
5. Les xifres d'arrencada en fred de la diapositiva 6 són **de tercers**. Al deck
   van etiquetades com a ordres de magnitud, no com a mesures nostres
