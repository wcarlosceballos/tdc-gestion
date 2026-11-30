# TDC GESTIÓN — Guía de uso del prototipo

**Proyecto:** Tienda Digital Colombia — TDC Gestión  
**Curso:** ADSO — Entrega académica de prototipo web  
**Versión:** 1.0 (prototipo de demostración)  
**Fecha:** Noviembre 2026

---

## 1. ¿Qué es TDC Gestión?

TDC Gestión es una aplicación web de demostración para gestionar el flujo de servicios técnicos de un pequeño negocio (Tienda Digital Colombia, con atención en Lorica, Córdoba).

Permite registrar el recorrido completo de un servicio:

1. **Cliente** → se crea la ficha de contacto.
2. **Propuesta económica** → se prepara con conceptos, cantidades y precios; el total se calcula automáticamente.
3. **Visto bueno** → al aprobar la propuesta se genera automáticamente una **Orden de servicio**.
4. **Orden de servicio** → se registra diagnóstico, trabajo realizado y cambios de estado.
5. **Cuenta de cobro** → al terminar la orden, se emite un documento imprimible (PDF desde el navegador).

> **Importante:** Este es un **prototipo académico**. Los datos se guardan solo en el navegador (`localStorage`) de la computadora donde se usa. No hay backend, no hay base de datos en la nube, no hay autenticación y **no es factura electrónica válida ante la DIAN**.

---

## 2. Requisitos previos

Para ejecutar el aplicativo en tu computadora necesitas:

- Un navegador web moderno (Chrome, Firefox, Edge, Safari).
- Python 3 instalado (solo para levantar un servidor local sencillo).

No necesitas instalar Node.js, npm, ni ningún framework.

---

## 3. Cómo ejecutar el aplicativo localmente

Abre una terminal en la carpeta donde clonaste el proyecto (`tdc-gestion/`).

### 3.1 Página comercial (sitio público)

Desde la carpeta raíz del proyecto:

```bash
cd /home/usuario/tdc-gestion
python3 -m http.server 8000 --bind 127.0.0.1
```

Luego abre tu navegador y visita:

```
http://localhost:8000
```

Ahí verás la página de presentación de Tienda Digital Colombia con sus servicios, información de contacto y el enlace **"Panel demo"**.

### 3.2 Panel de gestión (aplicativo privado)

Desde la subcarpeta `gestion/`:

```bash
cd /home/usuario/tdc-gestion/gestion
python3 -m http.server 8000 --bind 127.0.0.1
```

Luego abre tu navegador y visita:

```
http://localhost:8000/gestion/
```

> Puedes dejar ambas terminales abiertas en ventanas distintas si quieres tener la página comercial y el panel abiertos al mismo tiempo.

---

## 4. Cómo usar el panel de gestión (paso a paso)

El panel tiene una barra lateral con estas secciones:

- **Resumen** — métricas rápidas y actividad reciente.
- **Propuestas** — preparar y gestionar propuestas económicas.
- **Órdenes de servicio** — seguir el trabajo aprobado.
- **Cuentas de cobro** — emitir y controlar cobros.
- **Clientes** — registrar fichas de contacto.

### Paso A — Registrar un cliente

1. Ve a la sección **Clientes**.
2. Haz clic en **+ Registrar cliente**.
3. Llena el formulario:
   - **Nombre o razón social** (obligatorio).
   - Teléfono o correo electrónico (al menos uno de los dos es obligatorio).
   - Organización, dirección (opcionales).
4. Haz clic en **Guardar cliente**.

> El cliente se guarda en este navegador. Si borras los datos del navegador o cambias de computadora, la información se pierde.

### Paso B — Preparar una propuesta económica

1. Ve a la sección **Propuestas**.
2. Haz clic en **+ Nueva propuesta**.
3. Selecciona un **cliente** existente (si no hay ninguno, regístralo primero).
4. Elige el **tipo de servicio** (Mantenimiento, Repuestos, Redes, Capacitación, Soluciones web u Otro).
5. Escribe el **alcance** o necesidad del cliente.
6. Agrega **conceptos económicos**: descripción, cantidad y valor unitario. El total se calcula automáticamente.
7. Opcional: fecha de vigencia y condiciones de pago.
8. Haz clic en **Guardar propuesta**. Queda como **borrador**.

### Paso C — Registrar el visto bueno (aprobación)

1. Abre la propuesta desde la tabla de propuestas (botón **Abrir**).
2. Si la propuesta está en borrador, puedes:
   - **Marcar enviada**: cambia el estado a "Enviada".
   - **Registrar visto bueno**: cambia a "Aprobada" y crea automáticamente una **Orden de servicio** vinculada.
   - **Rechazada**: cambia a "Rechazada" (no genera orden).

> Una propuesta aprobada genera **una sola orden**. Si apruebas dos veces la misma propuesta, no se duplica la orden.

### Paso D — Seguir la orden de servicio

1. Ve a la sección **Órdenes de servicio**.
2. Abre la orden generada (aparece automáticamente tras aprobar una propuesta).
3. En el formulario de la orden puedes registrar:
   - **Diagnóstico** (qué encontraste al revisar el caso).
   - **Trabajo realizado** (acciones ejecutadas).
   - **Estado del trabajo**: Pendiente → En proceso → En espera (requiere motivo) → Terminado → Entregado / cerrado.
4. Guarda los cambios. Queda registrado en el **historial** de la orden con fecha y estado anterior/nuevo.

### Paso E — Emitir una cuenta de cobro

1. Cuando la orden esté en estado **Terminado** o **Entregado / cerrado**, aparecerá la opción **+ Generar cuenta de cobro**.
2. Haz clic en ese botón. Se crea automáticamente una **Cuenta de cobro** vinculada a la orden.
3. Abre la cuenta desde la tabla de **Cuentas de cobro** y haz clic en **Imprimir**.
4. Se abre una vista previa lista para imprimir o guardar como **PDF** desde el navegador.

> La cuenta de cobro es un documento de control y presentación comercial. **No es factura electrónica** y no acredita cumplimiento tributario por sí sola.

### Botón rápido: Cargar recorrido de ejemplo

En el panel de gestión, el botón **"Cargar recorrido de ejemplo"** carga datos ficticios (un cliente de demostración con propuestas, una orden activa y una cuenta emitida) para que puedas probar todo el flujo sin tener que crear nada desde cero.

> Solo funciona si el panel está vacío (sin clientes ni propuestas previas).

---

## 5. Advertencias importantes para la entrega académica

| Punto | Qué debes saber |
|-------|-----------------|
| **Datos locales** | Todo se guarda en `localStorage` del navegador. No se sincroniza entre computadoras ni navegadores. |
| **Sin respaldo** | Si limpias el navegador o cambias de equipo, pierdes la información. |
| **No usar datos reales** | Usa solo nombres, teléfonos y direcciones ficticios. |
| **Sin autenticación** | Cualquiera que abra el panel puede ver y modificar los datos. |
| **No es factura DIAN** | La cuenta de cobro no reemplaza una factura electrónica válida ante la DIAN. |
| **Ley 1581 de 2012** | Si operaras con datos reales de clientes, necesitarías aviso de privacidad, consentimiento y registro ante la SIC. |

---

## 6. Solución de problemas frecuentes

| Problema | Posible causa | Solución |
|----------|---------------|----------|
| La página no carga | El servidor no está corriendo | Ejecuta `python3 -m http.server 8000` en la carpeta correcta |
| El botón "Cargar recorrido" no hace nada | Ya hay datos cargados en el panel | El recorrido solo carga si el panel está vacío |
| No se imprime la cuenta de cobro | El navegador bloquea pop-ups o la vista previa | Usa "Imprimir / Guardar PDF" desde la vista previa del documento |
| Los cambios no se guardan | Almacenamiento del navegador lleno o modo privado | Usa una ventana normal (no incógnita) y libera espacio en el navegador |

---

## 7. Estructura del proyecto

```
tdc-gestion/
├── index.html              # Página comercial (sitio público)
├── js/app.js               # Lógica de la página comercial (WhatsApp)
├── css/style.css           # Estilos de la página comercial
├── assets/tdc-mark.svg     # Logo de Tienda Digital Colombia
├── gestion/
│   ├── index.html          # Panel de gestión (aplicativo privado)
│   ├── app.js              # Lógica completa del panel (clientes, propuestas, órdenes, cuentas)
│   └── app.css             # Estilos del panel de gestión
├── docs/
│   ├── analisis-y-diseno.md
│   ├── estado-del-prototipo.md
│   ├── plan-sistema-real.md
│   └── guia-de-uso.md      # ← este archivo
└── README.md
```

---

## 8. Créditos y referencias

- **Negocio:** Tienda Digital Colombia — Lorica, Córdoba.
- **Referencias funcionales consultadas:** Odoo Field Service, Odoo Repair Orders, Jobber Field Service Management (referencias de patrón, no certificaciones).
- **Programa:** ADSO — entrega académica de prototipo de software.

---

*Fin de la guía.*