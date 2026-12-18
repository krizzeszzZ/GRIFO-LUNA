# Guía Rápida de Sustentación — GRIFO LUNA (Caso 3)

Referencia directa para ubicar en segundos cada regla de negocio, regla común y reto de diseño en el código fuente.

---

## 1. Las 9 Reglas de Negocio del Caso 3 (numeración del documento del examen)

| # | Regla del examen | Archivo | Función / Método | Cómo lo cumple el sistema |
|---|---|---|---|---|
| 1 | Se vende por galón (3 decimales) o por monto en soles; galones = monto / precio | `models/DespachoModel.php` | `registrar()` (paso 4) | Modo `MONTO`: `galones = round(total / precio, 3)`. Modo `GALONES`: `total = round(galones * precio, 2)`. La pantalla muestra el cálculo en vivo antes de registrar. |
| 2 | El precio tiene historial con fecha y hora de vigencia; la venta usa el precio de su momento | `models/PrecioModel.php`, `models/DespachoModel.php` | `crear()`, `obtenerVigenteEnMomento()` | Cada cambio inserta un registro nuevo (nunca UPDATE). El despacho guarda `precio_combustible_id` y `precio_unitario`. No se aceptan vigencias pasadas. |
| 3 | Cada despacho descuenta del tanque de su manguera; el tanque nunca queda negativo | `models/TanqueModel.php` | `aplicarMovimiento()`, `descontarStock()` | Bloquea el tanque con `SELECT ... FOR UPDATE`, valida `0 <= stock <= capacidad` y registra el movimiento en el kardex (`movimientos_tanque`). Además hay un `CHECK` en la base de datos. |
| 4 | Al cerrar el turno: contómetro final − inicial vs. suma de despachos; la diferencia es faltante o sobrante | `models/TurnoModel.php` | `cerrarTurno()` | Guarda en `lecturas` los galones del contómetro, los despachados y la diferencia por manguera. Si no cuadra, aplica `AJUSTE_CONTOMETRO` al tanque y exige el varillaje de cierre (`AJUSTE_VARILLAJE`). |
| 5 | Dinero declarado por el grifero (efectivo + tarjetas + vales) vs. lo vendido; la diferencia queda a su nombre | `models/TurnoModel.php`, `models/DespachoModel.php` | `cerrarTurno()` (arqueo), `resolverYValidarGrifero()` | `arqueos_caja` guarda declarado, sistema y diferencia por grifero. El grifero solo puede despachar a su nombre y en los surtidores asignados, para que el arqueo sea confiable. |
| 6 | En la recepción, la diferencia entre la guía y el varillaje es merma o sobrante del proveedor | `models/RecepcionModel.php` | `registrar()` | `galones_medidos = varillaje_final − varillaje_inicial`; `diferencia = medidos − guía` → `MERMA` / `SOBRANTE` / `EXACTO`. El stock sube con lo medido, no con la guía. |
| 7 | El vale solo se acepta si la placa está autorizada y saldo + vale ≤ límite | `models/DespachoModel.php`, `models/CreditoModel.php` | `registrar()` (bloque `VALE_CREDITO`), `buscarAutorizacionPorPlaca()` | Valida la placa del cliente, bloquea la línea de crédito con `FOR UPDATE` y compara contra el límite. Mejora: rechaza el vale si el cliente tiene facturas vencidas. |
| 8 | Los vales se acumulan y se emite una sola factura al final de cada quincena | `models/ValeModel.php`, `models/CreditoModel.php` | `facturarQuincena()`, `registrarPago()` | Agrupa los vales `PENDIENTE` del periodo en una factura F001 con vencimiento. El saldo NO se libera al facturar, sino al registrar el pago (parcial o total). |
| 9 | Para venta con factura se registra la placa del vehículo en el comprobante | `models/ComprobanteModel.php`, `helpers/Validator.php` | `generarEnTransaccion()`, `validarPlaca()` | La FACTURA exige RUC válido y una placa con formato válido; se guarda en `comprobantes.placa_vehiculo`. |

### Mejoras adicionales (más allá de las 9 reglas)

| Mejora | Archivo | Función / Método | Explicación breve |
|---|---|---|---|
| Kardex de tanques con verificación de consistencia | `models/TanqueModel.php` | `aplicarMovimiento()`, `verificarConsistencia()` | Todo movimiento de combustible queda registrado; la suma del kardex debe igualar `stock_actual`. |
| Minimarket con compras, ajustes y kardex | `models/TiendaModel.php` | `registrarCompra()`, `registrarAjuste()`, `verificarConsistencia()` | El stock de tienda ya no se edita a mano: solo cambia por compra, venta, ajuste con motivo o devolución por NC. |
| Cobranza de crédito y morosidad | `models/CreditoModel.php` | `registrarPago()` | Pagos parciales, estado `PENDIENTE` / `PARCIAL` / `PAGADO` y bloqueo de vales a clientes con facturas vencidas. |
| Dashboard configurable | `js/modules/dashboard.js` | `saveUserPrefs()` | Tarjetas ocultables, rango de fechas recordado por usuario y umbral de alerta de tanques configurable. |

---

## 2. Las 5 Reglas Comunes

| # | Regla Común | Archivo | Función / Método | Explicación breve |
|---|---|---|---|---|
| 1 | **Emisión estricta SUNAT (Boleta vs. Factura, sin ticket interno, regla S/ 700)** | `models/ComprobanteModel.php`, `models/DespachoModel.php`, `models/TiendaModel.php` | `generarEnTransaccion()`, `registrar()`, `registrarVenta()` | Exige `BOLETA` (DNI/CE/PAS; si `>= monto_boleta_identificacion` exige cliente identificado) o `FACTURA` (RUC válido + placa), rechazando `NINGUNO`. |
| 2 | **Correlativos sin saltos, RUC Módulo 11 y anulación solo vía Nota de Crédito** | `models/ComprobanteModel.php`, `helpers/Validator.php` | `generarEnTransaccion()`, `anularConNotaCredito()`, `validarRuc()` | Reserva serie con `FOR UPDATE`, valida RUC con dígito verificador SUNAT y anula únicamente generando Nota de Crédito (`BC01`/`FC01`), bloqueando facturas con pagos. |
| 3 | **Seguridad RBAC, CSRF, PDO preparado y auditoría** | `controllers/BaseController.php`, `models/AuditoriaModel.php` | `requireRoles()`, `requireCsrf()`, `registrar()` | Valida rol e identidad de sesión en cada endpoint, verifica token CSRF en `POST`, usa sentencias PDO preparadas y audita cada acción crítica. |
| 4 | **Trazabilidad total de stock y dinero con usuario, fecha y hora** | `models/TanqueModel.php`, `models/TiendaModel.php`, `models/CreditoModel.php` | `aplicarMovimiento()`, `registrarPago()` | Toda entrada/salida física (`movimientos_tanque`, `movimientos_tienda`) o abono (`pagos_credito`) guarda `usuario_id` y fecha/hora dentro de la transacción. |
| 5 | **Parametrización global del IGV (Gravado vs. Exonerado Amazonía)** | `models/ParametroModel.php`, `helpers/SunatHelper.php` | `obtenerAfectacionPorDefecto()`, `resolverAfectacion()`, `desglosarDesdeTotal()` | Lee `tipo_afectacion_igv_defecto` desde BD (`tipos_afectacion_igv`), calcula `valor_venta` e `igv` dinámicamente sin porcentajes fijos y congela la tasa en cada venta. |

---

## 3. Los 3 Retos de Diseño (Respuesta Corta)

1. **¿Por qué el precio no puede vivir solo como columna en `combustibles`?**
   Porque sobrescribirlo rompería la integridad histórica de despachos pasados, alteraría comprobantes SUNAT o vales pendientes de facturar e impediría programar vigencias futuras. Por eso `precios_combustible` es inmutable (`combustible_id`, `precio_galon`, `vigente_desde`) y `despachos` guarda la instantánea (`precio_combustible_id`, `precio_unitario`, `tipo_afectacion_id`, `tasa_igv`).
2. **¿Cómo se cuadra un turno si un grifero atendió dos surtidores?**
   Se separa el cuadre físico del financiero: `lecturas` cuadra galones por cada manguera (`contometro_final - contometro_inicial` vs. `despachos`), `turno_griferos` (`UNIQUE(turno_id, grifero_id, surtidor_id)`) permite asignar varios surtidores a un mismo grifero, y `arqueos_caja` consolida todo el dinero vendido por `grifero_id` sumando los surtidores que atendió.
3. **¿Qué pasa con el inventario si el contómetro dice 500 galones pero los despachos suman 492?**
   Al cerrar el turno, `TurnoModel::cerrarTurno()` y `TanqueModel::aplicarMovimiento()` ajustan automáticamente el tanque en una única transacción: primero aplican `AJUSTE_CONTOMETRO` por `492 - 500 = -8.000` galones (atribuyendo la diferencia en `lecturas.grifero_responsable_id`), luego leen el stock resultante y aplican `AJUSTE_VARILLAJE` según la medición física de `varillajes_turno`.
