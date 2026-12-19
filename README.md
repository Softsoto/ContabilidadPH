<p align="center"><img src="images/banner.png" alt="Contabilidad PH" width="100%"></p>

<p align="center">Contabilidad completa para conjuntos y edificios: facturación mensual, recibos de caja, cartera, presupuesto, cierre de año e informes.</p>

| Ficha técnica | |
|---|---|
| **Autor** | Sebastian Sotomontes |
| **Tipo** | Contabilidad |
| **Plataforma** | Windows 10 y 11 (64 bits) |
| **Versión** | 1.0.0 |
| **Estado** | En desarrollo |
| **Stack** | C# · .NET 10 · WPF · SQLite · QuestPDF |
| **Código** | Privado. Esta página es solo una presentación. |

---

## Qué es

Contabilidad PH lleva los libros de una o varias copropiedades. Factura las cuotas del mes, liquida los intereses de quien debe, registra pagos y gastos, y muestra en la pantalla de inicio qué falta para cerrar el mes.

Es la compañera de [Copropiedades](https://github.com/Softsoto/Copropiedades): comparten el mismo núcleo contable y pueden usar la misma base de datos.

<p align="center"><img src="images/inicio.png" alt="Contabilidad PH: resumen del mes" width="100%"></p>

## Funciones

| Módulo | Qué hace |
|---|---|
| **Inicio** | Libro del mes, lista de cierre, cartera por edades y mayores saldos. |
| **Recibos de caja** | Aplica cada pago a intereses y facturas antiguas primero, con descuento por pronto pago. |
| **Registrar** | Facturación del mes, egresos, comprobantes manuales y cierre de año. |
| **Informes** | Balance general, estado de resultados, balance de prueba, cartera por edades, extracto por unidad, libro auxiliar y revisión contable. En PDF con membrete o en Excel. |
| **Presupuesto** | Comparación de lo presupuestado con lo ejecutado, rubro por rubro. |
| **Datos** | Unidades, plan de cuentas de propiedad horizontal y terceros. |

<p align="center"><img src="images/informes.png" alt="Contabilidad PH: balance general" width="100%"></p>
<p align="center"><img src="images/unidades.png" alt="Contabilidad PH: unidades y cuotas" width="100%"></p>

<p align="center"><sub>El conjunto, las unidades y los valores de las capturas son ficticios.</sub></p>

## Cómo funciona por dentro

```mermaid
flowchart LR
  UNI["Unidades<br/>y cuotas"] --> FAC["Facturación<br/>del mes"]
  FAC --> LIB["Libro de<br/>movimientos"]
  REC["Recibos de caja"] --> LIB
  EGR["Egresos y<br/>comprobantes"] --> LIB
  LIB --> INF["Informes"]
  LIB --> CAR["Cartera"]
  LIB --> PRE["Presupuesto"]
```

- **Una sola fuente:** los saldos no se guardan aparte, se calculan de los movimientos. Por eso la cartera, el balance y el extracto de cada unidad coinciden.
- **Partida doble:** un comprobante solo se registra si los débitos son iguales a los créditos.
- **Cierre de año:** traslada el excedente al patrimonio y deja los informes del año consultables.
- **Para empezar:** el plan de cuentas viene cargado, o se puede importar la historia de un programa contable anterior.

---

<sub>© 2026 Sebastian Sotomontes. Todos los derechos reservados.</sub>
