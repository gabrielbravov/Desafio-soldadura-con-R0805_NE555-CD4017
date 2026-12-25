# Guía Pedagógica: Cómo Interpretar un Informe de Revisión PCB y Mejorar tus Diseños

Esta guía traduce el informe técnico [`design_review_report.md`](design_review_report.md) a conceptos prácticos de ingeniería de hardware. Está escrita pensando en tu perfil: **tienes base sólida en teoría de circuitos, dispositivos y electromagnetismo**, pero quieres construir el criterio práctico que normalmente solo se aprende diseñando varias placas (y cometiendo algunos errores caros) en sistemas embebidos y manufactura JLCPCB.

---

## 0. Cómo leer un informe de revisión como un ingeniero senior

Cuando corres un analizador automático (`kicad-happy` + `kicad-cli` + `ngspice`), salen docenas de alertas. El primer error del principiante es leer todo como "verdad absoluta" o ignorar todo porque "ya dio `DRC = 0`".

### Qué significa la "Base de Evidencia" y la Confianza

| Etiqueta | Qué significa realmente | Qué tanto confiar |
| :--- | :--- | :--- |
| **`Datasheet-verified`** | Se contrastó un dato contra el PDF oficial del fabricante (página/tabla citada). | **Máxima** (la física manda). |
| **`Raw-file verified`** | Se comprobó en el texto real de `.kicad_sch`, `.kicad_pcb`, `.kicad_pro` o Gerbers. | **Máxima** respecto a lo que *se dibujó*, no garantiza que sea correcto físicamente. |
| **`Analyzer-derived` (`deterministic`)** | Un script midió geometría o topología sin adivinar (ej. `distance = 5.62 mm`). | **Alta**, pero verifica si la regla aplica a tu circuito. |
| **`Analyzer-derived` (`heuristic`)** | Una regla práctica ("rule of thumb"), como cruzar un corte del plano `GND`. | **Depende del contexto** (frecuencia, corriente, tipo de señal). |
| **`Inference-only`** | Razonamiento ingenieril sin dato directo del PDF/archivo. | **Útil para investigar**, no para asegurar "verificado". |

### La trampa de los dos extremos (ambas ocurrieron en *esta misma placa*)

- **Trampa A — "`DRC = 0` significa que está lista para fabricar":** **FALSO.** En tu placa, KiCad DRC reportó `0` errores de cobre, pero el archivo `.kicad_pro` tenía `min_copper_edge_clearance = 0.0`. Resultado: el cobre llega al borde exacto (`0.000 mm`) sin que DRC avise nada.
- **Trampa B — "`EMC reportó 5 errores` significa que la placa no sirve":** **FALSO.** Esos 5 errores (`GP-001`) ocurren en pistas de LEDs a **`11.6 Hz`**. La misma regla sería grave en un reloj SPI de `20 MHz`, pero es inofensiva en un indicador visual lento.

![Flujo de triaje de hallazgos en revisión PCB](../diagrams/triaje_hallazgos_pcb.drawio.png)

*Fuente editable Draw.io:* [`triaje_hallazgos_pcb.drawio`](../diagrams/triaje_hallazgos_pcb.drawio)

---

## 1. Lección 1 — DFM y Reglas de Diseño en KiCad: de tu pantalla a la fresadora de JLCPCB

### Por qué `0.000 mm` de cobre al borde es un problema real
En KiCad el contorno `Edge.Cuts` parece una línea perfecta de espesor cero. En la fábrica de JLCPCB es una **fresa mecánica** (o una cuchilla de *V-cut* en paneles) con tolerancia mecánica típica de `±0.1–0.2 mm`.

Cuando `F.Cu` es `+5Vdc` y `B.Cu` es `GND` y ambos planos se rellenan hasta `0.000 mm` del borde:
1. La fresa **corta cobre expuesto** en todo el perímetro de la tarjeta.
2. Puede generar **rebabas metálicas** o delaminación en las esquinas, acercando peligroso cobre `+5 V` al cobre `GND` a lo largo del espesor `1.6 mm` (y peor aún en un chasis metálico o montaje con manos).
3. En la práctica, el ingeniero CAM de JLCPCB suele **recortar el plano** manualmente (`pullback`) o frenar la orden. Es mejor que tú controles esa geometría explícitamente en KiCad.

### Valores recomendados en KiCad para proyectos con JLCPCB (2 capas)
No copies el mínimo absoluto de fábrica salvo que realmente lo necesites; trabaja con márgenes cómodos en *Board Setup → Design Rules → Constraints*:

| Parámetro en KiCad | En tu `.kicad_pro` actual | Mínimo absoluto JLCPCB (2L) | Recomendado "seguro" para todos tus proyectos |
| :--- | :---: | :---: | :---: |
| **`Copper to edge clearance`** | `0.0 mm` *(peligroso)* | `0.30 mm` *(V-cut: `0.4–0.5 mm`)* | **`0.50 mm`** |
| **`Minimum clearance`** | `0.0 mm` | `0.127 mm` (`5 mil`) | **`0.15 mm` – `0.20 mm`** |
| **`Minimum track width`** | `0.0 mm` | `0.127 mm` (`5 mil`) | **`0.15 mm`** (señal) / **`0.3–1.0 mm`** (potencia) |
| **`Minimum via diameter / drill`** | `0.50 / 0.30 mm` | `0.45 / 0.20 mm` | **`0.60 / 0.30 mm`** (o `0.8 / 0.4` como usaste) |
| **`Minimum via annular width`** | `0.10 mm` | `0.125 mm` | **`0.15 mm`** |
| **`Minimum silk clearance`** | `0.0 mm` | — | **`0.15 mm`** (texto ≥ `0.8 mm` alto, `0.15 mm` trazo) |

> **Regla práctica:** Guarda estos valores en una plantilla de KiCad y úsala al crear cada proyecto nuevo. Así DRC se convierte en un verdadero guardián DFM desde el día 1.

---

## 2. Lección 2 — Física de Semiconductores Aplicada: Niveles Lógicos e Impedancia de Salida

Esta es el área donde tu formación en electrónica te da una ventaja enorme en hardware digital/embebido.

### El caso real de tu placa: `NE555DR` bipolar → `CD4017BM96` CMOS a `5 V`
- El **`NE555` clásico es bipolar (TTL)**: su salida en alto (`OUT`, pin 3) usa una etapa tipo **Darlington**, por lo que no puede llegar a $V_{CC}$. Pierde aproximadamente dos caídas base-emisor más saturación:
  $$V_{OH} \approx V_{CC} - 2V_{BE} - V_{CE(\text{sat})} \approx 5.0 - 1.4 - 0.2 \approx 3.4\text{ V}$$
  *(En el datasheet `SLFS022H` pág. 5 se garantiza `2.75 V min / 3.3 V typ` a `I_OH = -100 mA`; en la carga casi nula de un pin CMOS suele rondar `3.3–3.6 V`.)*
- El **`CD4017B` es CMOS serie 4000B**: su entrada `CLK` exige típicamente el **70% de $V_{DD}$** para garantizar un `'1'` lógico. El datasheet `SCHS027C` pág. 3-53 especifica **`V_IH(min) = 3.5 V`** a `VDD = 5 V`.

### La desigualdad universal que debes revisar en *toda* interfaz digital
Para que un diseño funcione en producción (no solo a `25 °C` en tu escritorio, sino también a `0 °C`, `60 °C` y con distintas partidas de silicio):

$$V_{OH(\min,\text{emisor})} > V_{IH(\min,\text{receptor})} \qquad \text{y} \qquad V_{OL(\max,\text{emisor})} < V_{IL(\max,\text{receptor})}$$

En sistemas embebidos esto aparece **todo el tiempo**:
- Microcontrolador `3.3 V` manejando un sensor/módulo `5 V` (muchos aceptan `3.3 V`, otros exigen `0.7 × 5 = 3.5 V` → *level shifter* o `74HCT`).
- Pin GPIO `3.3 V` excitando el gate de un MOSFET no *logic-level* (no satura completamente, se calienta y falla).
- En tu placa `NE555 → CD4017`: con un simple **pull-up de `10 kΩ`** a `5 V`, o cambiando a **`TLC555`/`LMC555` (CMOS)**, o subiendo a `6–9 V`, el margen de ruido pasa de `~0 V` a `> 1.4 V`.

### Impedancia de salida real vs fuente ideal
Al calcular los LEDs, la fórmula de libro es $I_{LED} = (V_{CC} - V_F)/R$. Pero un pin CMOS `CD4017B` a `5 V` **no es una fuente ideal**: su transistor PMOS superior tiene una resistencia efectiva enorme (`SCHS027C`: `V_DD - V_O = 2.5 V @ 3.2 mA typ` → **`R_OH ≈ 780 Ω`** típica, y hasta **`~1.56 kΩ`** en peor caso).

Por eso, con `R = 1 kΩ`, un LED verde ($V_F \approx 2.85\text{ V}$) no recibe `2.15 mA`, sino apenas **`~1.2 mA`** (y `~0.7 mA` en peor caso). En microcontroladores modernos (STM32, ESP32) `R_OH` suele ser mucho menor (`20–50 Ω`), pero sigue existiendo: **siempre revisa las curvas `V_OH` vs `I_OH` en el datasheet** antes de dimensionar LEDs, pull-ups o cargas capacitivas.

---

## 3. Lección 3 — Desacoplo, PDN y Capacitores Reales (Puente hacia Embebidos)

En teoría de circuitos, un capacitor es $Z_C = 1/(j\omega C)$ y parece infinito a DC y cero a alta frecuencia. En una PCB real, es un **circuito $RLC$ serie**:

$$Z(j\omega) = ESR + j\omega \cdot ESL + \frac{1}{j\omega C}$$

La simulación `ngspice-42` de tu capacitor **`C1` (`1 µF` `0805`)** mostró exactamente este comportamiento:
- A `100 kHz`: domina la parte capacitiva (`Z = 1.59 Ω`).
- A **`5.31 MHz` (SRF — Frecuencia de Autorresonancia)**: se cancelan $X_L$ y $X_C$ y queda solo **`ESR = 0.05 Ω`**.
- Por encima de `5.3 MHz`: **deja de comportarse como capacitor y actúa como inductor**, porque la inductancia parásita (`ESL ≈ 0.9 nH`) domina.

### Qué aporta la PCB a esa inductancia
- Una pista fina típica aporta **`~0.8–1.0 nH/mm`**.
- Una vía estándar aporta **`~0.5–1.0 nH`** (en `extract_parasitics.py`, las 2 vías de `/5Vdc` sumaron **`1.33 nH`**).

A **`11.6 Hz`** (tu placa), `5.6 mm` de pista (`~5 nH`) tiene una reactancia despreciable (`X_L ≈ 0.36 µΩ`). Por eso compartir `C1` entre `U1` y `U2` funciona sin problemas aquí.

En cambio, en un **ESP32, RP2040 o STM32**, los flancos de reloj y conmutación interna ocurren en `1–2 ns` (energía hasta cientos de MHz). Con $V = L \cdot \frac{dI}{dt}$, apenas `5 nH` frente a un pulso de `100 mA / 1 ns` producen una caída de **`0.5 V` instantánea** en `VDD`: *brownout resets*, fallas de memoria flash o lecturas ADC ruidosas.

### Reglas de oro de desacoplo para todas tus futuras placas
1. **Un `100 nF` cerámico por cada par `VDD/GND` de cada IC**, colocado **a `< 2–3 mm`** del pin de alimentación.
2. **Camino más corto posible:** `VDD pad → Cap → vía a GND plano` (sin pasear el cobre).
3. **Recuerda el *DC bias* en MLCC:** un capacitor X5R/X7R de `6.3 V` polarizado a `5 V` puede perder el **50–70% de su capacitancia real**. Usar capacitores de **`50 V` para un riel de `5 V`** (como hiciste con `C1/C2` `CL21B105KBFNNNE`) fue una **excelente decisión** que mantiene casi toda su capacitancia nominal.
4. **Pines de referencia interna:** en el `NE555`, el pin 5 (`CONT`) se conecta al divisor interno `2/3 VCC`; agregar `10 nF` a `GND` evita que ruido en `VCC` module los umbrales del oscilador (jitter).

---

## 4. Lección 4 — Planos de Referencia, Corrientes de Retorno y EMC

La electricidad **siempre cierra un lazo**. La pregunta clave es: *¿por dónde vuelve la corriente de retorno?*
- **En DC y baja frecuencia:** elige el camino de **mínima resistencia** (se reparte por todo el plano `GND`).
- **En alta frecuencia / flancos rápidos:** elige el camino de **mínima inductancia**, es decir, **justo debajo de la pista de señal** (para minimizar el área del lazo y el campo magnético).

El ancho de banda efectivo de una señal digital no depende solo de su frecuencia de repetición (`11.6 Hz`), sino de su **tiempo de subida ($t_r$)**:

$$f_{\text{bw}} \approx \frac{0.35}{t_r}$$

Un reloj de `1 Hz` con flanco de `1 ns` tiene armónicos hasta `350 MHz`. En tu placa, el `CD4017B` a `5 V` es lento (`t_r ≈ 100 ns`, $f_{\text{bw}} \approx 3.5\text{ MHz}$) y entrega poca corriente (`~1.5 mA`), por lo que los hallazgos EMC no te afectarán.

![Corrientes de retorno en PCB de 2 capas: GP-001 y RP-001](../diagrams/retorno_emc_gp001_rp001.drawio.png)

*Fuente editable Draw.io:* [`retorno_emc_gp001_rp001.drawio`](../diagrams/retorno_emc_gp001_rp001.drawio)

### Cómo evitar `GP-001` y `RP-001` en tus futuras PCBs
- **En 2 capas:** dedica **`B.Cu` casi al 100% a un plano `GND` continuo**. Si necesitas cruzar dos pistas en `B.Cu`, haz **puentes cortos** (no cortes largos de lado a lado). Si una señal rápida cambia de capa, pon una **vía de `GND` (*stitching via*) pegada al lado de la vía de señal**.
- **En 4 capas (recomendado para USB, Wi-Fi/BLE, Ethernet, audio o Buck/Boost):** el stackup `F.Cu (Señal+Pwr) / In1 (GND continuo) / In2 (GND o Pwr) / B.Cu (Señal+Pwr)` reduce las emisiones ~`15–20 dB` casi automáticamente, y en JLCPCB hoy es muy económico para placas `< 100 × 100 mm`.

---

## 5. Lección 5 — Cómo Leer la Simulación SPICE (`ngspice`) y Cuidarse de Falsas Topologías

Cuando `kicad-happy` corre `ngspice`, devuelve uno de estos estados:
- **`pass`**: la simulación midió un valor dentro de tolerancia respecto a la teoría.
- **`warn` / `fail`**: hubo desviación relevante o el circuito no cumple un umbral esperado (revisar el `.cir`!).
- **`info`**: midió un comportamiento (ej. `Z(1 MHz)` de un capacitor) sin un límite de aprobación fijo.
- **`skip`**: la subred no es simulable automáticamente (p. ej. un integrado sin modelo SPICE).

### El mejor aprendizaje de esta corrida: `R103/C2`
El analizador clasificó **`R103 (51 kΩ)` + `C2 (1 µF)`** como un *filtro pasa-bajos RC* y `ngspice-42` simuló:
- Esperado: `3.12 Hz`
- Simulado: `3.11328 Hz`, fase `-44.93°`, error **`0.24%`** (`pass`).

**¡Pero en tu circuito `R103/C2` NO es un filtro pasa-bajos!** Es la red de temporización astable del `NE555` (en serie con `R2 = 10 kΩ`). Lo que enseña esto es fundamental:
> **SPICE siempre resuelve con exactitud matemática el modelo que le entregaron.** Tú, como ingeniero, debes revisar el `.cir` (o el tipo de subcircuito) para confirmar que la topología detectada coincide con la función real del circuito.

Además, recuerda el detalle práctico que vimos con `--parasitics`: si las redes no tienen **nombre explícito coincidente** entre esquemático y PCB (ej. `__unnamed_4` vs `Net-(U1-THR)`), el script no inyecta los parásitos en ese banco. **Nombrar tus redes críticas** (`CLK`, `PWM_LED`, `THR_TRIG`, `I2C_SDA`) mejora tanto tu lectura del esquemático como la precisión de las herramientas automáticas.

---

## 6. Lección 6 — Robustez Física, Metadatos y Disciplina de Producción

1. **Protección de entrada en placas alimentadas externamente:**
   - **Diodo Schottky en serie** (ej. `SS14`): simple, barato, caída `~0.25–0.35 V` (irrelevante a `5 V`, notable en baterías `3.3 V`).
   - **MOSFET canal P en *high-side***: caída casi cero ($I \cdot R_{DS(\text{on})}$), ideal en sistemas embebidos a batería.
   - **Conector polarizado (`JST-XH`, `USB-C`)**: evita errores humanos antes de que ocurran.
2. **Por qué buscar `ERC = 0` (evitar "fatiga de alertas"):** tu esquemático tuvo `314` advertencias (`297` `endpoint_off_grid`). Cuando hay cientos de avisos benignos, es facilísimo no ver **el único aviso real**. Mantén el editor de esquemáticos siempre en la rejilla estándar (`50 mil` = `1.27 mm`).
3. **Metadatos `MPN` + `LCSC`:** `LCSC` (`Cxxxxx`) asegura la compra en JLCPCB; **`MPN`** (ej. `NE555DR`, `CD4017BM96`, `CL21B105KBFNNNE`) es independiente del distribuidor y es lo que necesitan los scripts de revisión térmica, ciclo de vida y *fab release gate*. Conviene llenar **ambos campos** en KiCad.
4. **Serigrafía e higiene de repositorio:**
   - Actualiza **versión y fecha** en cada iteración (`V1.0`/`Agosto 2022` quedó desactualizado respecto al tag `V1.1`).
   - Revisa `silk_overlap` para que ningún texto pise contornos o referencias (ayuda mucho a quien suelda a mano).
   - No dejes carpetas antiguas de Gerbers (`_GERBERS/` de 2022) al lado de `production/`: evita accidentes caros al subir archivos.
5. **Revisión 3D en JLCPCB:** aunque `AUTO TRANSLATE` en *Fabrication Toolkit* es excelente, **nunca** pagues un PCBA sin inspeccionar el visor 3D (muesca Pin 1 de ICs y marca física de cátodo en LEDs/diodos, sobre todo cuando mezclas fabricantes).

---

## 7. Checklist Reutilizable para tus Futuras PCBs y Ejercicio Práctico (`V1.2`)

### Checklist rápido de 4 fases (para guardar y usar en cada proyecto)
- **Fase 1 — Esquemático:** rejilla `50 mil`; redes críticas nombradas; entradas de ICs CMOS sin pines flotantes; márgenes $V_{OH}/V_{IH}$ y $V_{OL}/V_{IL}$ verificados en datasheets; `100 nF` por cada pin `VDD` de IC; protección de polaridad/ESD en conectores externos; campos `MPN` y `LCSC` completos; `ERC = 0` errores.
- **Fase 2 — Layout PCB:** reglas de `Board Setup` cargadas (`edge clearance = 0.50 mm`, `clearance = 0.15 mm`); `100 nF` a `< 2–3 mm` de cada IC; plano `GND` continuo sin cortes largos; *stitching vias* junto a transiciones de señales rápidas; serigrafía legible con versión, fecha y marcas `+`/`-` o Pin 1; `DRC = 0` errores.
- **Fase 3 — Pre-JLCPCB:** exportar con *Fabrication Toolkit* (`AUTO TRANSLATE`, `AUTO FILL`, `EXCLUDE DNP`); revisar `production/bom.csv` y `positions.csv`; verificar rotación 3D en JLCPCB antes del checkout.
- **Fase 4 — Revisión automatizada en Antigravity:** ejecutar revisión con `kicad-happy` + `ngspice`, triar falsos positivos y verificar los 2–3 ICs críticos contra PDFs reales.

### Ejercicio práctico sugerido (`V1.2` de esta misma placa)
Si quieres practicar y comprobar cómo funciona el ciclo completo de mejora (*y ver el `Previous Review Delta` en la próxima revisión*), aplica estos **5 cambios pequeños**:
1. Configurar `min_copper_edge_clearance = 0.5 mm` en *Board Setup*, re-rellenar zonas (`B`) y verificar DRC.
2. Agregar un **pull-up `10 kΩ`** de `U1.3` a `/5Vdc` (o sustituir `U1` por un `555` CMOS) para garantizar margen $V_{OH} > V_{IH}$.
3. Agregar **`100 nF` junto a `U2.16`** y **`10 nF` en `U1.5` (`CONT`)** a `GND`.
4. Separar las 4 superposiciones `silk_overlap`, actualizar el texto en `B.SilkS` a `V1.2` y añadir `+`/`-` bien claros junto a `J1`.
5. Llenar el campo **`MPN`** en los símbolos usando la tabla de la §9 de [`design_review_report.md`](design_review_report.md) y volver a pedir la revisión (verás pasar `fab_release_gate` a `PASS` y activarse `analyze_thermal.py` y `lifecycle_audit.py`).
