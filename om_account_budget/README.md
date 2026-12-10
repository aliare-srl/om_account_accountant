# Presupuestos contables (om_account_budget)

Módulo de Odoo Mates / Odoo SA para comparar lo presupuestado con lo real de la contabilidad.

## Instalación
Depende de `account`. También se instala como dependencia de `om_account_accountant`.

## Configuración
- Facturación → Configuración → Gestión: posiciones presupuestarias, con sus cuentas contables.
- Las cuentas analíticas son opcionales.

## Uso
1. Facturación → Configuración → Gestión → Presupuestos: crear el presupuesto y sus líneas.
2. Confirmar y aprobar.
3. Facturación → Reportes → Gestión → Análisis de presupuestos: comparar importe previsto, teórico y real.

## Detalle técnico
- Modelos: `account.budget.post`, `crossovered.budget`, `crossovered.budget.lines`.
- Extiende `account.analytic.account` y los ajustes de contabilidad.

## Cambios
- 1.0.2: `analytic_plan_id` apunta a `account.analytic.plan` (antes a `account.analytic.group`, que no existe
  y hacía fallar el Análisis de presupuestos).
