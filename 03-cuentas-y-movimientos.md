# 3. Cuentas y movimientos

## Cuentas

**Patrimonio → Cuentas**

Acá están bancos, Mercado Pago, billeteras, efectivo, etc.  
**No hay un menú aparte de Mercado Pago**: es un tipo de cuenta más.

### Crear una cuenta

1. **Nueva cuenta**.
2. Elegí **titularidad**:
   - **Persona(s):** podés marcar varias y repartir el % (cuenta compartida).
   - **Empresa:** un solo dueño empresa.
3. Nombre, tipo (Banco, Mercado Pago, Efectivo…), **radicada en**, categoría (opcional), moneda, saldo inicial.
4. Guardá.

**Radicada en** es dónde está la cuenta: el banco, el broker o la billetera (ej. *Banco Galicia*, *IOL*, *Balanz*). Se escribe a mano; mientras tipeás te sugiere los que ya usaste. En el listado aparece debajo del tipo. Las cuentas de **Efectivo** no lo piden, y en Mercado Pago, si lo dejás vacío, queda “Mercado Pago”.

En todos los desplegables donde elegís una cuenta (movimientos, presupuestos, activos, cobrables, caja de empresa) cada opción se muestra como **Cuenta — titular — radicación**, por ejemplo *Cuenta Principal — HomeSpot — ICBC*. Así distinguís cuentas que se llaman igual. Si la cuenta no tiene “Radicada en”, solo se ven el nombre y el titular.

El saldo se reparte en el patrimonio personal según el % de cada co-titular. En consolidado la cuenta cuenta una sola vez.

### Qué ves en Cuentas

- **Total en cuentas** (según moneda y filtro).
- **Cuentas bancarias** vs **Mercado Pago**.
- Gráficos por tipo y por titularidad (y gráficos MP si hay cuentas MP).
- **Listado** agrupado por categoría y subcategoría, con saldo y columna **Titularidad** (nombres + % si está compartida).
- En MP puede mostrarse “retenido” si lo cargaste.

### Categorías y orden

Las categorías agrupan cuentas con un color (por ejemplo *Personales*, *Negocios*), y cada categoría puede tener **subcategorías** (por ejemplo *Personales → Bancos* y *Personales → Billeteras*). Cada cuenta va en una categoría o subcategoría, o en ninguna (grupo **Sin categoría**, siempre al final). Cada encabezado muestra cuántas cuentas tiene y su total en la moneda elegida; el de una categoría incluye lo de sus subcategorías.

Todo se edita **sobre el mismo encabezado**, en el listado; no hay una pantalla aparte:

- **Crear una categoría:** botón **+ Categoría**. Aparece una nueva con el nombre seleccionado para que lo escribas.
- **Crear una subcategoría:** botón **↳** en el encabezado de la categoría.
- **Renombrar:** hacé clic en el nombre, escribí y apretá Enter (Esc cancela).
- **Cambiar color:** clic en el círculo de color y elegí otro.
- **Mover:** flechas ↑ ↓ a la derecha del encabezado. Una categoría se mueve con sus subcategorías; una subcategoría se mueve dentro de su categoría.
- **Convertir en subcategoría:** botón de sangría (→): pasa a ser subcategoría de la categoría que tiene justo arriba. Si tiene subcategorías propias, primero hay que sacarlas (hay solo dos niveles).
- **Volver a categoría:** botón (←) de la subcategoría: queda como categoría, justo debajo de la que la contenía.
- **Eliminar:** tachito del encabezado. Las cuentas no se borran: las de una subcategoría pasan a su categoría; las de una categoría quedan **Sin categoría**, y sus subcategorías pasan a ser categorías.

Para **ordenar cuentas**, arrastralas desde el agarre (los puntitos a la izquierda de cada fila). Si la soltás debajo de otra categoría o subcategoría, pasa a esa. El orden se guarda solo.

Con el filtro de **Entidad** activo no se puede arrastrar (verías solo una parte de la lista); quitá el filtro para reordenar. La categoría también se puede elegir al crear o editar la cuenta (el selector muestra las subcategorías con sangría).

### Eliminar una cuenta

Solo si **saldo y retenido están en 0**:

- Desde la tabla → **Eliminar**, o  
- Al editar la cuenta → sección eliminar.

Si tiene plata, transferí o ajustá a 0 antes.

---

## Movimientos

**Movimientos** (menú principal)

Sirven para registrar:

- **Ingreso** → suma al saldo de la cuenta  
- **Egreso** → resta  
- **Transferencia** → sale de una cuenta y entra en otra  
- **Ajuste** → corregís el saldo sin tratarlo como “gasto/ingreso” operativo  

### Crear un movimiento

1. **Nuevo movimiento**.
2. Entidad, tipo, fecha, importe, cuenta (y destino si es transferencia).
3. Categoría opcional. Hay varias de egreso listas: Comida, Salidas, Suscripciones, Limpieza, Higiene personal, Kiosco, Librería, Auto, Arreglos, Celular, Alquiler/es, Medicación & Farmacia, Familia, más Sueldos / Honorarios / Impuestos / Servicios.
4. Registrar.

### Editar un movimiento

En el listado → icono de **lápiz** (Editar), o abrí el movimiento y guardá cambios.

Podés cambiar **fecha, monto, tipo, cuentas, categoría, descripción**.  
Si cambiás monto/tipo/cuentas, el sistema **revierte el efecto viejo** y aplica el nuevo sobre los saldos.

### Eliminar un movimiento

En el listado → icono de **tachito** (rojo), o al editar → **Eliminar movimiento**.

Confirma: se **borra** el movimiento y se **recalculan los saldos** (se deshace el efecto en las cuentas).  
Si era el egreso de un presupuesto pagado, ese ítem vuelve a **pendiente**.

### Ordenar movimientos

Clic en las columnas del listado.  
Ordena lo que ves en la página actual (hay paginación).

### Tip práctico

- Si movés plata de banco a MP: usá **Transferencia** (no un egreso + un ingreso sueltos, salvo que quieras verlo así a propósito).
- Los movimientos de “caja” desde la empresa también piden una **cuenta**.
- En las tablas, las acciones son **iconos** (lápiz = editar, tachito = eliminar).
---

← [Personas y empresas](02-personas-y-empresas.md) · [Índice](README.md) · [Patrimonio](04-patrimonio.md) →
