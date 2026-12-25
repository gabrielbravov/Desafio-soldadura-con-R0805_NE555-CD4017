# Desafío de Soldadura SMD 0805 con NE555 y CD4017 — Guía Técnica y Caso de Estudio PCBA (KiCad → JLCPCB)

Placa de entrenamiento para soldadura superficial (`0805` y `SOIC`) y demostrador secuencial de 10 LEDs, rediseñada en **KiCad 10.0** como caso de estudio completo de **Diseño para Manufactura y Ensamblaje (DFM/DFA)** bajo la modalidad **Economic PCBA** de JLCPCB.

---

## 1. Descripción General del Proyecto

### Propósito Pedagógico Dual

1. **Entrenamiento práctico de soldadura SMD (`0805` + `SOIC`):**  
   El diseño dispone una matriz ordenada de **100 resistencias `0805` de `100 Ω`** (`R3–R102`) y **10 LEDs `0805`** de cuatro colores (`D1–D10`), junto con dos circuitos integrados en encapsulado `SOIC` (`NE555DR` y `CD4017BM96`). Las resistencias están organizadas en **10 filas independientes de 10 resistencias en serie**, de modo que cada fila funciona como prueba visual inmediata de continuidad y calidad de unión: si una sola soldadura queda abierta o fría, el LED correspondiente a esa fila no enciende durante el barrido secuencial.

2. **Aprendizaje extremo a extremo del flujo PCBA en JLCPCB:**  
   Respecto a la versión original (`V1.00`), el proyecto se migró a una arquitectura **100% SMD en una sola cara (`Top`)**, eliminando componentes *Through-Hole* (potenciómetro y capacitores electrolíticos/cerámicos THT) y asignando códigos de parte **LCSC** a los 117 componentes superficiales. El flujo completo se validó con una orden mixta de **5 PCBs fabricadas** (**2 placas ensambladas en fábrica** como unidades de referencia funcional + **3 placas desnudas** destinadas a práctica de soldadura manual), documentando aquí cada decisión técnica, verificación 3D y estructura real de costos.

### Especificaciones Técnicas de la PCB

| Parámetro | Especificación | Origen en el repositorio |
| :--- | :--- | :--- |
| **Nombre en serigrafía** | *Desafío de soldadura SMD 0805 con NE555 y CD4017* | `.kicad_pcb` |
| **Dimensiones (`Edge.Cuts`)** | **`66.55 × 86.61 mm`** (`86.614 × 66.548 mm`, esquinas redondeadas) | `.kicad_pcb` |
| **Número de capas** | **2 capas** de cobre (`F.Cu` y `B.Cu`) | `.kicad_pcb` |
| **Sustrato y espesor** | **FR-4**, **`1.6 mm`** | `.kicad_pcb` |
| **Acabado superficial** | **`HASL (with lead)`** | Configuración PCBA |
| **Cobertura de vías** | `Tented` en ambas caras (`0.8 mm / 0.4 mm`, sin costo adicional) | `.kicad_pcb` |
| **Alimentación nominal** | **`5 VDC`** mediante conector/pads **`J1`** (`5.08 mm` pitch, taladro `1.3 mm`) | `.kicad_sch` / `.kicad_pcb` |
| **Componentes PCBA (cara `Top`)** | **`117` piezas SMD** agrupadas en **`11` líneas únicas de BOM** | `production/bom.csv`, `positions.csv` |
| **Elementos excluidos / `DNP`** | **`4` agujeros de montaje `H1–H4`** (`M2.5` con pad a `GND`) + **`1` puerto `J1`** | `.kicad_pcb` |
| **Herramientas EDA** | **KiCad `10.0`**, *Fabrication Toolkit*, *Interactive HTML BOM* | `.kicad_pro`, `fabrication-toolkit-options.json` |

---

## 2. Arquitectura del Circuito y Lista de Materiales (BOM)

![Arquitectura del Circuito — Desafío de Soldadura SMD 0805 con NE555 y CD4017](docs/diagrams/arquitectura_circuito.png)

*Fuente editable Draw.io:* [`docs/diagrams/arquitectura_circuito.drawio`](docs/diagrams/arquitectura_circuito.drawio)

### Descripción Funcional de los Bloques

1. **Etapa de alimentación y desacoplo (`J1`, `C1`):**  
   La entrada **`J1`** (`TestPoint_2Pads_Pitch5.08mm_Drill1.3mm`, `Pad 1 = GND`, `Pad 2 = +5 VDC`) recibe `5 VDC` regulados. El capacitor cerámico **`C1`** (`1 µF`, `0805`, X7R 50 V) actúa como desacoplo local entre `+5 VDC` y `GND` junto a los pines de alimentación de los integrados.

2. **Bloque oscilador astable (`U1`, `NE555DR`):**  
   El temporizador `U1` (valor en esquemático `NE555P`, MPN ensamblado `NE555DR` en `SOIC-8`) opera en configuración astable con `RESET` (Pin 4) y `VCC` (Pin 8) conectados a `+5 VDC`, `GND` (Pin 1) a tierra y `CV` (Pin 5) sin conexión. En reemplazo del potenciómetro de la versión original, la red de temporización queda fijada por `R1 = 2.2 kΩ` (entre `+5 VDC` y Pin 7 `DIS`), la serie `R2 + R103 = 10 kΩ + 51 kΩ = 61 kΩ` (entre Pin 7 `DIS` y los pines puenteados `THR/TRIG` 6 y 2) y el capacitor `C2 = 1 µF` hacia `GND`:

$$
f \approx \frac{1.44}{\bigl(R_1 + 2(R_2 + R_{103})\bigr) \cdot C_2} = \frac{1.44}{\bigl(2.2\text{ k}\Omega + 2 \times 61\text{ k}\Omega\bigr) \times 1\text{ }\mu\text{F}} \approx 11.6\text{ Hz}
$$

   Esto genera un tren de pulsos continuo en el Pin 3 (`Q`) de ~`11.6 Hz` con un ciclo de trabajo cercano al `50.9 %` ($t_{\text{HIGH}} \approx 43.8\text{ ms}$, $t_{\text{LOW}} \approx 42.3\text{ ms}$), suficiente para apreciar claramente el desplazamiento secuencial sin resultar demasiado lento durante pruebas de taller.

3. **Contador/decodificador Johnson de 10 salidas (`U2`, `CD4017BM96`) y matriz de LEDs (`R3–R102`, `D1–D10`):**  
   `U2` (valor en esquemático `4017`, MPN `CD4017BM96` en `SOIC-16`) recibe el reloj en Pin 14 (`CLK`), con Pin 16 (`VDD`) a `+5 VDC`, Pin 8 (`VSS`) a `GND`, y las entradas de control Pin 13 (`CLK INHIBIT`) y Pin 15 (`RESET`) conectadas a `GND` para conteo continuo en bucle (`Q0 → Q9`). El pin de acarreo `COUT` (Pin 12) permanece sin conexión.  
   Cada una de las 10 salidas activa una rama compuesta por **10 resistencias `100 Ω` (`0805`) en serie** ($R_{\text{eq}} = 1\text{ k}\Omega$ por rama, limitando la corriente de cada LED a ~`2.0–3.2 mA` según su caída directa $V_F$) conectadas al ánodo de su LED `0805` correspondiente y con el cátodo a `GND`:

| Salida `U2` (Pin) | Red KiCad | Rama serie (`10 × 100 Ω = 1 kΩ`) | LED | Color | Código LCSC |
| :---: | :--- | :--- | :---: | :--- | :---: |
| `Q0` (Pin 3) | `/Led_1` | `R3 – R12` | `D1` | Rojo | `C84256` |
| `Q1` (Pin 2) | `/Led_2` | `R13 – R22` | `D2` | Amarillo | `C2296` |
| `Q2` (Pin 4) | `/Led_3` | `R23 – R32` | `D3` | Verde | `C2297` |
| `Q3` (Pin 7) | `/Led_4` | `R33 – R42` | `D4` | Blanco | `C34499` |
| `Q4` (Pin 10) | `/Led_5` | `R43 – R52` | `D5` | Rojo | `C84256` |
| `Q5` (Pin 1) | `/Led_6` | `R53 – R62` | `D6` | Amarillo | `C2296` |
| `Q6` (Pin 5) | `/Led_7` | `R63 – R72` | `D7` | Verde | `C2297` |
| `Q7` (Pin 6) | `/Led_8` | `R73 – R82` | `D8` | Blanco | `C34499` |
| `Q8` (Pin 9) | `/Led_9` | `R83 – R92` | `D9` | Rojo | `C84256` |
| `Q9` (Pin 11) | `/Led_10` | `R93 – R102` | `D10` | Amarillo | `C2296` |

### Lista de Materiales (BOM Agrupado para PCBA)

Extraído de [`production/bom.csv`](production/bom.csv) y [`Desafio soldadura con R0805_NE555+CD4017.csv`](Desafio%20soldadura%20con%20R0805_NE555+CD4017.csv):

| Designator | Valor (Esquemático / Pieza) | Footprint (`bom.csv` / KiCad) | Cantidad | Código LCSC | Clasificación JLCPCB |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `C1, C2` | `1uF` (`1 µF`, 50 V X7R ±10%) | `0805` (`C_0805_2012Metric`) | `2` | `C28323` | `Basic` |
| `D1, D5, D9` | `led_red` (Rojo, NationStar `NCD0805R1`) | `0805` (`LED_0805_2012Metric`) | `3` | `C84256` | `Basic` |
| `D2, D6, D10` | `led_yellow` (Amarillo, Hubei KENTO `KT-0805Y`) | `0805` (`LED_0805_2012Metric`) | `3` | `C2296` | `Basic` |
| `D3, D7` | `led_green` (Verde, Hubei KENTO `KT-0805G`) | `0805` (`LED_0805_2012Metric`) | `2` | `C2297` | `Basic` |
| `D4, D8` | `led_white` (Blanco, Hubei KENTO `KT-0805W`) | `0805` (`LED_0805_2012Metric`) | `2` | `C34499` | `Basic` |
| `R1` | `2K2` (`2.2 kΩ`, ±1%, 1/8 W) | `0805` (`R_0805_2012Metric`) | `1` | `C17520` | `Basic` |
| `R2` | `10K` (`10 kΩ`, ±1%, 1/8 W) | `0805` (`R_0805_2012Metric`) | `1` | `C17414` | `Basic` |
| `R3–R102` | `100R` (`100 Ω`, ±1%, 1/8 W) | `0805` (`R_0805_2012Metric`) | `100` | `C17408` | `Basic` |
| `R103` | `51K` (`51 kΩ`, ±1%, 1/8 W) | `0805` (`R_0805_2012Metric`) | `1` | `C17737` | `Basic` |
| `U1` | `NE555P` (`NE555DR`, Texas Instruments) | `SOIC-8_3.9x4.9mm_P1.27mm` | `1` | `C7593` | `Extended` *(Promotional)* |
| `U2` | `4017` (`CD4017BM96`, Texas Instruments) | `SOIC-16_3.9x9.9mm_P1.27mm` | `1` | `C11349` | `Extended` |
| **Total PCBA** | **11 líneas únicas de BOM** | **100% SMD cara `Top`** | **`117`** | — | **`115 Basic` + `2 Extended`** |

**Elementos mecánicos y de conexión presentes en la PCB (excluidos del ensamblaje PCBA):**

| Designator | Valor | Footprint KiCad | Cantidad | Atributos de fabricación | Función |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `J1` | `Conn_01x02` | `TestPoint:TestPoint_2Pads_Pitch5.08mm_Drill1.3mm` | `1` | `DNP`, `Exclude from BOM` | Pads pasantes de alimentación `5 VDC` / `GND` |
| `H1–H4` | `MountingHole_Pad` | `MountingHole:MountingHole_2.7mm_M2.5_Pad_Via` | `4` | `Component Type: Other`, `Exclude from BOM`, `Exclude from Position Files` | Cuatro taladros M2.5 conectados a `GND` |

---

## 3. Lecciones Aprendidas: Flujo de Diseño para PCBA Económico (KiCad → JLCPCB)

### 3.1 Selección de Componentes y Ahorro de Costos (`Basic` vs. `Extended`)

En JLCPCB, las piezas **`Basic`** permanecen montadas de forma permanente en los alimentadores de las máquinas *pick-and-place* y no generan recargo de carga por línea de BOM. En cambio, las piezas **`Extended`** requieren carga manual de carrete por cada orden de trabajo (*Extended components fee*, aprox. `$3 USD` por referencia única).

- Todas las resistencias (`R1–R103`), capacitores (`C1, C2`) y LEDs de los cuatro colores (`D1–D10`) se eligieron dentro de la familia **`Basic` en encapsulado `0805`**, cubriendo **`115` de los `117` componentes** sin ningún cargo de preparación por cambio de carrete.
- Los dos circuitos integrados pertenecen al catálogo **`Extended`**:
  - **`NE555DR` (`C7593`)** figura como *Promotional Extended*, por lo que queda exento del cargo de carga en *Economic PCBA*.
  - **`CD4017BM96` (`C11349`)** es el único componente que dispara el cargo de cambio de carrete (**`Extended components fee: $3.09 USD`**).

> [!TIP]
> Antes de cerrar un diseño orientado a prototipos económicos, conviene reemplazar valores de pasivos poco comunes por valores `Basic` estándar (o combinaciones en serie como `R2 + R103 = 10 kΩ + 51 kΩ` en lugar de un potenciómetro o resistencia especial `Extended`) y verificar en el buscador de JLCPCB si los circuitos integrados disponibles cuentan con etiqueta *Promotional Extended*.

---

### 3.2 Lectura de Datasheets y Selección de Footprints Exactos

Un error frecuente en SMD es asociar un integrado por el nombre genérico "SOIC-16" sin verificar el ancho exacto del cuerpo indicado por el sufijo del **MPN (Manufacturer Part Number)** en la hoja de datos. Muchos datasheets de Texas Instruments agrupan en el mismo PDF múltiples variantes mecánicas de 16 pines (`D`, `NS`, `PW`, `N`).

Para validar el footprint de `U2` (`C11349` → **`CD4017BM96`**) se aplicó este flujo de verificación:

1. **Identificar el MPN exacto en la ficha de LCSC/JLCPCB:** `CD4017BM96` (Texas Instruments).
2. **Consultar la tabla *Package Option Addendum* del datasheet:** cruzar el MPN `CD4017BM96` para obtener el código de paquete **`D`** y el dibujo mecánico **`R-PDSO-G16`**, equivalente al estándar JEDEC **`MS-012AC`** (ancho de cuerpo nominal **`3.90 mm`**, longitud **`9.90 mm`**, paso `1.27 mm`).
3. **Descartar las variantes incompatibles del mismo PDF:** en el mismo documento aparece el encapsulado **`SOP-16` ancho (`NS` / plano `NS0016A`)** con cuerpo de **`5.3 × 10.2 mm`**, cuyos pads quedarían desalineados respecto a un `CD4017BM96` real.
4. **Asignar la huella exacta en KiCad:** `Package_SO:SOIC-16_3.9x9.9mm_P1.27mm` para `U2` (y análogamente `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` para `U1`, `NE555DR`).

---

### 3.3 Gestión de `DNP` y Atributos de Fabricación en KiCad

KiCad ofrece cuatro atributos distintos para controlar qué existe en el cobre, en el BOM y en el archivo CPL (*Pick & Place*). Confundirlos provoca errores graves en fábrica o componentes fantasma en el ensamblaje:

| Atributo en KiCad | ¿Se incluye en Gerbers / cobre / taladros? | ¿Se exporta en `bom.csv`? | ¿Se exporta en `positions.csv` (CPL)? | Uso aplicado en este proyecto |
| :--- | :---: | :---: | :---: | :--- |
| **`DNP` (Do Not Populate)** | **Sí** | Filtrable (excluido por *Fabrication Toolkit*) | **No** (cuando `EXCLUDE DNP = true`) | **`J1`** (los pads THT de `5 VDC` deben fabricarse en cobre y taladro, pero no soldarse en fábrica) |
| **`Exclude from BOM`** | **Sí** | **No** | Depende de los demás atributos | **`J1`** y **`H1–H4`** |
| **`Exclude from Position Files`** | **Sí** | Depende de `Exclude from BOM` | **No** | **`H1–H4`** |
| **`Exclude from Board`** | **No** | No relevante | **No** | **No usado** |

> [!WARNING]
> **Nunca marques `Exclude from Board` en conectores `DNP` ni en agujeros de montaje.** Ese atributo elimina por completo los pads, la máscara antisoldante y los taladros de los archivos Gerber/Excellon: te quedarías sin perforaciones para `J1` o sin los anillos de masa de `H1–H4`.

Además, la huella `MountingHole:MountingHole_2.7mm_M2.5_Pad_Via` (`H1–H4`) trae por defecto un pad conectado a red (`GND`) y suele quedar tipificada internamente con **`Component Type: SMD`** en propiedades del footprint. Aunque tenga `Exclude from BOM`, el generador de posiciones puede seguir incluyéndola en el CPL si la clasifica como pieza SMD. Al cambiar el **`Component Type` de `SMD` a `Other`** (y activar `Exclude from Position Files` y `Exclude from BOM`), `H1–H4` conservan su cobre y taladros en la PCB pero desaparecen limpiamente de `production/positions.csv`.

---

### 3.4 Exportación con *Fabrication Toolkit*

En lugar de exportar manualmente 10+ capas Gerber, dos archivos Excellon, BOM y CPL con convenciones de rotación distintas entre KiCad y JLCPCB, el paquete `production/` se generó con el plugin **Fabrication Toolkit** de KiCad (`fabrication-toolkit-options.json`):

```json
{
  "AUTO TRANSLATE": true,
  "AUTO FILL": true,
  "EXCLUDE DNP": true
}
```

- **`Apply automatic component translations` (`"AUTO TRANSLATE": true`):** aplica la tabla interna de corrección de rotaciones para alinear el origen Pin 1 de las librerías estándar de KiCad con la convención de JLCPCB. Por ejemplo, en este proyecto `U1` (`NE555P`) está colocado en KiCad con rotación `0°`, pero se exporta en `positions.csv` como **`270.0°`**, mientras `U2` (`4017`) pasa de `180°` en KiCad a **`90.0°`** en `positions.csv`.
- **`Automatic zone fill` (`"AUTO FILL": true`):** recalcula el relleno de todas las zonas de cobre (como los planos de `GND`) antes de trazar los Gerbers, evitando exportar planos desactualizados tras mover pistas o vías.
- **`Exclude DNP` (`"EXCLUDE DNP": true`):** omite automáticamente elementos marcados como `DNP` (como `J1`) del BOM y del archivo de posiciones.

---

### 3.5 Reglas de Compatibilidad para *Economic PCBA* en JLCPCB

Para que el pedido califique dentro de la línea **`Economic PCBA`** (la más económica en tarifa de setup y montaje) y mantenga utilidad pedagógica en las placas sin ensamblar, se fijaron los siguientes parámetros en el cotizador:

- **Acabado superficial `HASL (with lead)`:** *Economic PCBA* exige `HASL` o `ENIG` (excluye `OSP` en la línea económica estándar). `HASL` es la opción sin sobrecosto, evita el deterioro rápido de pads por oxidación y facilita la soldadura manual con estaño convencional en las 3 placas desnudas de práctica.
- **Ensamblaje en una sola cara (`Top Side`):** todo el montaje SMD (`117` piezas) se restringe a `F.Cu`, evitando un segundo paso de pasta/reflujo y pasando a tarifa *Standard PCBA*.
- **Cantidad mínima de ensamblaje (`2` PCBs de `5` fabricadas):** JLCPCB permite fabricar el mínimo de 5 PCBs y ensamblar solo **2 unidades** en *Economic PCBA*, logrando exactamente el equilibrio buscado: 2 unidades funcionales armadas en fábrica y 3 placas vírgenes para entrenar soldadura manual `0805`.
- **Panelizado y fiduciales (`Edge Rails / Fiducials: Added by JLCPCB`):** para tarjetas sueltas sin requisitos mecánicos especiales, dejar que JLCPCB agregue sus propios rieles de sujeción y marcas fiduciales temporales evita perder área útil de placa y no añade costo de panelizado ni depanelado manual.

---

### 3.6 Auditoría en el Visor 3D (*Component Placements*)

Incluso usando `AUTO TRANSLATE`, la revisión final en el visor 3D interactivo de JLCPCB (*Component Placements*) antes del checkout es indispensable:

1. **Verificación de Pin 1 en circuitos integrados (`U1`, `U2`):** confirmar que la muesca o punto de **Pin 1** del modelo 3D de `NE555DR` (`C7593`) y `CD4017BM96` (`C11349`) coincida exactamente con la marca circular y el pad 1 de la serigrafía en la PCB (`U1` a `270°` y `U2` a `90°` en `positions.csv`).
2. **Validación cruzada de polaridad en LEDs `0805` de distintos fabricantes:** aunque todos los LEDs comparten el mismo footprint `LED_0805_2012Metric` (con `Pad 1 = Cátodo` conectado a `GND` y `Pad 2 = Ánodo`), los modelos 3D cargados en el visor provienen de dos fabricantes distintos:
   - **NationStar (`C84256`, LED rojo):** muestra la marca física de cátodo en el cuerpo 3D con un estilo gráfico diferente al de los LEDs **Hubei KENTO (`C2296`, `C2297`, `C34499` — amarillo, verde y blanco)**.
   - En lugar de asumir que "todos giran igual a simple vista", se contrastó tanto la **banda verde/marca física de cátodo** en el encapsulado 3D como el indicador de polaridad **`+` / `-`** superpuesto por el visor DFM contra el pad conectado al plano `GND` (`180.0°` en `positions.csv` para `D1–D10`).

---

## 4. Análisis Detallado de Costos y Economía de Escala (Cotización Real JLCPCB)

La siguiente estructura de costos corresponde a la cotización real obtenida para fabricar **5 PCBs** y ensamblar **2 de ellas** bajo modalidad **Economic PCBA**, con despacho a **Puerto Montt, Chile**.

### 4.1 Desglose Completo de la Cotización

| Categoría | Concepto | Detalle | Costo (`USD`) |
| :--- | :--- | :--- | :---: |
| **Fabricación PCB (5 un.)** | Fabricación PCB base | 2 capas, `66.55 × 86.61 mm`, FR-4 `1.6 mm`, `HASL` (*Special Offer*) | `` `$4.00` `` |
| | Cobertura de vías (*Via Covering*) | `Tented` | `` `$0.00` `` |
| | **Subtotal PCB** | **5 placas fabricadas** | **`` `$4.00` ``** |
| **Economic PCBA (2 un.)** | `Setup Fee` | Preparación de máquina *pick-and-place* | `` `$8.24` `` |
| | `Stencil` | Plantilla metálica cortada por láser para pasta de soldadura | `` `$1.55` `` |
| | `Components` | `11` líneas únicas / `234` piezas totales (`2 × 117`) | `` `$2.74` `` |
| | `Extended components fee` | Carga de carrete manual (`CD4017BM96`, `C11349`) | `` `$3.09` `` |
| | `SMT Assembly` | Montaje automatizado (`234` colocaciones) | `` `$0.86` `` |
| | `Nitrogen reflow soldering` | Soldadura en horno de reflujo con atmósfera de nitrógeno | `` `$0.86` `` |
| | `Panel` / `Large Size` / `Build Time` | Sin sobrecostos (`2 días` PCB + `1–2 días` PCBA) | `` `$0.00` `` |
| | **Subtotal PCBA** | **Ensamblaje completo en cara `Top` de 2 unidades** | **`` `$17.34` ``** |
| **Subtotal Mercadería** | **Merchandise Total** | Peso estimado del paquete: **`~468.3 g`** | **`` `$21.34` ``** |
| **Logística e Impuestos (Chile)** | `Shipping Estimate` | *Global Standard Direct Line / DDP* (`13–22` días hábiles; carrito previo: `` `$11.02` ``) | `` `$11.27` `` |
| | `Customs duties & taxes` | Impuestos y gestión aduanera prepagada (*Delivered Duty Paid*) | `` `$6.20` `` |
| | **Subtotal Envío + DDP** | **Despacho puerta a puerta a Puerto Montt, Chile** | **`` `$17.47` ``** |
| **Total Final** | **Grand Total** | **5 PCBs (3 desnudas + 2 ensambladas) puestas en Chile** | **`` `$38.81 USD` ``** |

---

### 4.2 Análisis de Costo Unitario: Placas Desnudas vs. Placas Armadas

Al combinar en una misma orden **3 PCBs sin armar** y **2 PCBs ensambladas**, existen dos formas complementarias de imputar los `` `$17.47 USD` `` de envío e impuestos DDP:

| Escenario de Costeo | PCB sin armar (×3 un.) | Servicio PCBA + componentes (×2 un.) | PCB armada completa (×2 un.) | Comprobación del Lote |
| :--- | :---: | :---: | :---: | :--- |
| **1. Costo puro en fábrica** *(sin envío ni impuestos — base `` `$21.34 USD` ``)* | **`` `$0.80 USD` ``** (`$4.00 ÷ 5`) | **`` `$8.67 USD` ``** (`$17.34 ÷ 2`) | **`` `$9.47 USD` ``** (`$0.80 + $8.67`) | `3 × $0.80 + 2 × $9.47 = $21.34 USD` |
| **2. Puesta en Chile — Prorrateo proporcional al valor** *(factor `×1.81865` sobre `` `$21.34` ``)* | **`` `$1.45 USD` ``** (`$1.4549`) | **`` `$15.77 USD` ``** | **`` `$17.22 USD` ``** (`$17.2226`) | `3 × $1.4549 + 2 × $17.2226 = $38.81 USD` |
| **3. Puesta en Chile — Prorrateo equitativo por unidad física** *(`` `+$3.494 USD` ``/placa por `` `$17.47 ÷ 5` ``)* | **`` `$4.29 USD` ``** (`$4.294`) | **`` `$8.67 USD` ``** *(solo fábrica)* | **`` `$12.96 USD` ``** (`$12.964`) | `3 × $4.294 + 2 × $12.964 = $38.81 USD` |

---

### 4.3 Estructura de Costos Fijos vs. Variables (Por Qué Escala el Precio)

La economía de una orden PCBA está gobernada por la relación entre los costos fijos de preparación (*Non-Recurring Engineering*, NRE) y el costo variable de cada tarjeta adicional:

$$
C_{\text{fábrica}}(N) = C_{\text{PCB}}(N) + \frac{C_{\text{fijo, PCBA}}}{N} + C_{\text{comp}}(N) + C_{\text{SMT+Reflujo}}(N)
$$

A partir de la cotización real (`N = 2` unidades ensambladas):

- **Dominancia de los costos fijos de arranque (`Economic PCBA`):**  
  Sumando `Setup Fee` (`` `$8.24` ``) + `Stencil` (`` `$1.55` ``) + `Extended components fee` (`` `$3.09` ``), los costos fijos del ensamblaje ascienden a **`` `$12.88 USD` ``** —el **`74.3 %`** del total del servicio PCBA en `2` unidades, equivalente a `` `$6.44 USD` ``/placa— sin importar cuántas tarjetas se monten en la orden.
- **Costo variable marginal mínimo por placa adicional (`117` piezas SMD, `254` puntos de soldadura):**  
  En `N = 2`, los costos variables directos promedian **`` `~$2.23 USD` ``/placa**: `` `$1.37 USD` `` en componentes (`$2.74 ÷ 2`), `` `$0.43 USD` `` en montaje SMT (`` `~$0.0017 USD` `` por punto de soldadura) y `` `$0.43 USD` `` en reflujo con nitrógeno.
- **Lógica aduanera DDP a Chile verificada:**  
  El ítem `Customs duties & taxes` de la cotización real (`` `$6.20 USD` ``) corresponde exactamente al **`19 %` de IVA sobre el valor CIF** (`(Mercadería $21.34 + Flete $11.27) × 19 % = $6.196 ≈ $6.20 USD`, con `0 %` de arancel bajo el TLC Chile–China).
- **Dilución inmediata dentro del mismo lote de `5` PCBs:**  
  Ensamblar las **5 unidades** del lote mínimo diluye los `` `$12.88 USD` `` fijos de `` `$6.44 USD` `` a `` `$2.58 USD` ``/placa, bajando el costo total en fábrica por placa armada desde `` `$9.47 USD` `` hasta **`` `~$5.30 USD` ``** (`-44.1 %`).

---

### 4.4 Simulación de Economía de Escala: de 2 a 1 000 PCBs Ensambladas

Para visualizar cómo caen los costos unitarios al aumentar el volumen de producción de esta placa (`66.55 × 86.61 mm`, `117` componentes SMD), la siguiente proyección modela cuatro efectos reales de tarificación en JLCPCB y LCSC:

1. **Amortización `1/N` del NRE:** el *Setup*, esténcil y carga de carretes *Extended* se reparten entre todo el lote.
2. **Escalones del laminado PCB:** existe una tarifa promocional (`< 100 × 100 mm`) para `5` y `10` placas (`` `$4.00` `` y `` `$5.00 USD` ``); desde `20` unidades rige el costo estándar de ingeniería + área, y a partir de `100` y `1 000` cae el precio por $\text{m}^2$.
3. **Descuentos por volumen en LCSC:** al consumir **`100` resistencias `100 Ω` (`C17408`) por tarjeta**, un lote de `10` placas ya alcanza `1 000` resistencias y uno de `100` placas consume **2 carretes completos de `5 000` unidades**, además de activar quiebres de precio (`10+`, `100+`, `1 000+`) en `CD4017BM96` (`C11349`) y `NE555DR` (`C7593`).
4. **Límite de `Economic PCBA` (`30` placas sueltas) vs. `Standard PCBA` (`50+`):** *Economic PCBA* acepta hasta `30` tarjetas individuales por orden. A partir de `50` tarjetas individuales cambia a *Standard PCBA*, donde el costo fijo de arranque sube a `` `~$39.73 USD` `` (*Setup* `` `~$25.80` `` + *Stencil* `` `~$7.75` `` + `2` alimentadores *Extended* `` `~$6.18` ``).

| Cantidad (`N`) | Modalidad PCBA | PCB / u | Fijo PCBA / u (`%` Fáb.) | Componentes (`117` pzas) / u | SMT + Reflujo / u | **Costo Fábrica / u** | Total Lote Fábrica | **Puesta en Chile DDP / u** *(est.)* | Ahorro Fábrica vs. `N=2` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`2`** *(Real\*)* | `Economic` | `` `$0.80` `` | `` `$6.44` `` (`68.0 %`) | `` `$1.37` `` | `` `$0.86` `` | **`` `$9.47 USD` ``** | `` `$18.94` ``\* | **`` `$17.22 USD` ``**\* | *Base (`0.0 %`)* |
| **`5`** | `Economic` | `` `$0.80` `` | `` `$2.58` `` (`48.6 %`) | `` `$1.32` `` | `` `$0.60` `` | **`` `$5.30 USD` ``** | `` `$26.48` `` | **`` `$9.04 USD` ``** | **`-44.1 %`** |
| **`10`** | `Economic` | `` `$0.50` `` | `` `$1.29` `` (`36.2 %`) | `` `$1.25` `` | `` `$0.52` `` | **`` `$3.56 USD` ``** | `` `$35.58` `` | **`` `$5.88 USD` ``** | **`-62.4 %`** |
| **`20`** | `Economic` | `` `$0.83` `` | `` `$0.64` `` (`20.6 %`) | `` `$1.18` `` | `` `$0.47` `` | **`` `$3.12 USD` ``** | `` `$62.48` `` | **`` `$4.82 USD` ``** | **`-67.0 %`** |
| **`30`** | `Economic` *(Tope)* | `` `$0.72` `` | `` `$0.43` `` (`15.7 %`) | `` `$1.12` `` | `` `$0.46` `` | **`` `$2.73 USD` ``** | `` `$81.78` `` | **`` `$4.16 USD` ``** | **`-71.2 %`** |
| **`50`** | `Standard`\*\* | `` `$0.63` `` | `` `$0.79` `` (`27.4 %`) | `` `$1.05` `` | `` `$0.43` `` | **`` `$2.90 USD` ``**\*\* | `` `$145.03` `` | **`` `$4.19 USD` ``** | **`-69.4 %`** |
| **`100`** | `Standard` | `` `$0.54` `` | `` `$0.40` `` (`17.4 %`) | `` `$0.94` `` | `` `$0.41` `` | **`` `$2.29 USD` ``** | `` `$228.73` `` | **`` `$3.29 USD` ``** | **`-75.8 %`** |
| **`1 000`** | `Standard` | `` `$0.36` `` | `` `$0.04` `` (`2.6 %`) | `` `$0.76` `` | `` `$0.36` `` | **`` `$1.52 USD` ``** | `` `$1,519.73` `` | **`` `$2.12 USD` ``** | **`-84.0 %`** |

> [!NOTE]
> - **\* Orden real (`N = 2`):** se fabricó el mínimo de `5` PCBs (`` `$4.00 USD` ``, quedando `3` placas desnudas por `` `$2.40 USD` ``). La fila muestra los `` `$18.94 USD` `` de fábrica imputables a las `2` tarjetas ensambladas y su valor nacionalizado prorrateado de la Sección 4.2 (`` `$17.22 USD` ``). Para `N ≥ 5`, la columna *Puesta en Chile DDP / u* proyecta flete escalado por peso (`~45 g`/PCB) + `19 %` de IVA sobre `(Fábrica + Flete)`.
> - **\*\* Salto de `30 → 50` placas y optimización por panelizado:** al superar `30` tarjetas individuales entra *Standard PCBA* (`` `~$39.73 USD` `` de NRE fijo). Sin embargo, si se **paneliza** el diseño en matriz `2 × 2` (`133.1 × 173.2 mm < 250 × 250 mm`), `13` paneles entregan **`52` placas** permaneciendo dentro de *Economic PCBA* y reduciendo el costo de fábrica a **`` `~$2.38 USD` ``/placa**.

![Curva de Economía de Escala: Costo Unitario por PCB Armada (USD)](docs/diagrams/economia_escala_pcba.png)

*(**Barras:** costo unitario en fábrica Ex-Works. **Línea:** costo unitario estimado puesto en Chile con flete + `19 %` IVA DDP. Fuente editable Draw.io: [`docs/diagrams/economia_escala_pcba.drawio`](docs/diagrams/economia_escala_pcba.drawio)).*

#### Lecturas Clave por Tramo de Escala

- **Lote de `10` unidades (Punto dulce para docencia y talleres):** aprovecha al límite la tarifa promocional de `10` PCBs `< 100 × 100 mm` (`` `$5.00 USD` `` → `` `$0.50 USD` ``/PCB), alcanza las `1 000` resistencias `100 Ω` y divide por `5` el impacto del *Setup* PCBA respecto a `N = 2`. El costo en fábrica cae **`62.4 %`** (de `` `$9.47` `` a **`` `~$3.56 USD` ``/u**) y puesto en Chile baja de `` `$17.22` `` a **`` `~$5.88 USD` ``/u** (`-65.9 %`).
- **Lotes de `20` y `30` unidades (Fin de la promo PCB y techo de *Economic PCBA*):** en `20` unidades termina el subsidio de laminado (`$0.50 → $0.83 USD`/PCB), por lo que el ahorro unitario se modera; aun así, en `30` placas (tope para placas individuales en *Economic PCBA*), los costos fijos ya pesan apenas `` `$0.43 USD` ``/placa (`15.7 %`) y el costo de fábrica llega a **`` `~$2.73 USD` ``/u**.
- **Lote de `50` unidades (La "joroba" de *Standard PCBA*):** ilustra un fenómeno contraintuitivo real: pasar de `30` a `50` placas sueltas **sube** ligeramente el costo unitario en fábrica (`` `~$2.73 → ~$2.90 USD` ``) porque el NRE fijo casi se triplica al entrar a *Standard PCBA*. El remedio DFM es el **panelizado `2 × 2` con *V-Cut* o *mouse-bites*** (`52` placas en `13` paneles), manteniendo *Economic PCBA* a **`` `~$2.38 USD` ``/u**.
- **Lotes de `100` y `1 000` unidades (Carretes industriales y desaparición del NRE):** en `100` placas se compran `10 000` resistencias `100 Ω` (`2` carretes completos) y `CD4017BM96` baja al tramo `100+` (`` `~$0.51 USD` ``), alcanzando **`` `~$2.29 USD` ``/u** en fábrica. A escala de **`1 000` unidades** (`117 000` componentes montados y `254 000` soldaduras), el costo fijo NRE se vuelve despreciable (**`` `$0.04 USD` ``/placa**, `2.6 %`), el BOM completo de `117` piezas cuesta solo **`` `~$0.76 USD` ``** (`` `$0.0065 USD` `` promedio por pieza) y cada placa ensamblada termina costando **`` `~$1.52 USD` `` en fábrica (`-84.0 %`)** o **`` `~$2.12 USD` `` puesta en Chile (`-87.7 %`)**.

---

## 5. Estructura del Repositorio e Instrucciones de Reproducción

### Árbol de Directorios

```text
Desafio soldadura con R0805_NE555+CD4017/
├── Desafio soldadura con R0805_NE555+CD4017.kicad_pro   # Configuración del proyecto en KiCad 10
├── Desafio soldadura con R0805_NE555+CD4017.kicad_sch   # Esquemático 100% SMD con campos LCSC y DNP
├── Desafio soldadura con R0805_NE555+CD4017.kicad_pcb   # Diseño PCB (2 capas, 66.55 × 86.61 mm, cara Top)
├── Desafio soldadura con R0805_NE555+CD4017.csv         # BOM agrupado exportado desde el esquemático
├── Esquematico.pdf                                      # Esquemático en PDF para lectura rápida
├── fabrication-toolkit-options.json                     # Opciones guardadas de Fabrication Toolkit
├── .kicad-happy.json                                    # Configuración de caché y tracking Git para kicad-happy
├── analysis/                                            # Resultados deterministas de kicad-happy, ngspice y ERC/DRC
│   ├── manifest.json                                    # Índice y trazabilidad de corridas (para diffs entre revisiones)
│   └── 2026-12-25_0749/                                 # Salidas JSON (esquemático, PCB, EMC, SPICE, parásitos, Gerbers, LCSC)
├── datasheets/                                          # Hojas de datos oficiales de TI usadas en la verificación
│   ├── CD4017B_TI.pdf                                   # CD4017BM96 (SCHS027C)
│   └── NE555DR_C7593.pdf                                # NE555DR (SLFS022H)
├── bom/
│   └── ibom.html                                        # Interactive HTML BOM con columna LCSC para montaje manual
├── docs/
│   ├── diagrams/                                        # Diagramas Draw.io (.drawio editables + exportaciones PNG)
│   │   ├── arquitectura_circuito.drawio
│   │   ├── arquitectura_circuito.png
│   │   ├── economia_escala_pcba.drawio
│   │   ├── economia_escala_pcba.png
│   │   ├── retorno_emc_gp001_rp001.drawio
│   │   ├── retorno_emc_gp001_rp001.drawio.png
│   │   ├── triaje_hallazgos_pcb.drawio
│   │   └── triaje_hallazgos_pcb.drawio.png
│   └── review/                                          # Informes de revisión de diseño (patrón *review*.md)
│       ├── design_review_report.md                      # Informe técnico completo
│       └── guia_pedagogica_revision_pcb.md              # Guía didáctica para interpretar informes y mejorar PCBs
├── production/                                          # Paquete listo para subir a JLCPCB (PCB + Economic PCBA)
│   ├── Desafio_soldadura_con_R0805_NE555CD4017.zip      # Gerbers (.gtl/.gbl/.gts/.gbs/.gtp/.gbp/.gto/.gbo/.gm1) y taladros (.drl)
│   ├── bom.csv                                          # Lista de materiales agrupada (11 líneas, columna LCSC Part #)
│   ├── positions.csv                                    # Pick & Place (CPL) con 117 componentes en cara top y rotación traducida
│   ├── designators.csv                                  # Índice de designadores de la placa
│   └── netlist.ipc                                      # Netlist IPC-D-356 para verificación eléctrica en fábrica
└── README.md                                            # Documentación técnica y caso de estudio PCBA
```

> [!NOTE]
> El archivo comprimido de Gerbers y taladros generado por *Fabrication Toolkit* se encuentra en [`production/Desafio_soldadura_con_R0805_NE555CD4017.zip`](production/Desafio_soldadura_con_R0805_NE555CD4017.zip) e incluye `13` archivos (capas de cobre, máscara, pasta, serigrafía, contorno `Edge_Cuts`, taladros `PTH`/`NPTH` y mapas de perforación).

### Cómo Regenerar los Archivos de Fabricación desde KiCad

1. **Instalar el plugin *Fabrication Toolkit*** en KiCad 10 (*Plugin and Content Manager* → *Fabrication Toolkit*).
2. **Abrir la PCB** ([`Desafio soldadura con R0805_NE555+CD4017.kicad_pcb`](Desafio%20soldadura%20con%20R0805_NE555+CD4017.kicad_pcb)) y confirmar las propiedades de exclusión si agregaste componentes nuevos (`DNP` para pads sin montaje; `Component Type: Other` + `Exclude from Position Files` para agujeros de montaje).
3. **Ejecutar *Generate Fabrication Files*** desde el botón/menú del plugin verificando que estén activas las tres opciones de [`fabrication-toolkit-options.json`](fabrication-toolkit-options.json):
   - `Apply automatic component translations` (`true`)
   - `Automatic zone fill` (`true`)
   - `Exclude DNP` (`true`)
4. **Cargar en JLCPCB:**
   - **Paso PCB:** subir `production/Desafio_soldadura_con_R0805_NE555CD4017.zip`, seleccionar `2 Layers`, `1.6 mm`, `HASL (with lead)`, `Tented` vías y cantidad `5`.
   - **Paso PCBA:** activar **PCB Assembly**, seleccionar **Economic**, `Top Side`, cantidad de ensamblaje (`2` o `5`), `Edge Rails/Fiducials: Added by JLCPCB`, y cargar `production/bom.csv` junto con `production/positions.csv`.
   - **Paso obligatorio previo al pago:** revisar cada componente en el visor 3D (**Component Placements**), verificando Pin 1 en `U1`/`U2` y la orientación de cátodo (`GND`) de `D1–D10`.

### Historial y Evolución del Proyecto

- **Agosto 2022:** Diseño de la placa original mixta/THT como entrenador de soldadura `0805`.
- **Junio 2023 (`V1.00`):** Publicación inicial del repositorio en GitHub.
- **Diciembre 2026 (`V1.1`):** Rediseño completo a versión **100% SMD** (`SOIC-8`, `SOIC-16` y `0805`), reemplazo del potenciómetro por `R2 + R103`, asignación de códigos **LCSC**, exportación de `production/` en **KiCad 10** y validación real de cotización **Economic PCBA** en JLCPCB.

### Ideas de Mejora Futura (TO-DO)

- Agregar un *pin header* con las 10 salidas del `CD4017` para encadenar o probar múltiples tarjetas de práctica en cascada usando un único bloque oscilador/contador.
- Reemplazar o complementar `J1` con un conector USB-C (alimentación 5 V) o JST `XH2.54` para energización inmediata sin cables soldados.
- ~~Reemplazar el potenciómetro THT por resistencias fijas `0805`~~ *(Completado en la versión 100% SMD)*.

---

## 6. Revisión de Diseño Automatizada (`kicad-happy` + `ngspice`)

Este repositorio incluye una revisión completa de diseño ejecutada con [`kicad-happy`](https://github.com/aklofas/kicad-happy) y **`ngspice-42`**, siguiendo las convenciones de almacenamiento del propio plugin:

- **`analysis/` + [`.kicad-happy.json`](.kicad-happy.json):** `kicad-happy` define `analysis/` (indexada por [`analysis/manifest.json`](analysis/manifest.json)) como ubicación estándar de sus salidas JSON. Aquí se fijó `"track_in_git": true` en `.kicad-happy.json` para versionar los resultados junto con el proyecto (por defecto `kicad-happy` ignora los JSON en Git y rastrea solo el manifiesto).
- **`datasheets/`:** carpeta estándar donde `kicad-happy` busca las hojas de datos PDF para verificación contra fabricante.
- **`docs/review/`:** `kicad-happy` **no** impone una ruta fija para los informes en Markdown (solo recomienda nombres con el patrón `*review*.md` para detectarlos automáticamente en el cálculo de *Previous Review Delta*), por lo que ambos informes se almacenan en `docs/review/`.

| Recurso | Descripción |
| :--- | :--- |
| [**`docs/review/design_review_report.md`**](docs/review/design_review_report.md) | Informe técnico completo: verificación contra datasheets de TI, esquemático, PCB, simulación `ngspice-42`, parásitos, EMC `--spice-enhanced`, Gerbers, DRC/ERC y auditoría JLCPCB/LCSC. |
| [**`docs/review/guia_pedagogica_revision_pcb.md`**](docs/review/guia_pedagogica_revision_pcb.md) | Guía didáctica para aprender a interpretar informes de revisión y mejorar diseños de PCB y sistemas embebidos (con diagramas Draw.io). |
| [**`analysis/`**](analysis/) · [`manifest.json`](analysis/manifest.json) | Salidas estructuradas en JSON de la corrida [`2026-12-25_0749`](analysis/2026-12-25_0749/) para trazabilidad y diffs en futuras revisiones. |
| [**`datasheets/`**](datasheets/) | Hojas de datos oficiales de Texas Instruments (`NE555DR` `SLFS022H` y `CD4017B` `SCHS027C`). |

> [!NOTE]
> **Veredicto actual:** *Apto con corrección recomendada antes de un nuevo pedido*. La placa es eléctricamente coherente y pasa el DRC actual, pero [`design_review_report.md`](docs/review/design_review_report.md) documenta un hallazgo DFM importante (**distancia cobre a borde `0.000–0.001 mm`**, oculta al DRC por `min_copper_edge_clearance: 0.0` en `.kicad_pro`), además de mejoras recomendadas para `V1.2` (margen lógico `V_OH`/`V_IH` a 5 V, desacoplo de `U2`, `10 nF` en `U1.5`, protección de polaridad y carga del campo `MPN`).
