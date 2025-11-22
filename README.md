# KipuBankV3 🏦

Sistema bancario DeFi que acepta múltiples tokens y los convierte automáticamente a USDC usando Uniswap V2.

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características Principales](#características-principales)
- [Arquitectura](#arquitectura)
- [Mejoras de V2 a V3](#mejoras-de-v2-a-v3)
- [Instalación](#instalación)
- [Despliegue](#despliegue)
- [Uso](#uso)
- [Tests](#tests)
- [Decisiones de Diseño](#decisiones-de-diseño)
- [Seguridad](#seguridad)
- [Contrato Desplegado](#contrato-desplegado)

---

## 📖 Descripción

**KipuBankV3** es una aplicación DeFi avanzada que permite a los usuarios depositar cualquier token soportado por Uniswap V2 (ETH, WBTC, DAI, etc.) y recibir crédito en USDC automáticamente. El sistema gestiona balances en USDC, implementa límites de seguridad y utiliza oráculos de Chainlink para validación de precios.

### ✨ Características Principales

- ✅ **Multi-Token Support**: Acepta ETH nativo y cualquier ERC-20 con liquidez en Uniswap V2
- ✅ **Conversión Automática**: Swap automático a USDC usando Uniswap V2 Router
- ✅ **Protección de Slippage**: Máximo 3% de slippage por transacción
- ✅ **Límites Configurables**: 
  - Bank Cap global (límite total del sistema)
  - Límites diarios por usuario ($10k depósitos, $5k retiros)
  - Límites por transacción configurables por token
- ✅ **Sistema de Roles**: ADMIN, OPERATOR, RISK_MANAGER con permisos granulares
- ✅ **Oráculos Chainlink**: Validación de precios con protección contra datos obsoletos
- ✅ **Seguridad Robusta**: ReentrancyGuard, Pausable, AccessControl
- ✅ **Funciones de Emergencia**: Pausa y retiro de fondos en caso de emergencia

---

## 🏗️ Arquitectura

```
┌─────────────┐
│   Usuario   │
└──────┬──────┘
       │ 1. Deposita ETH/Token
       ▼
┌─────────────────────┐
│   KipuBankV3        │
│  ┌───────────────┐  │
│  │ Validaciones  │  │ 2. Verifica límites
│  └───────┬───────┘  │
│          │          │
│  ┌───────▼───────┐  │
│  │   Chainlink   │  │ 3. Valida precio
│  │  Price Feed   │  │
│  └───────┬───────┘  │
│          │          │
│  ┌───────▼───────┐  │
│  │  Uniswap V2   │  │ 4. Ejecuta swap
│  │    Router     │  │    Token → USDC
│  └───────┬───────┘  │
│          │          │
│  ┌───────▼───────┐  │
│  │  Acredita     │  │ 5. Actualiza balance
│  │   Balance     │  │    en USDC
│  └───────────────┘  │
└─────────────────────┘
```

### Flujo de Depósito

1. **Validación Inicial**: Verifica límites de depósito y bank cap
2. **Obtención de Precio**: Consulta Chainlink para validar precio del activo
3. **Transferencia**: Recibe tokens del usuario (ERC-20) o ETH nativo
4. **Swap en Uniswap V2**: Convierte automáticamente a USDC
5. **Protección de Slippage**: Valida que el output sea >= `minUSDCout`
6. **Acreditación**: Actualiza balance del usuario en USDC

---

## 🆙 Mejoras de V2 a V3

### KipuBankV2
- ❌ Solo soportaba tokens específicos pre-configurados
- ❌ Sin integración DeFi (swaps manuales)
- ❌ Límites estáticos
- ❌ Sin protección de slippage

### KipuBankV3 ✨
- ✅ **Soporte Universal**: Cualquier token con liquidez en Uniswap V2
- ✅ **Integración DeFi**: Swaps automáticos on-chain
- ✅ **Límites Dinámicos**: Configurables por rol RISK_MANAGER
- ✅ **Protección de Slippage**: Máximo 3% configurable
- ✅ **Routing Inteligente**: Path Token→WETH→USDC o directo Token→USDC
- ✅ **Estimación de Output**: Función `estimateUSDCOutput()` para preview
- ✅ **Eventos Detallados**: Tracking completo de swaps y operaciones

---

## 🚀 Instalación

### Requisitos Previos

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- Node.js >= 16
- Git

### Clonar el Repositorio

```bash
git clone https://github.com/TU_USUARIO/kipubank-v3.git
cd kipubank-v3
```

### Instalar Dependencias

```bash
forge install
```

### Configurar Variables de Entorno

Crea un archivo `.env`:

```bash
# Network
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_API_KEY
PRIVATE_KEY=your_private_key_here

# Etherscan (para verificación)
ETHERSCAN_API_KEY=your_etherscan_api_key
```

---

## 🔧 Despliegue

### Despliegue en Sepolia

```bash
forge script script/Deploy.s.sol:DeployKipuBankV3 \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify
```

### Despliegue Local (Anvil)

```bash
# Terminal 1: Iniciar Anvil
anvil

# Terminal 2: Desplegar
forge script script/Deploy.s.sol:DeployKipuBankV3 \
  --rpc-url http://localhost:8545 \
  --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80 \
  --broadcast
```

### Parámetros de Despliegue (Sepolia)

| Parámetro | Dirección | Descripción |
|-----------|-----------|-------------|
| `_admin` | Tu wallet | Administrador principal |
| `_usdc` | `0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238` | USDC en Sepolia |
| `_uniswapRouter` | `0xC532a74256D3Db42D0Bf7a0400fEFDbad7694008` | Uniswap V2 Router |
| `_ethUsdPriceFeed` | `0x694AA1769357215DE4FAC081bf1f309aDC325306` | Chainlink ETH/USD |
| `_globalBankCap` | `1000000000000` | 1M USDC (6 decimales) |

---

## 💡 Uso

### Interacción con el Contrato

#### 1. Depositar ETH

```solidity
// Depositar 0.1 ETH con protección de slippage (mínimo 200 USDC esperado)
kipuBank.depositETH{value: 0.1 ether}(200e6);
```

#### 2. Depositar Tokens ERC-20

```solidity
// Aprobar primero
IERC20(tokenAddress).approve(address(kipuBank), amount);

// Depositar con slippage protection
kipuBank.depositToken(tokenAddress, amount, minUSDCout);
```

#### 3. Retirar USDC

```solidity
// Retirar 1000 USDC
kipuBank.withdrawUSDC(1000e6);
```

#### 4. Consultar Balance

```solidity
uint256 balance = kipuBank.getUSDCBalance(userAddress);
```

#### 5. Estimar Output

```solidity
// Estimar cuánto USDC recibirás por 1 ETH
uint256 estimated = kipuBank.estimateUSDCOutput(address(0), 1 ether);
```

### Funciones Administrativas

#### Agregar Soporte para Nuevo Token

```solidity
// Solo OPERATOR_ROLE
kipuBank.supportToken(
    tokenAddress,
    withdrawalLimit,  // e.g., 10_000e18
    depositLimit,     // e.g., 50_000e18
    priceFeedAddress  // Chainlink price feed (opcional)
);
```

#### Actualizar Bank Cap

```solidity
// Solo ADMIN_ROLE
kipuBank.setGlobalBankCap(2_000_000e6); // 2M USDC
```

#### Pausa de Emergencia

```solidity
// Solo ADMIN_ROLE
kipuBank.emergencyPause();   // Pausar operaciones
kipuBank.emergencyUnpause(); // Reanudar
```

---

## 🧪 Tests

### Ejecutar Tests

```bash
# Todos los tests
forge test

# Tests con verbosidad
forge test -vvv

# Test específico
forge test --match-test testDepositETH

# Con coverage
forge coverage
```

### Tests Implementados

- ✅ `testDeployment`: Verificación de inicialización
- ✅ `testDepositETH`: Depósito de ETH y conversión a USDC
- ✅ `testDepositToken`: Depósito de tokens ERC-20
- ✅ `testWithdrawUSDC`: Retiro de USDC
- ✅ `testBankCapEnforcement`: Verificación de bank cap
- ✅ `testDailyLimits`: Límites diarios por usuario
- ✅ `testSlippageProtection`: Protección contra slippage
- ✅ `testEmergencyPause`: Funciones de emergencia
- ✅ `testRoleManagement`: Sistema de roles

---

## 🎯 Decisiones de Diseño

### 1. **Uniswap V2 sobre V3/V4**

**Razón**: Amplia adopción, liquidez probada y compatibilidad con Sepolia testnet.

**Trade-off**: V3 ofrece mejor eficiencia de capital con liquidez concentrada, pero V2 es más predecible y simple.

### 2. **Balances en USDC**

**Razón**: Simplifica contabilidad, reduce complejidad de valoración multi-asset y facilita reporting.

**Trade-off**: Usuario no puede mantener tokens originales en el sistema.

### 3. **Doble Validación de Precios (Chainlink + Uniswap)**

**Razón**: 
- **Chainlink**: Precios confiables para valoración
- **Uniswap**: Precio de ejecución real del swap

**Trade-off**: Mayor costo de gas, pero incrementa seguridad contra manipulación de precios.

### 4. **Sistema de Roles Granular**

**Razón**: Separación de responsabilidades y menor superficie de ataque.

- `ADMIN`: Operaciones críticas (pause, bank cap)
- `OPERATOR`: Configuración de tokens
- `RISK_MANAGER`: Ajuste de límites

**Trade-off**: Mayor complejidad en gestión de permisos.

### 5. **Límites Configurables**

**Razón**: Flexibilidad operativa para ajustar según condiciones de mercado.

**Trade-off**: Requiere governance activa.

### 6. **Routing Inteligente (Token→WETH→USDC)**

**Razón**: Maximiza éxito de swaps al usar pares con mayor liquidez.

```solidity
// Intenta primero: Token → WETH → USDC
// Si falla: Token → USDC (directo)
```

**Trade-off**: Mayor costo de gas en path de 3 saltos.

---

## 🔒 Seguridad

### Medidas Implementadas

1. **ReentrancyGuard**: Previene ataques de reentrada
2. **Checks-Effects-Interactions**: Patrón seguido en todas las funciones
3. **Pausable**: Sistema de pausa para emergencias
4. **Access Control**: Roles con permisos específicos
5. **Slippage Protection**: Máximo 3% de slippage
6. **Stale Price Protection**: Rechaza precios > 12 horas
7. **Input Validation**: Validación exhaustiva de parámetros

### Auditorías

⚠️ **Este contrato NO ha sido auditado profesionalmente.** No usar en producción con fondos reales.

### Recomendaciones para Producción

- [ ] Auditoría profesional por firma reconocida
- [ ] Programa de bug bounty
- [ ] Implementar timelock para cambios críticos
- [ ] Multi-sig para roles ADMIN
- [ ] Monitoring en tiempo real (Forta, Tenderly)
- [ ] Circuit breakers adicionales

---

## 📍 Contrato Desplegado

### Sepolia Testnet

- **Dirección**: `0x93eE6A95B8cb80Caada598248138C5F6D5483217`
- **Network**: Sepolia (Chain ID: 11155111)
- **Deployer**: `0x41ea1a81a731f4c390da9ce687Ab12c3d4E17A6`

### Verificación

El contrato está verificado en:

- ✅ [Blockscout](https://eth-sepolia.blockscout.com/address/0x93eE6A95B8cb80Caada598248138C5F6D5483217?tab=contract)
- ✅ [Routescan](https://testnet.routescan.io/address/0x93eE6A95B8cb80Caada598248138C5F6D5483217/contract/11155111/code)
- ✅ [Sourcify](https://repo.sourcify.dev/11155111/0x93eE6A95B8cb80Caada598248138C5F6D5483217/)

### Configuración Inicial

```solidity
Bank Cap: 1,000,000 USDC
Daily Deposit Limit: 10,000 USDC
Daily Withdrawal Limit: 5,000 USDC
Max Slippage: 3%
```

---

## 📚 Recursos Adicionales

- [Documentación Uniswap V2](https://docs.uniswap.org/contracts/v2/overview)
- [Chainlink Price Feeds](https://docs.chain.link/data-feeds/price-feeds)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Foundry Book](https://book.getfoundry.sh/)

---

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE) para más detalles.

---

## 👨‍💻 Autor

Desarrollado como proyecto final del curso de desarrollo Web3.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## ⚠️ Disclaimer

Este proyecto es solo para fines educativos. No usar en producción sin una auditoría profesional completa.