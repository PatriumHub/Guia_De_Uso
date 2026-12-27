# 4. Patrimonio (resto del menú)

Todo esto está bajo **Patrimonio** ▾.

## Activos varios

Cosas que no son “cuenta de banco”: vehículos, equipos, inversiones, etc.

1. Alta con valor actual y moneda.
2. **Titularidad:**
   - **Persona(s):** podés marcar varias personas y repartir el % (ej. auto 50/50).
   - **Empresa:** un solo dueño empresa (el % personal va por Participaciones).
3. Marcalo “incluir en patrimonio” si debe sumar al neto.
4. Desde el listado o la ficha podés **Eliminar** (rojo). Confirma: se borra el activo y sus co-titulares.

## Cuentas compartidas

En **Cuentas** también podés compartir entre personas (mismo criterio de % que en activos).  
Cada uno ve la cuenta en su ficha y suma solo su parte al patrimonio personal.

## Propiedades

Inmuebles u otros bienes raíces, con valuación y vínculo opcional a un pasivo (hipoteca).

## Cobrables

Plata que te deben. Suman al activo si están marcados para patrimonio.

- Listado general: ordená clicando las cabeceras (mes, año, deudor, acreedor, pendiente, vence, estado).
- Columnas **Mes** y **Año**: los del vencimiento (si el cobrable no tiene vencimiento, los de cuando lo cargaste). Arriba tenés los filtros **Mes**, **Año** y **Deudor**, que se combinan: noviembre de 2026, todos los noviembres, todo 2026, o solo lo de un deudor en cualquiera de esos períodos. En el listado general también ajustan los totales y los gráficos. **Limpiar** los saca a todos.
- Los filtros quedan guardados en el link: si entrás a editar, cobrar o eliminar un cobrable, al guardar (o con **Volver**) volvés a la lista con los mismos filtros.
- En persona/empresa → pestaña **Cobrables**: ves también la **fecha de vencimiento** y podés ordenar igual.
- Cada fila tiene iconos para **editar** (lápiz), **cobrar** (tarjeta, si no está pago) y **eliminar** (tachito, pide confirmación). También podés borrarlo desde abajo del formulario de edición.
- Si eliminás un cobrable que ya estaba pago, el cobro que se acreditó en la cuenta **queda** como movimiento; si también querés revertir el saldo, borrá ese movimiento en Movimientos.
- Si agregás, editás, cobrás o eliminás desde la ficha de una persona/empresa, volvés a esa ficha (no al listado general).

## Pasivos

Dos cosas en la misma pantalla:

1. **Presupuestos pendientes** — total por persona/empresa del **mes actual y atrasados** (el detalle se liquida en Presupuestos).  
2. **Deudas y obligaciones** — préstamos, tarjetas, etc. (pasivos “clásicos”).

Los pendientes de presupuesto **bajan el neto** hasta pagarlos u omitirlos.  
Los de meses **futuros** no cuentan todavía (aunque los veas en Presupuestos al adelantar el período).

En las listas de patrimonio (cuentas, activos, propiedades, etc.) también ves **métricas y gráficos** arriba (totales, por tipo / por entidad, filtro de moneda).

## Inventario

Stock valuado (sobre todo útil con WooCommerce). Suma al patrimonio de la empresa si está incluido.

## Participaciones

Quién es dueño de qué empresa y en qué %.  
Es el puente entre **empresa** y **patrimonio personal**.

## Regla mental del neto

**Neto ≈ Activos − Pasivos**  
(con la lógica de consolidado o personal según la vista).

Activos típicos: cuentas + activos varios + propiedades + cobrables + inventario (+ participaciones en vista personal).  
Pasivos: deudas + presupuestos pendientes del mes actual/atrasados.

---

← [Cuentas y movimientos](03-cuentas-y-movimientos.md) · [Índice](README.md) · [Presupuestos](05-presupuestos.md) →
