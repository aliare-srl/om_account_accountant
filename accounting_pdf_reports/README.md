# Informes contables en PDF (accounting_pdf_reports)

Odoo 18. Módulo de Odoo Mates.

## Funcionalidad
- Informes financieros (balance, resultados), mayor, balance de sumas y saldos, mayor de contactos, antigüedad de saldos, diario, impuestos.
- Impresión de un asiento contable (**Journals Entries**).

## Instalación
- Instalar desde Aplicaciones (se instala junto con `om_account_accountant`).

## Configuración
- Para ver la columna analítica, activar **Contabilidad analítica** en Contabilidad > Configuración > Ajustes.

## Uso
- Informes: menú Contabilidad > Informes.
- Asiento: abrirlo y elegir Imprimir > Journals Entries.

## Detalle técnico
- Hereda `account.move.line` (filtros de consulta) y define `account.financial.report` y `account.account.type`.
- Asistentes y plantillas QWeb para cada informe.

## Cambios
- **1.0.3**: la impresión de asientos usa la distribución analítica (antes fallaba en Odoo 18). La columna muestra las cuentas con su porcentaje.
