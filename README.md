# CoatiPay — daemon del nodeit

El programa que liquida pagos en la red CoatiPay. Recibe autorizaciones
**ERC-3009** firmadas por los pagadores, las presenta on-chain pagando el gas, y
gana el **1.05% de cada pago que liquida**, en USDC.

**Apache-2.0** · cualquiera puede correrlo · sin whitelist.

---

## Cómo te autentica la red

No hay secreto compartido ni alta que aprobar. El daemon **firma cada llamada
con la llave del operador** —la misma con la que te registraste on-chain— y el
API recupera tu dirección de esa firma y la comprueba contra `NodeRegistry`.

```
tu daemon                          el API
    │  firma con NODE_OPERATOR_PRIVATE_KEY:
    │  canal (v3), hora, nonce de un solo uso,
    │  método, ruta y hash del cuerpo
    ├──────────────────────────────────▶
    │                                  ¿habla su versión del canal?
    │                                  recupera la dirección de la firma
    │                                  ¿está en NodeRegistry?  ¿activa?
    │                                  ¿stake ≥ mínimo?
    │                                  ¿fuera de la lista negra de USDC?
    │                                  ¿el nonce no se había usado?
    │                                          │
    ◀──────────────────────────────────────────┘
```

Tu identidad **se demuestra, no se declara**. No puedes actuar como otro
operador porque no puedes firmar con su llave — y nadie puede actuar como tú.
Una petición capturada tampoco sirve de nada: el nonce vale una sola vez y la
firma cubre el método y la ruta.

---

## Requisitos

| Recurso | Mínimo | Recomendado |
|---|---|---|
| CPU · RAM | 1 vCPU · 512 MB | 2 vCPU · 2 GB |
| Disco | 10 GB SSD | 50 GB SSD |
| Uptime | 99% | 99.9% |
| Stake | 40 USDC (testnet) · 100 USDC (mainnet) | más |
| RPC de Base | público | dedicado + respaldos |
| ETH para gas | sí — tú pagas el gas de cada liquidación | |
| Node.js (sin Docker) | 22.9 | 22 LTS más reciente |

Necesitas además un **endpoint HTTPS público** apuntando al daemon.

---

## Ponerlo a correr

### 1. Regístrate on-chain

El registro **no tiene permisos ni whitelist**. Desde tu wallet de operador:

```solidity
USDC.approve(StakeManager, 40_000_000)   // 40 USDC (testnet)
StakeManager.deposit(40_000_000)
NodeRegistry.register("https://nodeit.tudominio.com")
```

`register()` **no transfiere USDC por ti**: comprueba que ya tengas el stake
depositado. Direcciones canónicas en
[`coatipay-protocol`](https://github.com/lacasoft/coatipay-protocol/blob/master/contracts/deployments/sepolia.json).

### 2. Levanta el daemon

```bash
cp .env.example .env    # rellena tu llave y tu endpoint
npm install && npm run build && npm start    # npm start lee el .env
```

O con Docker:

```bash
docker run -d --name coatipay-node \
  -p 4000:4000 -v coatipay_node_data:/data \
  --env-file .env \
  ghcr.io/lacasoft/node:0.3.0
```

Para actualizar, cambia `0.3.0` por la [última versión publicada](https://github.com/users/lacasoft/packages/container/package/node) y vuelve a
crear el contenedor: los datos siguen en el volumen.

### 3. Comprueba

```bash
curl https://nodeit.tudominio.com/health
```

Debe responder `status: ok`, `settler: running` y `api: ok`. Aparecerás en
`GET /v1/nodes` del API.

El campo `api` dice si el API te deja trabajar:

| `api` | Qué significa |
|---|---|
| `ok` | El API acepta tus llamadas |
| `rejected` | Te responde 403: no estás registrado y activo, tu stake no alcanza el mínimo, tu dirección está en la lista negra de USDC (la plataforma no reparte trabajo a una dirección que el emisor bloqueó), o la hora de tu máquina va desfasada |
| `incompatible` | El API habla otra versión del canal que tu daemon. El log dice cuál habla cada uno; lo habitual es actualizar la imagen |
| `down` | No responde |

Con `rejected`, `incompatible` o `down`, `status` es `down` aunque el proceso siga vivo.

Antes de aceptar trabajo, el daemon comprueba contra la cadena que cada RPC
sirve la red de `CHAIN`, que `SETTLEMENT_HUB_ADDRESS` es un SettlementHub de esa
red con su USDC, y que tu operador está activo en el registro. Si algo no
cuadra, **no arranca**, y el log dice qué variable revisar. Si la cadena no
responde, espera y lo vuelve a intentar.

---

## Cuánto ganas, y qué arriesgas

De cada pago que liquidas te llevas el **1.05%** (el 70% de la comisión del
protocolo, que es del 1.5%), en USDC. El hub te lo **acredita** en la misma
transacción del pago
([ADR-009](https://github.com/lacasoft/coatipay-protocol/blob/master/audits/adr/009-una-parte-que-falla-no-detiene-a-las-demas.md)),
y el daemon lo cobra solo con `claim()` cuando lo acumulado pasa de
`FEE_CLAIM_MIN_AMOUNT` (1 USDC por defecto). También puedes cobrarlo a mano,
`cast send $SETTLEMENT_HUB_ADDRESS "claim()"`: funciona incluso con el hub en
pausa, y solo puede salir hacia tu dirección.

Pagas el **gas** de cada liquidación. Por eso el daemon **rechaza pagos
demasiado pequeños**: liquidar por debajo del coste sería perder dinero. Ese
umbral se escala solo con el gas en vivo (ver `MIN_PAYMENT_AMOUNT`).

Tu **stake es tu credencial**: te da entrada al registro y es lo que impide que
alguien levante mil nodos sin coste. **Nadie puede confiscarlo** —ni siquiera el
guardian— y lo recuperas con un retiro que tarda 7 días, también con los
contratos en pausa. Si lo retiras por debajo del mínimo, **el API deja de darte
trabajo** aunque sigas registrado. El mínimo no cambia por sorpresa: el guardian
solo puede cambiarlo con 7 días de aviso on-chain.

---

## Qué hace por dentro

| Servicio | Responsabilidad |
|---|---|
| **Preflight** | Al arrancar comprueba, contra la cadena, que cada RPC sirve la red de `CHAIN`, que el hub configurado es un SettlementHub de esa red con su USDC, y que tu operador está activo en el registro. Si no, no arranca, y dice por qué |
| **Settler** | Toma autorizaciones de la cola y las liquida on-chain. Si el pagador usa un Coinbase Smart Wallet aún sin desplegar, lo despliega primero, y **solo** llama a `createAccount` en las fábricas de Coinbase: cualquier otra llamada que venga en la firma se rechaza sin enviar nada |
| **Cobro de la comisión** | Cada hora mira cuánto te ha acreditado el hub y, si pasa de `FEE_CLAIM_MIN_AMOUNT`, lo cobra con `claim()`. Si defines `TREASURY_CLAIM_MIN_AMOUNT` (opcional, apagado por defecto), lleva también a la tesorería su comisión con `claimFor`: el dinero solo puede ir a la tesorería, y el gas lo pagas tú |
| **Health** | Expone `/health` con el estado de cada subsistema: gas, RPC, settler y si el API te acepta |

El nodo **no vigila eventos ni informa de qué se pagó**: eso lo lee la API
directamente de la cadena, y no aceptaría la palabra de un nodo
([ADR-007](https://github.com/lacasoft/coatipay-protocol/blob/master/audits/adr/007-liquidaciones-leidas-de-la-cadena.md)).
Tu trabajo es liquidar; que el comercio se entere es cosa de la API.

Lo único que el nodo sí le cuenta a la API, al enviar cada transacción de pago,
es **su hash y qué autorizaciones paga** (`POST /v1/internal/authorizations/broadcast`).
Sirve solo para medir cuánto tarda un pago (autorización → envío → final):
la API anota su propia hora, no cambia el estado de nada, y solo acepta el aviso
de quien tomó esas autorizaciones. El nodo no lo espera ni lo reintenta: si
se pierde, la liquidación sigue igual.

Varios nodeits pueden trabajar a la vez: la cola usa `FOR UPDATE SKIP LOCKED`,
así que nunca dos toman la misma autorización.

---

## Desarrollo

```bash
npm install
npm test
npm run typecheck
npm run dev       # recarga en caliente
```

## Enlaces

- [`coatipay-protocol`](https://github.com/lacasoft/coatipay-protocol) — contratos, especificación y economía
- [SDKs](https://github.com/lacasoft/coatipay-protocol#sdks) — para integrar pagos, no para operar un nodo

## Contribuir y seguridad

Lee [CONTRIBUTING.md](CONTRIBUTING.md). Para vulnerabilidades **no abras un
issue**: escribe a **security@coatipay.com** ([SECURITY.md](SECURITY.md)).

Issues y PRs en **español o inglés**.

## Licencia

Apache-2.0 — ver [LICENSE](LICENSE).
