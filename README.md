🏦 KipuBankV3
Sistema bancario descentralizado con conversión automática de tokens a USDC mediante Uniswap V2
Autor: NavarroPablo96
Solidity: 0.8.30
Red: Sepolia Testnet
Contrato: 0xa9664bd9bb14636d587cf11bf14e2277d2571c6d

🔗 Enlaces

Contrato Verificado: [0xa9664bd9bb14636d587cf11bf14e2277d2571c6d](https://sepolia.etherscan.io/address/0xA9664bD9bb14636D587Cf11bF14E2277d2571C6d)
Repositorio GitHub: https://github.com/NavarroPablo96/KipuBankV3


🚀 Instrucciones de Despliegue
Parámetros necesarios:

bankCap: Límite máximo del banco en USDC (usar 6 decimales)
umbralUSD: Retiro máximo por transacción en USD (usar 6 decimales)
owner: Dirección del propietario del contrato
priceFeed: Dirección del oráculo Chainlink ETH/USD

Mainnet: 0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419
Sepolia: 0x694AA1769357215DE4FAC081bf1f309aDC325306


En el link que deje arriba deploye el contrato con lo siguientes parámetros:
Deploy
_bankCap: 	10000000000
_umbralUSD:	1000000000
_owner:		0x031E970bdFC93D500c2F82fDF3C09bB5C77284AC
_priceFeed:	0x694AA1769357215DE4FAC081bf1f309aDC325306

Luego hizo click en transact y se confirmo la transacción en la billetera metamask.
transaction hash	0xb7fc99e6f47a6c99f1f89126202ae14f82cd7c79b1dd2b6743037de5aadecbbd
bloch hash		0x7c0564f45d1201e42ca5fb5b9615e64e6fb3b80d4ff653d19218997095a4a9d7

📖 Descripción General
KipuBankV3 es la evolución de KipuBankV2 que transforma el sistema en un banco multi-token inteligente. Los usuarios pueden depositar cualquier token con liquidez en Uniswap V2, y el contrato automáticamente:

✅ Valida que el token tenga liquidez en Uniswap V2
✅ Ejecuta el swap óptimo hacia USDC (directo o via WETH)
✅ Acredita el USDC resultante en la cuenta del usuario
✅ Verifica que no se exceda el límite máximo del banco

✨ Mejoras Implementadas y Justificación
1. Depósito de cualquier token soportado por Uniswap V2
Antes (V2): Solo ETH o tokens en whitelist aprobados manualmente por el administrador.
Ahora (V3): Cualquier token ERC20 con liquidez en Uniswap V2 es aceptado automáticamente.
¿Por qué?
Elimina la necesidad de intervención administrativa, democratiza el acceso y permite que miles de tokens sean utilizables sin fricción.

2. Swap automático a USDC dentro del contrato
Funcionamiento:
Cada depósito de token (excepto USDC y ETH) se convierte automáticamente a USDC mediante Uniswap V2, usando la ruta más eficiente disponible:
Ruta directa: Token → USDC
Ruta indirecta: Token → WETH → USDC
¿Por qué?
Simplicidad contable: Un solo activo (USDC) facilita el cálculo del límite del banco
Estabilidad: Reduce exposición a volatilidad de altcoins
Transparencia: Auditorías y gestión de riesgo más predecibles

3. Preservación de funcionalidad original de V2
KipuBankV3 mantiene todas las características críticas de la versión anterior:
✅ Control de ownership y administración
✅ Mecanismo de pausado/reanudado para emergencias
✅ Depósitos y retiros seguros con protección contra reentrancy
✅ Verificación de umbrales de retiro
✅ Integración con oráculos Chainlink para conversión ETH/USD
Nuevas funcionalidades:
Retiro con conversión inversa (USDC → Token deseado)
Cálculo de límite disponible considerando múltiples activos


4. Cumplimiento estricto del Bank Cap
El contrato realiza dos niveles de verificación:
Pre-depósito: Valida que el balance total (ETH + USDC) más el nuevo depósito no exceda el límite
Post-swap: Verifica que el USDC recibido del swap no provoque exceder el límite
¿Por qué es importante?
Previene que swaps inesperadamente grandes (por manipulación de precio o bonuses de liquidez) comprometan la solvencia del protocolo.

Gestión de Activos
AssetTratamientoETHDepositado directamente, convertido a USD solo para verificar límitesUSDCAlmacenado directamente sin conversiónOtros ERC20Swapeados automáticamente a USDC vía Uniswap V2


📊 Decisiones de Diseño y Trade-offs
1. Todo se convierte a USDC
Ventajas:
    Contabilidad simplificada (un solo activo)
    Menor exposición a volatilidad
    Auditorías más sencillas

Desventajas:
    Usuarios no mantienen el token original depositado
    Dependencia de la estabilidad de USDC
    No es posible "holdear" tokens específicos
Mitigación: Función de retiro con swap inverso permite recuperar el token deseado.

2. Swaps automáticos integrados
Ventajas:
    Experiencia de usuario fluida (un solo paso)
    Garantiza conversión inmediata
    Operación atómica (swap + depósito)
Desventajas:
    Mayor consumo de gas (~150-250k gas vs ~50-65k)
    Usuario asume el slippage del mercado (1% máximo)
    Complejidad técnica incrementada

3. Límite del banco post-swap
Ventajas:
    Imposible bypassear el límite mediante swaps manipulados
    Seguridad económica garantizada
Desventajas:
    Algunos depósitos legítimos pueden revertir si el swap resulta en más USDC del esperado
    Requiere que usuarios estimen el resultado antes de depositar

4. Slippage fijo del 1%
Decisión: Protección hardcodeada en lugar de ajustable por usuario.
Ventajas:
    Interfaz más simple
    Protección básica contra MEV y manipulación
Desventajas:
    No ajustable según condiciones del mercado
    Puede fallar en momentos de alta volatilidad



🔒 Seguridad
Medidas implementadas:

✅ Protección contra reentrancy en todas las operaciones críticas
✅ Patrón CEI (Checks-Effects-Interactions) en depósitos y retiros
✅ Manejo seguro de tokens usando SafeERC20 de OpenZeppelin
✅ Protección contra slippage del 1% en todos los swaps
✅ Validación de oráculos (revierte si precio desactualizado > 1 hora)
✅ Circuit breaker mediante función de pausado de emergencia
✅ Aprobaciones seguras usando forceApprove para tokens no estándar


Consideraciones:
⚠️ Este contrato NO ha sido auditado profesionalmente. Se recomienda auditoría antes de uso en producción con fondos reales.

🔧 Dependencias Principales

OpenZeppelin Contracts: Estándares de seguridad (SafeERC20, Ownable, ReentrancyGuard)
Chainlink: Oráculos de precios confiables para ETH/USD
Uniswap V2: Protocolo DEX para swaps descentralizados

📄 Licencia
MIT License