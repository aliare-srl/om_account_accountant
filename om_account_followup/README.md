# Seguimiento de cobranzas (om_account_followup)

Módulo de Odoo Mates / Odoo SA para reclamar facturas de clientes vencidas por niveles.

## Instalación
Depende de `account` y `mail`.

## Configuración
Definir los niveles de seguimiento: días de atraso y acción de cada uno.

## Uso
- Menú Facturación → Follow-Ups.
- En la ficha del contacto se ve su situación de seguimiento.
- En el buscador de contactos se puede filtrar por créditos vencidos y agrupar por responsable.

## Detalle técnico
- Extiende `res.partner` y `account.move.line`.
- `latest_followup_level_id` se calcula al momento (no se guarda), por eso no se puede agrupar por él.

## Cambios
- 1.0.2: se quita "Agrupar por → Followup Level", que daba error.
