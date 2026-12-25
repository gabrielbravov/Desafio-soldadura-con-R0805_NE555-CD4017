# Revisión de Diseño — Desafío de Soldadura SMD 0805 (`NE555 + CD4017`)

**Proyecto:** [Desafio soldadura con R0805_NE555+CD4017](../../README.md) (KiCad `10.0.9`, 1 hoja, PCB de 2 capas `86.61 × 66.55 mm`, 100% SMD en cara `Top`)  
**Fecha de revisión:** 2026-12-25 (run [`analysis/2026-12-25_0749`](../../analysis/2026-12-25_0749/))  
**Plugin:** `kicad-happy` v3.0.3 (configurado en [`.kicad-happy.json`](../../.kicad-happy.json) con `"track_in_git": true`)  
**Analizadores ejecutados:** `analyze_schematic.py`, `analyze_pcb.py --full --schematic`, `cross_analysis.py`, `cross_verify.py`, `analyze_thermal.py`, `analyze_emc.py --spice-enhanced`, `simulate_subcircuits.py` (`ngspice-42`), `extract_parasitics.py`, `analyze_gerbers.py` (en `production/` y en `_GERBERS/`), `fab_release_gate.py`, `kicad-cli sch erc`, `kicad-cli pcb drc --schematic-parity`, `search_lcsc.py` (`11/11` códigos LCSC) y verificación directa de hojas de datos oficiales de Texas Instruments guardadas en [`datasheets/`](../../datasheets/).

> **Base de evidencia usada en este informe:**  
> - **Datasheet-verified:** contrastado directamente contra PDFs oficiales de Texas Instruments en [`datasheets/`](../../datasheets/) (`NE555DR`: [`NE555DR_C7593.pdf`](../../datasheets/NE555DR_C7593.pdf) `SLFS022H`, y `CD4017BM96`: [`CD4017B_TI.pdf`](../../datasheets/CD4017B_TI.pdf) `SCHS027C`, Rev. febrero 2004).  
> - **Raw-file verified:** comprobado directamente en `.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.history/`, `production/` y Gerbers.  
> - **Analyzer-derived:** emitido por los scripts de `kicad-happy`, `ngspice-42` o `kicad-cli` (salidas en [`analysis/2026-12-25_0749/`](../../analysis/2026-12-25_0749/)) y revisado críticamente.  
> - **Inference-only:** razonamiento de ingeniería donde no existe extracción estructurada o dato directo del fabricante (ej. caída de `V_OH` de `NE555` a carga `< 1 mA` o *DC bias* exacto de `C2`).

---

## 1. Resumen Ejecutivo y Veredicto

**Veredicto:** **APTO CON CORRECCIÓN RECOMENDADA ANTES DE NUEVO PEDIDO (`READY WITH ADVISORY — EDGE CLEARANCE 0.0 mm`)**

La placa es **eléctricamente coherente**, pasa el **DRC de cobre sin errores bajo las reglas actuales del proyecto** (`0` desconexiones, `0` cortocircuitos), los **10 lazos de resistencias en serie (`R3–R102`) y LEDs (`D1–D10`) están correctamente cableados**, ambos circuitos integrados quedan **verificados contra sus datasheets oficiales de TI** (`SLFS022H` y `SCHS027C`), las **simulaciones `ngspice-42` pasaron (`2/2 pass`)**, y los **11 códigos LCSC tienen stock masivo** para JLCPCB *Economic PCBA*.

Sin embargo, la inspección de archivos crudos reveló un **hallazgo DFM importante que KiCad DRC pasó por alto** porque [`Desafio soldadura con R0805_NE555+CD4017.kicad_pro`](../../Desafio%20soldadura%20con%20R0805_NE555+CD4017.kicad_pro) tiene **`min_copper_edge_clearance: 0.0`**: ambas zonas de cobre (`F.Cu = /5Vdc` y `B.Cu = GND`) llegan al borde exacto de `Edge.Cuts` (**`0.000–0.001 mm`**), incumpliendo el mínimo de JLCPCB (`>= 0.30 mm`, `0.50 mm` recomendado). Además, se confirma con ambos datasheets un **margen lógico estrecho `U1 → U2` a `5 V`**, oportunidades de robustez (protección de polaridad, `100 nF` en `U2`, `10 nF` en `U1.5`), limpieza de serigrafía/reglas DRC y carga del campo `MPN`.

---

## 2. Hallazgos Críticos y Advertencias Priorizadas

| Severidad | Hallazgo | Sección | Base de evidencia | Acción recomendada |
| :--- | :--- | :---: | :---: | :--- |
| **CRITICAL / DFM** | **Distancia cobre a borde (`Edge.Cuts`) de `0.000–0.001 mm` en `F.Cu` (`/5Vdc`) y `B.Cu` (`GND`).** Los contornos de ambas zonas salen fuera del borde (`[138.0, 50.0, 227.0, 118.0]`) y KiCad rellena al ras de `Edge.Cuts` (`F.Cu`/`B.Cu`: `86.613 × 66.547 mm` vs `Edge.Cuts`: `86.614 × 66.548 mm`). DRC no lo marcó porque `.kicad_pro` fija `"min_copper_edge_clearance": 0.0` (también en `0.0`: `min_clearance`, `min_track_width`, `min_silk_clearance`). Incumple JLCPCB (`>= 0.30 mm`, `0.50 mm` rec.): riesgo de rebabas, delaminación, corto `+5V–GND` en el fresado/V-cut o *hold*/recorte automático del departamento CAM. | [§8](#8-análisis-del-layout-pcb-drcerc-y-emc) | `Raw-file verified` | Antes de un nuevo pedido o `V1.2`, configurar en *Board Setup → Design Rules → Constraints* `Copper to edge clearance = 0.5 mm`, `Minimum clearance = 0.15 mm`, `Minimum track width = 0.15 mm`, `Minimum silk clearance = 0.15 mm`, re-rellenar zonas (`B`), correr DRC y regenerar `production/`. |
| **WARNING (Eléctrico)** | **Margen lógico estrecho en nivel alto `U1` (`NE555DR` bipolar) → `U2` (`CD4017BM96` CMOS) a `5 VDC`.** En `SLFS022H` pág. 5, `NE555` a `VCC = 5 V` especifica `V_OH = 2.75 V min / 3.3 V typ` (`I_OH = -100 mA`; en carga casi nula ~`3.3–3.6 V` por la etapa Darlington — `Inference-only`). En `SCHS027C` pág. 3-53, `CD4017B` a `VDD = 5 V` exige **`V_IH(min) = 3.5 V`**. | [§6](#6-análisis-de-señal-simulación-spice-y-arquitectura-eléctrica) | `Datasheet-verified` (ambos ICs) + `Inference-only` (`V_OH` sin carga) | Suele funcionar a 25 °C, pero sin margen garantizado peor caso. Para `V1.2`: agregar pull-up `10 kΩ` de `U1.3` a `/5Vdc`, usar versión CMOS (`TLC555`/`LMC555`), o alimentar a `6–9 V` (`NE555`: `4.5–16 V`, `CD4017`: `3–18 V`). |
| **WARNING (Seguridad/Uso)** | **Sin protección contra inversión de polaridad en `J1`.** Los pads pasantes `J1` se cablean manualmente en taller; invertir `+5V`/`GND` dañará `U1` y/o `U2`. | [§7](#7-análisis-de-alimentación-y-pdn) | `Raw-file verified` | Para `V1.2`, añadir diodo Schottky en serie (ej. `SS14`), MOSFET canal P, o conector polarizado (`JST-XH` / USB-C) y reforzar `+`/`-` en serigrafía. |
| **WARNING (Robustez)** | **Desacoplo compartido para `U2` (`DC-001`) + Pin 5 (`CONT`) de `U1` flotante.** Solo `C1` (`1 µF`) desacopla ambos integrados (`4.22 mm` de `U1`, `5.62 mm` de `U2`). `U1.5` (`CONT`) no tiene capacitor de filtrado (`10 nF`). | [§6](#6-análisis-de-señal-simulación-spice-y-arquitectura-eléctrica), [§7](#7-análisis-de-alimentación-y-pdn) | `Analyzer-derived` + `Datasheet-verified` (`SLFS022H` Fig. 12 Note A) | En `V1.2` añadir `100 nF` pegado a `U2.16` (`< 2–3 mm`) y `10 nF` de `U1.5` a `GND`. |
| **WARNING (Serigrafía / DRC)** | **4 solapamientos menores de serigrafía (`silk_overlap`) y versión desactualizada.** `B.SilkS` aún indica **`Agosto 2022`** y **`V1.0`** aunque el tag Git es `V1.1` (Dic 2026). DRC reporta solapamiento en `C1`/`U1`, `R103`/`C2`, `kibuzzard-62FACC93`/`D1`, y ref/contorno de `D4`. | [§8](#8-análisis-del-layout-pcb-drcerc-y-emc) | `Raw-file verified` + `Analyzer-derived` | Actualizar texto a `V1.1`/`V1.2` y fecha actual, y separar las referencias `C1`, `U1`, `R103`, `C2`, `D1`, `D4`. |
| **WARNING (Metadatos / BOM)** | **Campo `MPN` vacío (`0/117`) en el esquemático** (aunque `LCSC` sí está `117/117` y `datasheets/` ya contiene los 2 PDFs de TI). Esto dispara `DS-003` (`info`), `SS-001` (`error`), hace que `fab_release_gate.py` reporte `FAIL` y omite `analyze_thermal.py` y `lifecycle_audit.py`. | [§9](#9-manufactura-dfm-y-auditoría-jlcpcb--lcsc) | `Analyzer-derived` + `Raw-file verified` | Copiar los 11 MPN verificados de la tabla de la [§9](#9-manufactura-dfm-y-auditoría-jlcpcb--lcsc) al campo `MPN` de cada símbolo en KiCad. |
| **WARNING (Higiene de archivos)** | **Carpeta local obsoleta `_GERBERS/` (agosto 2022).** Corresponde a la antigua revisión THT (`86.71 × 66.65 mm`; ya está en `.gitignore`). En contraste, **`production/` sí está 100% sincronizado** con el `.kicad_pcb` actual (mismo SHA256 que `.history` al momento del export). | [§5](#5-verificación-del-analizador-y-archivos-crudos) | `Raw-file verified` | **Nunca subir `_GERBERS/`** a JLCPCB; usar únicamente `production/` (o archivar/borrar la carpeta local de 2022). |

---

## 3. Resumen de Componentes

| Tipo | Cantidad | Detalle |
| :--- | :---: | :--- |
| Resistencias `0805` | `103` | `R1` (`2K2`), `R2` (`10K`), `R103` (`51K`), `R3–R102` (`100 × 100R`) |
| LEDs `0805` | `10` | `D1,D5,D9` rojo; `D2,D6,D10` amarillo; `D3,D7` verde; `D4,D8` blanco |
| Capacitores `0805` | `2` | `C1` (desacoplo `5Vdc`), `C2` (temporización astable `1 µF`) |
| Circuitos integrados | `2` | `U1` (`NE555P` / `NE555DR` SOIC-8), `U2` (`4017` / `CD4017BM96` SOIC-16) |
| Pads de alimentación | `1` | `J1` (`Conn_01x02`, `TestPoint_2Pads_Pitch5.08mm_Drill1.3mm`, **`DNP`**) |
| Agujeros de montaje | `4` | `H1–H4` (`M2.5`, pad/vía conectado a `GND`, excluidos de BOM/CPL) |
| Gráficos serigrafía | `3` | `REF**` (OSHW logo, `F.Cu`), `REF**` (KiCad logo, `B.Cu`), `kibuzzard` ×2 (etiquetas) |

- **Estadísticas esquemático:** `122` símbolos no-potencia (`117` PCBA + `1` DNP + `4` mounting holes), `11` valores únicos de BOM, `118` redes, `175` cables, `2` *no-connect* (`U1.5`, `U2.12`).
- **Estadísticas PCB:** `126` footprints totales (`125` en `F.Cu`, `1` logo en `B.Cu`), `117` SMD en `Top`, `0` THT en PCBA, `232` segmentos de pista (`837.14 mm`), `19` vías (`0.8/0.4 mm`), `2` zonas de cobre (`/5Vdc` en `F.Cu`, `GND` en `B.Cu`).
- **Cobertura `LCSC`:** `117/117` (`100%`). **Cobertura `MPN`:** `0/117` (`0%` en `.kicad_sch`; `11/11` resueltos vía API LCSC en [`lcsc_lookup.json`](../../analysis/2026-12-25_0749/lcsc_lookup.json)).

---

## 4. Árbol de Alimentación (`Power Tree`)

```text
Fuente externa 5 VDC regulados
  └── J1 (pads 5.08 mm, DNP) ── [Pad 1: GND | Pad 2: /5Vdc]
        ├── C1 (1 µF, 50 V X7R 0805) ── desacoplo local compartido
        ├── U1: NE555DR (Pin 8 VCC, Pin 4 RESET) → salida reloj Pin 3 (Q)
        └── U2: CD4017BM96 (Pin 16 VDD)
              └── Q0–Q9 (/Led_1..10) → 10× (10×100 Ω serie) → D1–D10 → GND
```

No hay reguladores de voltaje en placa. `J1` alimenta directamente el riel `/5Vdc`.

---

## 5. Verificación del Analizador y Archivos Crudos

### Conteo de componentes y sincronía `production/` ↔ `.kicad_pcb`
- **Raw `.kicad_sch`:** `122` no-potencia + `5` símbolos de potencia (`3× GND`, `2× PWR_FLAG`) → **coincide exactamente** con [`schematic.json`](../../analysis/2026-12-25_0749/schematic.json) (`122`).
- **Raw `.kicad_pcb`:** `126` footprints → **coincide exactamente** con [`pcb.json`](../../analysis/2026-12-25_0749/pcb.json) (`126`).
- **Paridad `production/bom.csv` ↔ `production/positions.csv`:** `117` ↔ `117`, `0` huérfanos.
- **Paridad coordenadas `.kicad_pcb` ↔ `production/positions.csv`:** `0` discrepancias (`> 0.05 mm`) en los `117` SMD.
- **Prueba SHA256 (diferencia horaria `19:11` vs `19:55`):**
  - El archivo actual `.kicad_pcb` (`2026-12-08 19:55:31`) y la instantánea `.history/...kicad_pcb` del commit `b50f0bf` (`2026-12-08 19:11:49`, 6 s antes de generar `production/` a las `19:11:55`) comparten exactamente el mismo hash:  
    `de8454e927f162145dcbc034525b51fb39d08d2379d0cd884cc03260120bc7ac`
  - Lo mismo ocurre para `.kicad_sch` (`a4f11abfdd5c1893542747b2f83082f284b20d9becbfc44badc3044fddcdabff`).  
  - **Conclusión:** `production/` **sí** corresponde al diseño actual (el cambio de timestamp probablemente fue guardado sin cambios o checkout/restore).

### Verificación de pinouts (`U1`, `U2`, `J1`, `D1–D10`)

| Ref | Valor / MPN LCSC | Pines críticos verificados | Estado | Base de evidencia |
| :--- | :--- | :--- | :---: | :--- |
| **`U1`** | `NE555P` / `NE555DR` (`C7593`, SOIC-8) | `1=GND`, `2=THR/TRIG`, `3=Q → U2.14`, `4=RESET → /5Vdc`, `5=CV (NC)`, `6=THR/TRIG`, `7=DIS → R1/R2`, `8=VCC → /5Vdc` | **Correcto** | `Datasheet-verified` (`SLFS022H` pág. 1–2, paquete D/SOIC-8) + `Raw-file verified` |
| **`U2`** | `4017` / `CD4017BM96` (`C11349`, SOIC-16) | `1=Q5(/Led_6)`, `2=Q1(/Led_2)`, `3=Q0(/Led_1)`, `4=Q2(/Led_3)`, `5=Q6(/Led_7)`, `6=Q7(/Led_8)`, `7=Q3(/Led_4)`, `8=VSS(GND)`, `9=Q8(/Led_9)`, `10=Q4(/Led_5)`, `11=Q9(/Led_10)`, `12=Cout(NC)`, `13=CKEN(GND)`, `14=CLK(U1.3)`, `15=Reset(GND)`, `16=VDD(/5Vdc)` | **Correcto (sin inputs flotantes)** | `Datasheet-verified` (TI `SCHS027C` pág. 3-51 *Terminal Diagram* y Addendum pág. 1: `SOIC (D) 16-pin`) + `Raw-file verified` |
| **`J1`** | `Conn_01x02` (`DNP`) | `1=GND`, `2=/5Vdc` | **Coherente** | `Raw-file verified` |
| **`D1–D10`** | LEDs `0805` | En las 10 filas: `pad 1 (K) = GND`, `pad 2 (A) = salida final cadena 10×100 Ω` | **Correcto (10/10)** | `Raw-file verified` |

### Verificación de las 10 cadenas de resistencias (`R3–R102`)
Se verificó continuidad completa en `pcb.json` y `schematic.json` desde cada salida `Q0–Q9` hasta el ánodo de su LED:
- `Q0 → /Led_1 → R3..R12 → D1.A | D1.K=GND` — **OK**
- `Q1 → /Led_2 → R13..R22 → D2.A | D2.K=GND` — **OK**
- `Q2 → /Led_3 → R23..R32 → D3.A | D3.K=GND` — **OK**
- `Q3 → /Led_4 → R33..R42 → D4.A | D4.K=GND` — **OK**
- `Q4 → /Led_5 → R43..R52 → D5.A | D5.K=GND` — **OK**
- `Q5 → /Led_6 → R53..R62 → D6.A | D6.K=GND` — **OK**
- `Q6 → /Led_7 → R63..R72 → D7.A | D7.K=GND` — **OK**
- `Q7 → /Led_8 → R73..R82 → D8.A | D8.K=GND` — **OK**
- `Q8 → /Led_9 → R83..R92 → D9.A | D9.K=GND` — **OK**
- `Q9 → /Led_10 → R93..R102 → D10.A | D10.K=GND` — **OK**

### Verificación de Gerbers
- **[`production/Desafio_soldadura_con_R0805_NE555CD4017.zip`](../../production/Desafio_soldadura_con_R0805_NE555CD4017.zip)** (KiCad `10.0.8`, `2026-12-08T19:11:55-03:00`, reporte en [`gerber.json`](../../analysis/2026-12-25_0749/gerber.json)):
  - Dimensiones `Edge.Cuts`: `86.614 × 66.548 mm` (`5764.0 mm²`). Todas las capas presentes (`F/B.Cu`, `F/B.Mask`, `F/B.Paste`, `F/B.SilkS`, `Edge.Cuts`, `PTH.drl`, `NPTH.drl`).
  - Extensiones `F.Cu`/`B.Cu`: `86.613 × 66.547 mm` — **confirma el cobre al ras del borde (`0.000–0.001 mm`)**.
  - Taladros `PTH`: `57` totales (`19× 0.4 mm` vías, `32× 0.5 mm` en `H1–H4`, `2× 1.3 mm` en `J1`, `4× 2.7 mm` en `H1–H4`). `NPTH`: `0`.
  - Hallazgos de `analyze_gerbers.py`: **`0` errores/advertencias** (el script no evalúa `copper-to-edge` de `0.3 mm`).
- **`Desafio soldadura con R0805_NE555+CD4017_GERBERS/`** (`2022-08-15`, reporte en [`gerbers_2022.json`](../../analysis/2026-12-25_0749/gerbers_2022.json)):
  - Dimensiones: `86.71 × 66.65 mm`, `83` taladros. **No usar para ordenar.**

---

## 6. Análisis de Señal, Simulación SPICE y Arquitectura Eléctrica

### Oscilador astable (`U1` — `NE555DR`)
- Red de temporización (`Raw-file verified`): `R1 = 2.2 kΩ` (`/5Vdc → DIS`), `R2 + R103 = 10 kΩ + 51 kΩ = 61 kΩ` (`DIS → THR/TRIG`), `C2 = 1 µF` (`THR/TRIG → GND`).
- Cálculos (`Datasheet-verified` fórmula astable estándar):
  - $t_H = 0.693 \cdot (2.2\text{ k}\Omega + 61\text{ k}\Omega) \cdot 1\ \mu\text{F} = 43.80\text{ ms}$
  - $t_L = 0.693 \cdot 61\text{ k}\Omega \cdot 1\ \mu\text{F} = 42.27\text{ ms}$
  - $f = \frac{1}{t_H + t_L} = 11.62\text{ Hz}$ (`ciclo de trabajo = 50.89%`, barrido de 10 LEDs en `0.86 s`).
- **Interfaz `U1.3 → U2.14` (`Datasheet-verified`):** `CD4017B` incorpora *Schmitt trigger* en `CLK` (Pin 14), permitiendo tiempos de subida/bajada ilimitados (`SCHS027C` pág. 3-51). Sin embargo, a `VDD = 5 V`, exige `V_IH(min) = 3.5 V` y `V_IL(max) = 1.5 V` (pág. 3-53), frente a `NE555DR` (`SLFS022H` pág. 5) con `V_OH = 2.75 V min / 3.3 V typ @ -100 mA` (`~3.3–3.6 V` estimado en baja carga).
- **Pin 5 (`CONT`):** sin capacitor a GND. `SLFS022H` pág. 10, Fig. 12 Note A recomienda evaluar desacoplo con `0.01 µF` (`10 nF`) a GND.

### Corriente de LEDs (`D1–D10`) a `5.0 V` (`Datasheet-verified` `CD4017B`)
De `SCHS027C` pág. 3-53 (`VDD = 5 V`, `T_A = 25 °C`), la salida alta PMOS de `CD4017B` entrega:
- `I_OH = -0.51 mA min / -1.0 mA typ` a `V_O = 4.6 V` (`ΔV = 0.4 V` → `R_OH ≈ 400 Ω` typ, `~784 Ω` max)
- `I_OH = -1.6 mA min / -3.2 mA typ` a `V_O = 2.5 V` (`ΔV = 2.5 V` → `R_OH ≈ 781 Ω` typ, `~1563 Ω` max)
- Potencia máxima: `500 mW` por encapsulado, `100 mW` por transistor de salida.

Con `10 × 100 Ω = 1000 Ω` en serie más `R_OH` del `CD4017BM96`:

| Color / Pieza LCSC | $V_F$ (LCSC) | $I_{LED}$ ideal (`1 kΩ`) | $I_{LED}$ est. (`R_OH ≈ 400–780 Ω` typ) | Peor caso (`R_OH ≈ 1.56 kΩ`, $V_{F,\max}$) | Estado |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Rojo (`NCD0805R1`, `C84256`) | `1.6–2.6 V` | `2.90 mA` (typ) | `1.63–2.07 mA` | `~0.94 mA` | Seguro (máx. LED `25 mA`) |
| Amarillo (`KT-0805Y`, `C2296`) | `1.8–2.4 V` | `2.90 mA` (typ) | `1.63–2.07 mA` | `~1.02 mA` | Seguro |
| Verde (`KT-0805G`, `C2297`) | `2.6–3.1 V` | `2.15 mA` (typ) | `1.21–1.54 mA` | `~0.74 mA` | Seguro (brillo moderado) |
| Blanco (`KT-0805W`, `C34499`) | `2.6–3.2 V` | `2.10 mA` (typ) | `1.18–1.50 mA` | `~0.70 mA` | Seguro (brillo moderado) |

*Nota:* Solo se enciende un LED a la vez (`CD4017B`), por lo que la disipación interna es `< 5 mW`.

### Resultados de Simulación SPICE (`ngspice-42`)
`simulate_subcircuits.py` ([`spice.json`](../../analysis/2026-12-25_0749/spice.json)) ejecutó **2 bancos de prueba en `0.022 s`**: **`2 pass, 0 warn, 0 fail, 0 skip, 0 info`**.

| Subcircuito | Tipo | Estado | Esperado | Simulado (`ngspice-42`) | Delta | Nota de fidelidad / topología |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`R103/C2`** | `rc_filter` (pasa-bajos) | `pass` | `fc = 3.12 Hz` | `fc = 3.11328 Hz`, `φ = -44.93°` | `0.24%` | **Observación crítica de topología:** el simulador modela `R103 (51 kΩ)` + `C2 (1 µF)` como filtro RC ideal aislado. Matemáticamente es exacto (`0.24%`), pero en el circuito real forman parte del lazo de carga/descarga del astable `NE555` (en serie con `R2 = 10 kΩ`). |
| **`C1`** | `decoupling` (`5Vdc`) | `pass` | — (medición) | `Z_min = 0.05 Ω @ 5.31 MHz`, `Z(100 kHz) = 1.592 Ω`, `Z(1 MHz) = 0.161 Ω` | — | Modelo RLC genérico para `0805` (`ESR = 50 mΩ`, `ESL = 900 pH`, `C = 1 µF`). No incluye inductancia de pistas/vías hacia `U2`. |

#### Extracción de parásitos PCB ([`parasitics.json`](../../analysis/2026-12-25_0749/parasitics.json) sobre `116` redes)
- **Totales placa:** `R_traza = 0.542 Ω`, `L_vías = 12.6 nH`, `0` pares de acoplamiento.
- **Redes destacadas:**
  - `/5Vdc`: `9.02 mm`, `R = 6.50 mΩ`, `2` vías (`1.83 mΩ`, `1.33 nH`).
  - `GND`: `78.57 mm`, `R = 45.25 mΩ`, `5` vías (`4.56 mΩ`, `3.33 nH`).
  - `Net-(U1-THR)`: `14.27 mm`, `R = 13.70 mΩ`, `0` vías.
  - `Net-(U1-Q)`: `19.80 mm`, `R = 19.00 mΩ`, `0` vías.
  - `/Led_9` (más larga): `37.23 mm`, `R = 35.74 mΩ`, `2` vías (`1.33 nH`).
- **Corrida `--parasitics` ([`spice_parasitics.json`](../../analysis/2026-12-25_0749/spice_parasitics.json)):** arrojó resultados idénticos (`2 pass`, `fc = 3.11328 Hz`). En el deck `.cir` de `R103/C2` se observó `has_parasitics=0` porque la red se llama `__unnamed_4` en `schematic.json` y `Net-(U1-THR)` en `pcb.json` (el cruce exige coincidencia exacta de nombre). De todos modos, `13.7 mΩ` frente a `51 kΩ` es despreciable (`< 0.00003%`).

---

## 7. Análisis de Alimentación y PDN

- **Consumo estimado (`5 VDC`):**
  - `U1` (`NE555DR`): `2–5 mA` typ/max sin carga (`SLFS022H` pág. 5).
  - `U2` (`CD4017BM96`): `0.04 µA` typ / `5 µA` max estático (`SCHS027C` pág. 3-53) + `~1.2–2.1 mA` del LED activo.
  - **Total típico:** `~4–7 mA` (`20–35 mW`), holgura enorme para las pistas `/5Vdc` y `GND` (`0.5–1.0 mm`).
- **Desacoplo:** `C1` (`1 µF` 50 V X7R `0805`, `Z = 0.161 Ω @ 1 MHz` en SPICE) está a `4.22 mm` de `U1` y `5.62 mm` de `U2` (`DC-001` warning). Aceptable para `11.6 Hz`, pero se sugiere agregar `100 nF` junto a `U2.16` en futuras revisiones.
- **Derating de voltaje y potencia:** `C1/C2` de `50 V` operando a `5 V` (`10×` de margen). `R1–R103` de `125 mW` operando a `< 12 mW` (`> 10×` de margen).
- **Protección de entrada:** Sin fusible ni protección de inversión de polaridad en `J1`.

---

## 8. Análisis del Layout PCB, DRC/ERC y EMC

### Cumplimiento de reglas JLCPCB (2 capas estándar)

| Parámetro | Valor en esta PCB | Mínimo JLCPCB (2L) | Margen | Estado |
| :--- | :---: | :---: | :---: | :---: |
| **Distancia cobre a borde (`Edge.Cuts`)** | **`0.000–0.001 mm`** (`F.Cu`/`B.Cu`) | **`>= 0.30 mm`** (`0.50 mm` rec.) | **Sin margen** | **FAIL** |
| Ancho de pista mínimo | `0.50 mm` (`1.0 mm` en potencia) | `0.127 mm` (5 mil) | `3.9×` | PASS |
| Diámetro de vía / taladro | `0.80 mm / 0.40 mm` | `0.45 mm / 0.20 mm` | `1.8–2.0×` | PASS |
| Anillo anular (via) | `0.20 mm` | `0.125 mm` | `1.6×` | PASS |
| Taladro mínimo (total) | `0.40 mm` | `0.20 mm` | `2.0×` | PASS |
| Dimensiones de placa | `86.614 × 66.548 mm` | `6×6` a `500×400 mm` | Dentro de promo `<100×100` | PASS |
| Zonas de cobre | `/5Vdc` `F.Cu` (`28.7%` fill), `GND` `B.Cu` (`90.8%` fill) | Rellenas (`is_filled: true`) | — | PASS |

### `kicad-cli` DRC ([`drc.json`](../../analysis/2026-12-25_0749/drc.json), `--schematic-parity`)
- **Errores de cobre / cortos / desconexiones:** `0` *(pero ojo: las reglas `min_copper_edge_clearance`, `min_clearance`, `min_track_width` y `min_silk_clearance` están configuradas en `0.0` en `.kicad_pro`)*.
- **Advertencias `silk_overlap`:** `4` (`C1`/`U1`, `R103`/`C2`, `kibuzzard-62FACC93`/`D1`, `D4` ref vs contorno).
- **Advertencias `schematic_parity`:** `3` (`REF**` OSHW logo y `REF**` KiCad logo — benignas).

### `kicad-cli` ERC ([`erc.json`](../../analysis/2026-12-25_0749/erc.json))
- **Errores:** `0`
- **Advertencias:** `314` (`297× endpoint_off_grid`, `16× lib_symbol_mismatch` frente a librerías KiCad 10, `1× same_local_global_label` en `GND`). Ninguna representa un pin desconectado o corto real.

### Análisis EMC ([`emc.json`](../../analysis/2026-12-25_0749/emc.json), `--spice-enhanced`)
- Ejecutado con `ngspice-42` activo: **score `70.0/100`** (`16` hallazgos: `5 error`, `10 warning`, `1 info`), **sin cambios** respecto a la corrida sin SPICE (los hallazgos dominantes son geométricos de plano de referencia en `/Led_1..10`, y no hay convertidores conmutados ni resonancias PDN activas).

---

## 9. Manufactura, DFM y Auditoría JLCPCB / LCSC

### Catálogo en vivo LCSC / JLCPCB (consultado 2026-12-25, guardado en [`lcsc_lookup.json`](../../analysis/2026-12-25_0749/lcsc_lookup.json))

| Código LCSC | Designators | Qty | MPN real (LCSC) | Fabricante | Package | JLCPCB Tier | Stock | Precio ref. unit. |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| `C28323` | `C1, C2` | `2` | `CL21B105KBFNNNE` | Samsung EM | `0805` | **Basic** | `4,290,627` | `$0.0510` (`10+: $0.0175`) |
| `C84256` | `D1, D5, D9` | `3` | `NCD0805R1` | NationStar | `0805` | **Basic** | `4,039,907` | `$0.0135` |
| `C2296` | `D2, D6, D10` | `3` | `KT-0805Y` | Hubei KENTO | `0805` | **Basic** | `722,262` | `$0.0147` |
| `C2297` | `D3, D7` | `2` | `KT-0805G` | Hubei KENTO | `0805` | **Basic** | `3,127,512` | `$0.0164` |
| `C34499` | `D4, D8` | `2` | `KT-0805W` | Hubei KENTO | `0805` | **Basic** | `432,801` | `$0.0196` |
| `C17520` | `R1` | `1` | `0805W8F2201T5E` | UNI-ROYAL | `0805` | **Basic** | `2,138,732` | `$0.0051` |
| `C17414` | `R2` | `1` | `0805W8F1002T5E` | UNI-ROYAL | `0805` | **Basic** | `35,335,204` | `$0.0034` |
| `C17408` | `R3–R102` | `100` | `0805W8F1000T5E` | UNI-ROYAL | `0805` | **Basic** | `4,315,999` | `$0.0042` (`100+: $0.0032`) |
| `C17737` | `R103` | `1` | `0805W8F5102T5E` | UNI-ROYAL | `0805` | **Basic** | `520,384` | `$0.0067` |
| `C7593` | `U1` | `1` | `NE555DR` | Texas Instruments | `SOIC-8` | **Extended**\* | `226,466` | `$0.1204` (`5+: $0.1111`) |
| `C11349` | `U2` | `1` | `CD4017BM96` | Texas Instruments | `SOIC-16` | **Extended** | `19,975` | `$0.7311` (`10+: $0.6457`) |

*\*Nota: `jlcsearch` clasifica `C7593` como `Extended` (`is_basic: false`); [`README.md`](../../README.md) documenta que en la cotización real aplicó como *Promotional Extended* sin cargo de feeder. Confirmar en el carrito al repetir pedidos.*

### Auditoría de archivos `production/` y *Fab Release Gate* ([`fab_release_gate.json`](../../analysis/2026-12-25_0749/fab_release_gate.json))
- **Formato `bom.csv` y `positions.csv`:** compatibilidad JLCPCB confirmada (`117` piezas en `top`, rotaciones traducidas `U1: 270.0°`, `U2: 90.0°`, `D1–D10: 180.0°`). Mantener verificación visual 3D en JLCPCB (LEDs de dos fabricantes: NationStar y Hubei KENTO).
- **`fab_release_gate.py`:** `FAIL` (`8 pass, 2 warn, 1 fail, 1 skip`). El único `fail` es `mpn_coverage: 0/117` (falta el campo `MPN` en `.kicad_sch`). Los `2 warn` son `component_count` (`REF**` gráficos) y `emc_risk` (`70.0/100`). El `1 skip` es `thermal_risk`.

---

## 10. Falsos Positivos y Clasificación de Heurísticas

| Regla | Severidad del analizador | Triaje | Justificación |
| :--- | :---: | :---: | :--- |
| `GP-001` (×8) | `error`/`warning` | **Aceptado / Bajo riesgo** | Señales `/Led_1..10` conmutan a **~11.6 Hz** (`~1.2–2.1 mA`). El cruce parcial sobre huecos del plano `GND` no genera problemas reales de EMI en esta placa. |
| `RP-001` (×6) | `warning` | **Aceptado / Bajo riesgo** | Transiciones de capa en `/Led_1,2,4,5,6,9` sin vía de *stitching* a `< 1.0 mm`. Irrelevante a `11.6 Hz`. |
| `EE-001`, `VS-002` | `info` | **Benigno** | Resonancias de cavidad (`825 MHz+`) y densidad de vías para `100 MHz` no aplican a esta frecuencia. |
| `TE-001` | `warning` | **No aplica** | 0% *test points* dedicados — la matriz de 100 resistencias `0805` expone los nodos de cada fila. |
| `FD-001` | `info` | **No aplica** | Pitch grueso (`0.60 mm` min pad / `1.27 mm` SOIC); JLCPCB agrega fiduciales en los rieles. |
| `PM-002`, `CP-002` | `info` | **Por diseño** | `H1–H4` a `0.86 mm` del borde y pads THT de `J1` sin cobre opuesto. |
| `XV-001` | `info` | **Benigno** | 3 footprints extra en PCB son gráficos (`OSHW`, `KiCad`, `kibuzzard`). |
| `DS-003` / `SS-001` | `info`/`error` | **Mitigado en revisión** | Los 2 PDFs de TI ya están en [`datasheets/`](../../datasheets/) (por lo que `DS-001` bajó a `DS-003` `info`), y los 11 MPN fueron resueltos vía LCSC, pero falta poblar el campo `MPN` en `.kicad_sch`. |

---

## 11. No Realizado / Límites de la Revisión

- **Análisis térmico automático (`analyze_thermal.py`):** **Omitido (`SKIPPED`)** por falta de campos `MPN` y caché `./datasheets/extracted/`. Eléctricamente la disipación total es `< 35 mW` (`5–7 mA @ 5 V`), por lo que el riesgo térmico real es despreciable.
- **Auditoría de ciclo de vida automática (`lifecycle_audit.py`):** **No ejecutada** por falta de campos `MPN` en `.kicad_sch`. En consulta manual/TI (`SCHS027C` Addendum), `CD4017BM96` está **`Active`**.
- **Comparación con revisión previa (`Previous Review Delta`):** No existían revisiones previas ni caché `analysis/` en el repositorio. A partir de esta corrida ([`analysis/manifest.json`](../../analysis/manifest.json)), las futuras revisiones podrán generar el diff automático.
