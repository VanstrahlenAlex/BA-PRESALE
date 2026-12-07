# CLAUDE.md — BA-PRESALE (Presale por fases en EVM)

Fuente única de verdad de la **arquitectura** de este repositorio, documentada con el **modelo C4** (Simon Brown): Contexto → Contenedores → Componentes → Código, más vistas dinámica y de despliegue.

> Estado verificado el 2026-12-06 por lectura estática. **No se ejecutó `forge`** (no está en el PATH de la sesión de análisis): todo lo que diga "compila" o "pasa" es **no verificado** salvo que se indique.

## 0. Resumen

| Dato | Valor |
|---|---|
| Qué es | Contrato de preventa por fases: compra de un token ERC-20 con USDT, USDC o ETH; reclamo posterior al cierre |
| Stack | Solidity `0.8.35` (pin exacto) · Foundry · OpenZeppelin `v5.6.1` · forge-std `v1.16.2` (submódulos git) |
| Contratos | [src/Presale.sol](src/Presale.sol) (161 LOC) · [src/interfaces/I_Aggregator.sol](src/interfaces/I_Aggregator.sol) (17 LOC) |
| Tests | [test/Presale.t.sol](test/Presale.t.sol): 1 test (`testDeploy`). **Sin evidencia de que compile** (ver §9) |
| Scripts de despliegue | `script/` está **vacío** |
| CI | [.github/workflows/test.yml](.github/workflows/test.yml): `forge fmt --check` → `forge build --sizes` → `forge test -vvv` |
| Remoto | `github.com/VanstrahlenAlex/BA-PRESALE` (público) |
| Auditoría | Ninguna. **No usar con valor real** |

### Comandos

```shell
forge build            # compila (solc 0.8.35)
forge test -vvv        # tests
forge fmt --check      # el CI lo exige
forge snapshot         # gas
git submodule update --init --recursive   # si lib/ está vacío
```

### Convenciones del repo

- Pragma fijo `0.8.35`. Imports hoy relativos (`../lib/openzeppelin-contracts/...`); objetivo: remappings (`@openzeppelin/`, `forge-std/`).
- Parámetros con guion bajo final (`amount_`), indentación con **tabs**, comentarios en español. `forge fmt` por defecto usa 4 espacios: ver §9 (CI).
- No tocar `lib/`. `docs/` está en `.gitignore`: la documentación de estrategia personal es **local**, no se publica.

---

## 1. C4 — Nivel 1: Contexto del sistema

*¿Qué es el sistema, quién lo usa y con qué se integra?*

```mermaid
flowchart TB
    buyer(["👤 Comprador / Inversor<br/>[Persona]<br/>Compra tokens con USDT, USDC o ETH y los reclama al cierre"])
    owner(["👤 Owner / Admin del proyecto<br/>[Persona]<br/>Blacklist, retiros de emergencia"])

    presale["<b>Presale System</b><br/>[Sistema de software · EVM]<br/>Vende el token por fases de precio<br/>y custodia los tokens hasta el claim"]

    feed["Chainlink ETH/USD Data Feed<br/>[Sistema externo · on-chain]<br/>Precio de ETH en USD (8 decimales)"]
    stable["USDT / USDC<br/>[Sistema externo · ERC-20]<br/>Medios de pago estables"]
    saletoken["Sale Token<br/>[Sistema externo · ERC-20]<br/>Token que se vende (18 decimales)"]
    treasury["Funds Receiver<br/>[Sistema externo · wallet/multisig]<br/>Recibe los fondos de cada compra"]
    dapp["Frontend dApp<br/>[NO existe en este repo]<br/>Futuro: UI de compra"]

    buyer -->|"approve + buyWithStable / buyWithEther / claim"| presale
    owner -->|"blackList, emergencyWithdraw"| presale
    dapp -.->|"JSON-RPC (planificado)"| presale
    presale -->|"latestRoundData()"| feed
    presale -->|"safeTransferFrom(comprador → receiver)"| stable
    presale -->|"safeTransferFrom en constructor, safeTransfer en claim"| saletoken
    presale -->|"ETH vía call{value}"| treasury

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef ext fill:#999,stroke:#6b6b6b,color:#fff
    classDef future fill:#eee,stroke:#999,color:#555,stroke-dasharray:4
    class buyer,owner person
    class presale system
    class feed,stable,saletoken,treasury ext
    class dapp future
```

**Supuestos de confianza (nivel 1)**

| Actor | Confianza requerida | Por qué importa |
|---|---|---|
| Owner | **Alta** — puede retirar *cualquier* ERC-20, incluido el token de venta que respalda los saldos (`emergencyERC20Withdraw`) | Riesgo de centralización; no hay timelock ni multisig impuesto |
| Chainlink feed | Media — se lee sin validar frescura (`updatedAt`) | Precio obsoleto ⇒ ETH mal valorado |
| Funds Receiver | Alta — recibe ETH con `call` y todo el gas | Un receiver malicioso/contrato puede reentrar (el estado ya está actualizado: CEI) |
| USDT/USDC | Media — se asume ERC-20 estándar sin comisión por transferencia | Tokens con fee romperían la contabilidad |

---

## 2. C4 — Nivel 2: Contenedores

*Contenedor = unidad desplegable/ejecutable. Aquí hay un contenedor on-chain propio y varios dependientes.*

```mermaid
flowchart TB
    subgraph chain["Cadena EVM (Anvil 31337 · Sepolia · L1/L2 objetivo)"]
        presale["<b>Presale</b><br/>[Contrato Solidity 0.8.35]<br/>Lógica de fases, compra, claim, admin.<br/>Storage propio: phases, totalSold, balances"]
        feed["<b>AggregatorV3 (ETH/USD)</b><br/>[Contrato Chainlink]<br/>vía interfaz IAggregator"]
        stable["<b>USDT · USDC</b><br/>[ERC-20 externos]"]
        saletoken["<b>Sale Token</b><br/>[ERC-20 externo]"]
    end

    subgraph dev["Entorno de desarrollo (off-chain)"]
        foundry["<b>Foundry</b><br/>[forge · anvil · cast]<br/>build, test, fmt, snapshot"]
        libs["<b>lib/</b><br/>[submódulos git]<br/>OpenZeppelin 5.6.1 · forge-std 1.16.2"]
    end

    ci["<b>GitHub Actions CI</b><br/>[workflow test.yml]<br/>fmt → build --sizes → test -vvv"]
    dapp["Frontend dApp<br/>[PENDIENTE — no existe]"]
    deploy["Scripts de despliegue<br/>[PENDIENTE — script/ vacío]"]

    foundry -->|"compila e importa"| libs
    foundry -->|"build + test"| presale
    ci -->|"ejecuta"| foundry
    deploy -.->|"forge script --broadcast"| presale
    dapp -.->|"JSON-RPC"| presale
    presale -->|"latestRoundData()"| feed
    presale -->|"transferFrom (pago)"| stable
    presale -->|"transferFrom / transfer"| saletoken

    classDef own fill:#1168bd,stroke:#0b4884,color:#fff
    classDef ext fill:#999,stroke:#6b6b6b,color:#fff
    classDef todo fill:#eee,stroke:#999,color:#555,stroke-dasharray:4
    class presale,foundry,ci own
    class feed,stable,saletoken,libs ext
    class dapp,deploy todo
```

**Decisiones de contenedor ya tomadas (implícitas en el código)**

- Un único contrato monolítico, **sin proxy** (inmutable). Cualquier bug es permanente: justifica más tests antes de desplegar.
- Direcciones de USDT/USDC/feed/receiver **inyectadas en el constructor** ⇒ el mismo bytecode sirve para varias cadenas (apto para el escenario "multi-chain").
- Los decimales del medio de pago se leen en runtime con `IERC20Metadata.decimals()` ⇒ soporta USDT/USDC de 6 decimales (Ethereum) y de 18 (p. ej. BNB Chain).

---

## 3. C4 — Nivel 3: Componentes del contenedor `Presale`

```mermaid
flowchart LR
    subgraph presale["Presale.sol"]
        init["<b>Inicialización</b><br/>constructor<br/>Valida tiempos y deposita maxSellingAmount"]
        acl["<b>Control de acceso</b><br/>Ownable (OZ)<br/>onlyOwner"]
        bl["<b>Blacklist</b><br/>blackList / unBlackList<br/>mapping isBlackListed"]
        phase["<b>Motor de fases</b><br/>phases[3][3] + currentPhase<br/>checkCurrentPhase (private)"]
        stable["<b>Compra con stable</b><br/>buyWithStable(token, amount)"]
        eth["<b>Compra con ETH</b><br/>buyWithEther() payable<br/>getEtherPrice()"]
        acct["<b>Contabilidad</b><br/>totalSold · userTokenBalance"]
        claim["<b>Claim</b><br/>claim()"]
        emerg["<b>Emergencia</b><br/>emergencyERC20Withdraw<br/>emergencyETHWithdraw"]
    end

    safe["SafeERC20 (OZ)"]
    meta["IERC20Metadata (OZ)"]
    agg["IAggregator<br/>I_Aggregator.sol"]

    init --> acl
    stable --> bl
    eth --> bl
    stable --> phase
    eth --> phase
    stable --> acct
    eth --> acct
    claim --> acct
    stable --> safe
    stable --> meta
    claim --> safe
    emerg --> safe
    emerg --> acl
    bl --> acl
    eth --> agg
```

| Componente | Responsabilidad | Símbolos | Líneas |
|---|---|---|---|
| Inicialización | Guarda configuración, exige `ending > starting`, pull de `maxSellingAmount` del deployer | `constructor` | [32-45](src/Presale.sol#L32-L45) |
| Control de acceso | Propiedad del contrato (`Ownable(msg.sender)`) | `onlyOwner` | [11](src/Presale.sol#L11) |
| Blacklist | Bloquea compras de direcciones concretas | `blackList`, `unBlackList`, `isBlackListed` | [57-63](src/Presale.sol#L57-L63) |
| Motor de fases | Avanza `currentPhase` por cupo o por tiempo | `checkCurrentPhase`, `phases`, `currentPhase` | [65-73](src/Presale.sol#L65-L73) |
| Compra stable | Convierte monto a tokens y cobra al comprador hacia el receiver | `buyWithStable` | [81-104](src/Presale.sol#L81-L104) |
| Compra ETH | Convierte ETH→USD→tokens y reenvía ETH al receiver | `buyWithEther`, `getEtherPrice` | [106-149](src/Presale.sol#L106-L149) |
| Contabilidad | Total vendido (interno) y saldo reclamable por usuario | `totalSold`, `userTokenBalance` | [25-28](src/Presale.sol#L25-L28) |
| Claim | Tras `endingTime`, entrega los tokens acumulados | `claim` | [130-138](src/Presale.sol#L130-L138) |
| Emergencia | Retiro owner de cualquier ERC-20 y de ETH | `emergencyERC20Withdraw`, `emergencyETHWithdraw` | [151-159](src/Presale.sol#L151-L159) |

---

## 4. C4 — Nivel 4: Código

### 4.1 Layout de storage (orden de declaración)

| Variable | Tipo | Visibilidad | Notas |
|---|---|---|---|
| `saleTokenAddress` | address | public | ERC-20 vendido |
| `usdtAddress`, `usdcAddress` | address | public | Únicos medios de pago stable aceptados |
| `fundsReceiverAddress` | address | public | Destino de fondos |
| `dataFeedAddress` | address | public | Feed ETH/USD |
| `maxSellingAmount` | uint256 | public | Cap total (18 dec) |
| `startingTime`, `endingTime` | uint256 | public | Ventana de venta (timestamp) |
| `phases` | uint256[][3] | public | `phases[i] = [cupoAcumulado, precioUSD6, finTiempo]`; getter `phases(i, j)` |
| `totalSold` | uint256 | **internal** (sin `public`) | No legible desde fuera; el test comentado lo intenta leer |
| `currentPhase` | uint256 | public | Índice válido: 0..2 |
| `isBlackListed` | mapping(address⇒bool) | public | |
| `userTokenBalance` | mapping(address⇒uint256) | public | Pendiente de claim |

### 4.2 Unidades y matemática (invariante de decimales)

- `phases[i][1]` = precio **USD por token con 6 decimales** (`50000` = 0,05 USD).
- Stable: `tokens(18d) = amount × 10^(18−dec) × 1e6 / precio6`. La rama `dec == 18` es redundante (equivale al caso general con `10^0`). `dec > 18` revierte por underflow.
- ETH: `price18 = latestRoundData().answer × 1e10` (asume feed de **8 decimales**, no lo lee de `decimals()`); `usd18 = msg.value × price18 / 1e18`; `tokens(18d) = usd18 × 1e6 / precio6`.
- Redondeo: división entera hacia abajo (siempre a favor del contrato).

### 4.3 Máquina de estados de fase (según el código **actual**)

```mermaid
stateDiagram-v2
    [*] --> NoIniciada
    NoIniciada --> Fase0: block.timestamp >= startingTime
    Fase0 --> Fase1: compra con totalSold+amount >= phases[0][0]  ∨  ts >= phases[0][2]
    Fase1 --> Fase2: idem con phases[1]
    Fase2 --> Fase3_INVALIDA: ⚠ incrementa a 3 → phases[3] fuera de rango
    Fase3_INVALIDA --> [*]: toda compra posterior revierte (Panic 0x32)
    Fase2 --> Cerrada: block.timestamp > endingTime
    Cerrada --> [*]: claim() habilitado
```

El diseño *pretendido* es 3 fases (0, 1, 2) y cierre por tiempo/cupo; ver defecto **D1** (§9).

### 4.4 Funciones externas

| Función | Acceso | Pre-condiciones | Efectos | Evento |
|---|---|---|---|---|
| `buyWithStable(token, amount)` | público | no blacklist; ventana abierta; token ∈ {USDT, USDC} | calcula tokens, `checkCurrentPhase`, `totalSold += `, `≤ max`, saldo +=, **luego** `safeTransferFrom` al receiver | `TokenBuy(user, amount_)` ⚠ monto *pagado* |
| `buyWithEther()` | payable | no blacklist; ventana abierta; precio > 0 | idem con precio ETH; `call{value}` al receiver | `TokenBuy(user, tokens)` ⚠ monto *recibido* |
| `claim()` | público | `block.timestamp > endingTime` | `delete` saldo y `safeTransfer` (CEI correcto) | ninguno |
| `blackList / unBlackList` | owner | — | marca/desmarca | ninguno |
| `emergencyERC20Withdraw(token, amount)` | owner | — | transfiere al owner (**incluye sale token**) | ninguno |
| `emergencyETHWithdraw()` | owner | — | envía todo el ETH al owner | ninguno |
| `getEtherPrice()` | view | `answer > 0` | `answer × 1e10` | — |

---

## 5. Vistas dinámicas (flujos clave)

### 5.1 Compra con stablecoin

```mermaid
sequenceDiagram
    actor B as Comprador
    participant P as Presale
    participant S as USDT/USDC
    participant R as Funds Receiver
    B->>S: approve(Presale, amount)
    B->>P: buyWithStable(token, amount)
    P->>P: require(!blacklist, ventana, token válido)
    P->>S: decimals()
    P->>P: tokens = amount·10^(18-dec)·1e6 / precio[fase]
    P->>P: checkCurrentPhase(tokens) — avanza fase DESPUÉS de fijar precio
    P->>P: totalSold += tokens; require(≤ max); balance[B] += tokens
    P->>S: safeTransferFrom(B, R, amount)
    P-->>B: emit TokenBuy(B, amount)
```

### 5.2 Compra con ETH

```mermaid
sequenceDiagram
    actor B as Comprador
    participant P as Presale
    participant F as Chainlink Feed
    participant R as Funds Receiver
    B->>P: buyWithEther{value: v}()
    P->>F: latestRoundData()
    F-->>P: answer (sin validar updatedAt)
    P->>P: usd = v·answer·1e10/1e18; tokens = usd·1e6/precio[fase]
    P->>P: checkCurrentPhase(tokens) ×2 (⚠ llamada duplicada)
    P->>P: totalSold += tokens; balance[B] += tokens
    P->>R: call{value: v}("")
    P-->>B: emit TokenBuy(B, tokens)
```

### 5.3 Ciclo de vida

```mermaid
sequenceDiagram
    actor O as Owner
    participant T as Sale Token
    participant P as Presale
    actor B as Compradores
    O->>T: approve(Presale, maxSellingAmount)
    O->>P: deploy(constructor)  — pull de tokens
    B->>P: compras (startingTime ≤ t ≤ endingTime)
    Note over P: t > endingTime
    B->>P: claim()
    P->>T: safeTransfer(B, saldo)
    Note over O,P: Tokens no vendidos quedan atrapados salvo emergencyERC20Withdraw
```

---

## 6. Vista de despliegue

| Entorno | Chain ID | Estado | Notas |
|---|---|---|---|
| Local | 31337 (Anvil) | Posible; **no hay script** | `forge script` pendiente |
| Testnet | 11155111 (Sepolia) | **No desplegado** (sin `broadcast/` en este repo) | Necesita mock/feed real de Sepolia |
| Mainnet / L2 | — | No desplegado | Prohibido hasta auditoría y corrección de §9 |

Orden de despliegue previsto: (1) desplegar/identificar Sale Token → (2) `approve(Presale, max)` desde el deployer → (3) deploy `Presale` con direcciones de la cadena objetivo → (4) transferir ownership a un multisig (`Ownable2Step` recomendado) → (5) verificar en el explorador.

---

## 7. Modelo de amenazas (resumen)

| Superficie | Amenaza | Estado |
|---|---|---|
| Fases | DoS por índice fuera de rango tras la fase 2 | **Abierto (D1)** |
| Precio ETH | Feed obsoleto / caído / sin chequeo de secuenciador en L2 | **Abierto (D4)** |
| Custodia | Owner retira tokens que respaldan saldos | **Abierto (D6)** |
| Reentrancia | ETH al receiver y `safeTransferFrom` | Mitigado por CEI (estado antes de la llamada); sin `ReentrancyGuard` |
| Overflow | Aritmética | Mitigado por Solidity ≥0.8 |
| Tokens raros | Fee-on-transfer, decimales >18 | Fuera de alcance / revierte |
| Front-running | Cambio de fase entre firma y minado | Aceptado; sin `minTokensOut` |

---

## 8. Decisiones de arquitectura (ADR resumidos)

| # | Decisión | Estado | Consecuencia |
|---|---|---|---|
| ADR-1 | Contrato único e inmutable, sin proxy | Vigente | Simple y auditable; sin parche posible |
| ADR-2 | Pull-claim tras el cierre (no entrega inmediata) | Vigente | Reduce riesgo de reentrancia en compra; obliga a esperar `endingTime` incluso si se agota el cupo |
| ADR-3 | Direcciones y fases inyectadas por constructor | Vigente | Multi-chain sin recompilar; exige validación de parámetros (hoy no hay) |
| ADR-4 | Precio por fase en USD con 6 decimales | Vigente | Alinea con USDT/USDC; ETH se convierte vía Chainlink |
| ADR-5 | `Ownable` simple | **Revisar** → `Ownable2Step` + multisig | Reduce riesgo de transferencia errónea |

---

## 9. Defectos conocidos (control de calidad — leer antes de tocar `src/`)

Hallazgos por **revisión estática** (no se ejecutó nada). Severidad orientativa.

| ID | Sev. | Defecto | Ubicación | Corrección propuesta |
|---|---|---|---|---|
| D1 | **Alta** | Precedencia `A \|\| (B && C)`: el guard `currentPhase < 3` solo cubre la condición de tiempo, y además `3` es inválido (hay índices 0..2). Al cruzar el cupo en la fase 2, `currentPhase` pasa a 3 y **todas las compras posteriores revierten** (`phases[3]`) | [67](src/Presale.sol#L67) | `if (currentPhase < phases.length - 1 && (cupo \|\| tiempo))`; considerar bucle `while` por si una compra salta varias fases |
| D2 | **Alta** | `buyWithEther` llama `checkCurrentPhase` **dos veces** (L113 y L116): puede saltar 2 fases en una compra | [113-116](src/Presale.sol#L113-L116) | Eliminar la llamada duplicada |
| D3 | Media | La fase se evalúa **después** de fijar el precio y se ignora el valor retornado ⇒ la compra que cruza el umbral se cobra a precio de la fase anterior; no se reparte entre fases | [89-92](src/Presale.sol#L89-L92), [112-113](src/Presale.sol#L112-L113) | Resolver fase primero y calcular con la fase resultante (o partir la compra) |
| D4 | **Alta** | `getEtherPrice` no valida `updatedAt` / `answeredInRound`, ni secuenciador L2; asume 8 decimales fijos | [141-149](src/Presale.sol#L141-L149) | `require(block.timestamp - updatedAt <= HEARTBEAT)`; leer `decimals()`; en L2 usar Sequencer Uptime Feed |
| D5 | Media | Constructor sin validar: direcciones cero, `phases_` (longitud interna, precio > 0, cupos crecientes), `maxSellingAmount > 0`, `startingTime` futuro | [32-45](src/Presale.sol#L32-L45) | Validaciones + custom errors |
| D6 | **Alta (confianza)** | `emergencyERC20Withdraw` permite sacar el sale token que respalda `userTokenBalance` | [151-153](src/Presale.sol#L151-L153) | Excluir `saleTokenAddress` salvo excedente (`balance − totalSold`); retirar sobrante solo tras el cierre |
| D7 | Baja | Evento `TokenBuy` inconsistente (monto pagado vs tokens recibidos), sin `indexed`, sin eventos en blacklist/claim/retiros | [30](src/Presale.sol#L30), [103](src/Presale.sol#L103), [127](src/Presale.sol#L127) | Un solo significado + `indexed user`; eventos admin |
| D8 | Baja | `totalSold` no es `public`; rama `decimals()==18` redundante; mensaje "Presale not started yet" se usa también cuando ya terminó; mezcla de strings ES/EN | [25](src/Presale.sol#L25), [84-90](src/Presale.sol#L84-L90) | Custom errors, visibilidad explícita |
| D9 | Baja | Sin `Pausable`, sin `nonReentrant`, sin monto mínimo (compras de 0 tokens pasan), `claim` con saldo 0 no revierte | varias | Añadir según política |
| T1 | **Alta (proceso)** | `test/Presale.t.sol`: el literal `phases_ = [[...4 filas...]]` no es asignable a `uint256[][3]` (probable error de compilación); el constructor hace `safeTransferFrom` sobre `address(0x1)` (sin código ⇒ revierte); `forge` nunca cacheó el test (`cache/` solo contiene `src/`) | [test/Presale.t.sol:29-38](test/Presale.t.sol#L29-L38) | Reescribir con `ERC20Mock`, `MockV3Aggregator`, `vm.warp`, suite completa |
| C1 | Media (proceso) | El CI corre `forge fmt --check`, pero el código usa tabs y espacios finales ⇒ **probable fallo de CI** (no verificado) | [.github/workflows/test.yml](.github/workflows/test.yml) | `forge fmt` y commitear, o fijar `[fmt] tab_width`/`style` en `foundry.toml` |

> Regla de trabajo: **no se corrige ningún defecto sin un test que lo reproduzca primero** (rojo → verde). Ver plan en `docs/05-plan-de-testing-presale.md` (local).

---

## 10. Estado de madurez y siguientes pasos (hoja de ruta técnica)

1. Entorno: instalar Foundry (`foundryup`) y confirmar `forge build`/`forge test` reales.
2. Reescribir tests (mocks de token y feed) y reproducir D1–D4 y D6.
3. Corregir D1–D9 con commits pequeños y mensajes `fix(...)`/`test(...)`.
4. `forge fmt`, `forge snapshot`, Slither, `forge coverage`.
5. Fuzz + invariantes: `totalSold ≤ maxSellingAmount`, `Σ userTokenBalance == totalSold`, `currentPhase ≤ 2`, `balance(token) ≥ Σ balances`.
6. Script de despliegue (`script/DeployPresale.s.sol`) + despliegue en Sepolia con feed real + verificación en explorador.
7. Reescribir este CLAUDE.md al terminar cada paso (sección §0 y §9).
