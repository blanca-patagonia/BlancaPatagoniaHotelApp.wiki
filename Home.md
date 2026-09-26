# Hotel Blanca Patagonia — PMS

Sistema integral de gestión hotelera (PMS) para el **Hotel Blanca Patagonia** (El Calafate, Santa Cruz): reservas, estadías, consumos, facturación y reportes. Reemplaza al sistema heredado Winpax y a las planillas de Excel, y suma un portal propio de reservas para reducir la dependencia de las OTAs (hoy concentran el 79 % de las reservas del hotel).

Proyecto de tesis — Analista de Sistemas, Colegio Universitario IES. Autores: Octavio Fakiani · Santiago Morán.

## Stack

- Next.js 16 (App Router, TypeScript) + Tailwind CSS 4
- Supabase: PostgreSQL + Auth + Storage + RLS
- zod para validación · Vitest para tests
- Despliegue previsto: Vercel + Supabase cloud

## Módulos

| Módulo | Qué cubre |
|---|---|
| Reservas | Cotización por temporada e IVA, máquina de estados, política de cancelación, reservas grupales, reprogramación |
| Ocupación | Grilla unidades × días, filtros, KPIs del período |
| Portal público | Catálogo, disponibilidad sin login, checkout del huésped, confirmación por token |
| Pagos | Seña → saldo → pagada, registro manual y webhook idempotente |
| Consumos y factura | Catálogo de productos, cuenta consolidada, comprobante con IVA discriminado |
| Facturación fiscal | Letra del comprobante, validación de CUIT por módulo 11 |
| Housekeeping y mantenimiento | Estados de habitación, asignación, órdenes y mantenimiento preventivo |
| Agencias y proveedores | Cuentas corrientes, aging, portal por token |
| Reportes | Ocupación, ingresos, ADR, RevPAR, NPS |
| Contratos | Firma electrónica por token y verificación por hash |
| Canales de venta | Importación de Booking (CSV e iCal), comisiones y conciliación (solo lectura) |
| Punto de venta | Grilla por departamento, comandas y anulaciones |
| Divisas | Cotización automática con respaldo manual del gerente |

## Roles

`admin` · `gerencia` · `recepcion` · `housekeeping`, más el huésped público sin cuenta.

## Garantías de la base de datos

- **Anti-overbooking**: restricción de exclusión GiST sobre `estadias` (ADR 0002).
- **RLS** activado en las 51 tablas.
- **Auditoría append-only** por trigger.
- Límite de tasa atómico en las entradas públicas.

## Estado

Los pagos, el email, la firma electrónica, el asistente y la facturación electrónica funcionan con simuladores. El deploy está pendiente. El detalle está en el README y en el roadmap del repo.

## Páginas de la wiki

- [[Guía de setup]]

## Documentación completa

Vive en la carpeta `docs/` del repo (en español): arquitectura, modelo de datos, 22 ADR, roadmap, auditoría de seguridad y manuales de usuario y técnico.
