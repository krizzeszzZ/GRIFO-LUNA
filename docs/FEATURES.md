# Características implementadas — GRIFO LUNA

Examen final de Construcción de Software I · Caso 3: GrifoLuna, estación de servicio en Jacintillo.

El sistema se construyó en 6 etapas con Antigravity IDE, en el orden en que se arma un sistema real: primero la base, luego la configuración, la operación diaria, la facturación, el inventario y, al final, el cierre de turno. Cada integrante es autor de una etapa y responde por sus características en la sustentación.

## Integrantes y etapas

| Etapa | Integrante | Qué construyó | Cumple del Caso 3 |
|---|---|---|---|
| 1 | Aquino Jara Krissley Kiara | Base del sistema y dashboard | Actores y roles · Regla común 4 · Entregables 1, 3 y 4 · Los 6 indicadores |
| 2 | Fuentes Fretel Nayeli Francesca | Configuración, precios e IGV | Proceso 6 · Regla 2 · Reglas comunes 3 y 5 · Reto 1 |
| 3 | Martinez Espinoza Estefany Esther | Apertura de turno y despacho | Procesos 1 y 2 · Reglas 1, 3 y 7 |
| 4 | Espinoza Mariano Dennis Nahum | Comprobantes SUNAT y facturación de vales | Proceso 5 · Reglas 8 y 9 · Reglas comunes 1 y 2 |
| 5 | Hermitaño Trujillo Noemi Lorenza | Recepción de cisternas e inventarios | Proceso 3 · Regla 6 · Control de inventario (OSINERGMIN) · Tienda |
| 6 | Huamani Palomino Claudia Maricruz | Cierre de turno y arqueo | Proceso 4 · Reglas 4 y 5 · Retos 2 y 3 |

## Características por etapa

| # | Característica | Qué hace | Archivos clave | Autor |
|---|---|---|---|---|
| 1 | Base de datos | 33 tablas InnoDB/utf8mb4 con llaves foráneas, `UNIQUE`, `CHECK` de stock no negativo y datos de prueba. Los movimientos de stock y dinero guardan `usuario_id`, `created_at` y `updated_at`. Migraciones incrementales en `database/migraciones/`. | `database/schema.sql`, `database/migraciones/` | Aquino Jara Krissley Kiara |
| 2 | Arquitectura MVC y seguridad | Front controller con rutas, conexión PDO con consultas preparadas, protección CSRF, permisos por rol validados en el servidor, sesiones con expiración y registro de errores sin exponer SQL. | `index.php`, `config/Database.php`, `controllers/BaseController.php`, `helpers/Session.php`, `helpers/Csrf.php` | Aquino Jara Krissley Kiara |
| 3 | Login, roles y SPA | Login con contraseña cifrada (`password_hash`), 4 roles del caso (administrador, supervisor, grifero, cajero), menú según rol y navegación sin recargar la página. Auditoría de acciones. | `controllers/AuthController.php`, `views/login.php`, `views/layout.php`, `js/app.js`, `js/api.js` | Aquino Jara Krissley Kiara |
| 4 | Dashboard con los 6 indicadores | Galones por combustible, día y turno; ventas por medio de pago; stock de tanques con alerta; faltantes y sobrantes por turno y grifero; crédito usado frente al límite; tienda frente a combustible. Excluye comprobantes anulados. | `models/DashboardModel.php`, `controllers/DashboardController.php`, `js/modules/dashboard.js` | Aquino Jara Krissley Kiara |
| 5 | Dashboard configurable | Filtros por fecha, combustible y turno; tarjetas que cada usuario oculta y se recuerdan; umbral de alerta de tanques configurable; solo lo ven el administrador y el supervisor. | `js/modules/dashboard.js`, `controllers/DashboardController.php` | Aquino Jara Krissley Kiara |
| 6 | Administración de datos maestros | Tanques, surtidores, mangueras, clientes con documento del Catálogo 06 SUNAT, empresas con crédito y sus placas, usuarios y parámetros. Editar un tanque o producto no cambia su stock. | `controllers/AdminController.php`, `js/modules/admin.js` | Fuentes Fretel Nayeli Francesca |
| 7 | Precios con historial | Cada cambio de precio crea un registro con fecha y hora de vigencia (nunca se sobrescribe). Estados vigente, programado e histórico. No acepta fechas pasadas. | `models/PrecioModel.php`, `controllers/PrecioController.php`, `js/modules/precios.js` | Fuentes Fretel Nayeli Francesca |
| 8 | IGV parametrizado | La zona de operación (Gravado 18 % o Exonerado Amazonía) es un parámetro, no un 18 % fijo en el código. Cada comprobante guarda por separado valor de venta, IGV y total, y conserva su IGV aunque luego cambie el parámetro. | `models/ParametroModel.php`, `helpers/SunatHelper.php` | Fuentes Fretel Nayeli Francesca |
| 9 | Apertura de turno | Lectura inicial de contómetros, asignación de cada grifero a uno o varios surtidores y control de un solo turno abierto a la vez. | `models/TurnoModel.php` (`abrirTurno`), `js/modules/turnos.js` | Martinez Espinoza Estefany Esther |
| 10 | Despacho por monto o por galones | "Póngame S/ 50": galones = monto / precio con 3 decimales, o total = galones × precio. Usa el precio vigente en ese momento y muestra el cálculo en vivo. | `models/DespachoModel.php`, `js/modules/despacho.js` | Martinez Espinoza Estefany Esther |
| 11 | Descuento del tanque sin stock negativo | Cada despacho descuenta los galones del tanque de su manguera, bloqueando el tanque (`FOR UPDATE`) para que nunca quede en negativo. | `models/TanqueModel.php` (`descontarStock`) | Martinez Espinoza Estefany Esther |
| 12 | Despacho a nombre del grifero | El grifero solo vende a su nombre y en los surtidores que tiene asignados; así el arqueo de cada uno es confiable. | `models/DespachoModel.php` (`resolverYValidarGrifero`) | Martinez Espinoza Estefany Esther |
| 13 | Pago con vale de crédito | El vale solo se acepta si la placa está autorizada para esa empresa y si saldo + vale no pasa su límite. Rechaza vales de empresas con facturas vencidas. | `models/DespachoModel.php`, `models/CreditoModel.php` (`buscarAutorizacionPorPlaca`) | Martinez Espinoza Estefany Esther |
| 14 | Boleta y factura según el cliente | Boleta para DNI, carné o pasaporte; factura solo para RUC válido (dígito verificador) y con placa del vehículo. Boleta de S/ 700 a más exige cliente identificado. | `models/ComprobanteModel.php`, `helpers/Validator.php` | Espinoza Mariano Dennis Nahum |
| 15 | Correlativos y nota de crédito | Series B001 y F001 con numeración bloqueada para que nunca se repita ni se salte. Un comprobante no se borra: se anula con nota de crédito (BC01 o FC01). | `models/ComprobanteModel.php` (`generarEnTransaccion`, `anularConNotaCredito`), `js/modules/comprobantes.js` | Espinoza Mariano Dennis Nahum |
| 16 | Factura quincenal de vales | Agrupa los vales pendientes de una quincena en una sola factura con fecha de vencimiento. No se puede facturar dos veces la misma quincena. | `models/ValeModel.php` (`facturarQuincena`), `js/modules/creditos.js` | Espinoza Mariano Dennis Nahum |
| 17 | Pagos de crédito | Pagos parciales o totales. El crédito se libera al pagar, no al facturar. No se anula una factura que ya tiene pagos. | `models/CreditoModel.php` (`registrarPago`) | Espinoza Mariano Dennis Nahum |
| 18 | Recepción de cisternas | Compara los galones de la guía con los medidos por varillaje y registra merma o sobrante del proveedor. El tanque sube con lo medido y no puede pasar su capacidad. | `models/RecepcionModel.php`, `js/modules/recepciones.js` | Hermitaño Trujillo Noemi Lorenza |
| 19 | Inventario de tanques (kardex) | Cada entrada y salida de combustible queda registrada con su saldo, como exige OSINERGMIN. Indicador de que el kardex cuadra con el stock. | `models/TanqueModel.php` (`aplicarMovimiento`, `verificarConsistencia`), `js/modules/kardex.js` | Hermitaño Trujillo Noemi Lorenza |
| 20 | Tienda | Venta de productos con boleta o factura, compras a proveedores, ajustes con motivo y kardex por producto. El stock solo cambia por un movimiento registrado. | `models/TiendaModel.php`, `js/modules/tienda.js` | Hermitaño Trujillo Noemi Lorenza |
| 21 | Cierre de turno por manguera | Galones por manguera = contómetro final − inicial, comparados con los despachos registrados. La diferencia se reporta como faltante o sobrante. | `models/TurnoModel.php` (`cerrarTurno`), `js/modules/turnos.js` | Huamani Palomino Claudia Maricruz |
| 22 | Arqueo de caja por grifero | Efectivo + tarjetas + vales declarados frente a lo vendido por cada grifero; la diferencia queda a su nombre, aunque haya atendido varios surtidores. | `models/TurnoModel.php` (`cerrarTurno`) | Huamani Palomino Claudia Maricruz |
| 23 | Ajuste por contómetro y varillaje | Si el contómetro marca más que los despachos, el combustible salió de verdad: se descuenta del tanque y se asigna al grifero responsable. El varillaje de cierre es obligatorio y ajusta el stock a lo medido. | `models/TurnoModel.php` (`cerrarTurno`), `models/TanqueModel.php` (`aplicarMovimiento`) | Huamani Palomino Claudia Maricruz |

## Mejoras propuestas por el grupo

El documento del examen permite sugerir mejoras a la lógica planteada. Estas no las pedía el caso:

- Kardex de tanques y de tienda con verificación de consistencia (etapa 5).
- Varillaje obligatorio al cerrar el turno (etapa 6).
- Pagos parciales de crédito y bloqueo de empresas con facturas vencidas (etapas 3 y 4).
- Boleta de S/ 700 a más con cliente identificado y validación del RUC con dígito verificador (etapa 4).
- Dashboard visible solo para administrador y supervisor, con preferencias por usuario (etapa 1).
