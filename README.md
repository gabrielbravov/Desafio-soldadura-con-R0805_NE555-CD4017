# Desafio-soldadura-con-R0805_NE555-CD4017

Placa de práctica para mejorar la técnica de soldadura SMD en encapsulado `0805`, basada en un oscilador `NE555` y un contador de décadas `CD4017` con una matriz de 100 resistencias `0805` y 10 LEDs `0805`.

## Versión 100% SMD + PCBA (JLCPCB)

El diseño se actualizó para ser **completamente SMD** y se asignaron los códigos de componente de **LCSC** a los 117 componentes superficiales, con fines educativos para practicar y aprender el flujo de fabricación y ensamblaje **PCBA en JLCPCB**.

Principales cambios respecto a la versión original:
- **Diseño 100% SMD**:
  - Circuitos integrados actualizados a encapsulados superficiales (`SOIC-8` para el `NE555P` y `SOIC-16` para el `CD4017`).
  - Condensadores actualizados a SMD `0805`.
  - Potenciómetro reemplazado por resistencias fijas `0805`.
- **Preparado para PCBA en JLCPCB**: todos los componentes SMD cuentan con su campo `LCSC` asignado en el esquemático y la PCB, junto con los archivos de producción generados en [`production/`](production/).

## Lista de materiales (BOM SMD)

| Referencia | Cant. | Valor | Encapsulado | LCSC Part # |
| :--- | :---: | :--- | :--- | :--- |
| `C1, C2` | 2 | `1uF` | `0805` | `C28323` |
| `D1, D5, D9` | 3 | `led_red` | `0805` | `C84256` |
| `D2, D6, D10` | 3 | `led_yellow` | `0805` | `C2296` |
| `D3, D7` | 2 | `led_green` | `0805` | `C2297` |
| `D4, D8` | 2 | `led_white` | `0805` | `C34499` |
| `R1` | 1 | `2K2` | `0805` | `C17520` |
| `R2` | 1 | `10K` | `0805` | `C17414` |
| `R3`–`R102` | 100 | `100R` | `0805` | `C17408` |
| `R103` | 1 | `51K` | `0805` | `C17737` |
| `U1` | 1 | `NE555P` | `SOIC-8_3.9x4.9mm_P1.27mm` | `C7593` |
| `U2` | 1 | `4017` | `SOIC-16_3.9x9.9mm_P1.27mm` | `C11349` |

Además, la placa incluye el punto de conexión de alimentación `J1` (`TestPoint_2Pads_Pitch5.08mm_Drill1.3mm`) y cuatro orificios de montaje `H1`–`H4` (`MountingHole_2.7mm_M2.5_Pad_Via`).

## Estructura del repositorio

- `Desafio soldadura con R0805_NE555+CD4017.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: archivos fuente del proyecto en KiCad.
- [`production/`](production/): archivos listos para fabricación y PCBA en JLCPCB:
  - `Desafio_soldadura_con_R0805_NE555CD4017.zip` (Gerbers y archivos de taladrado)
  - `bom.csv` (lista de materiales con `LCSC Part #`)
  - `positions.csv` (archivo CPL / Pick & Place)
  - `designators.csv` y `netlist.ipc`
- `Desafio soldadura con R0805_NE555+CD4017.csv`: BOM exportado desde el esquemático.
- [`Esquematico.pdf`](Esquematico.pdf): esquemático exportado en PDF para visualización rápida.
- [`bom/ibom.html`](bom/ibom.html): Interactive HTML BOM actualizado con los códigos `LCSC`.

## Historial

- **Agosto 2022**: Creación de la PCB original.
- **Junio 2023**: Subida inicial a GitHub (etiqueta [`V1.00`](../../releases/tag/V1.00)).
- **Diciembre 2026**: Actualización a diseño 100% SMD, asignación de números de parte LCSC y generación de archivos PCBA para JLCPCB.

## TO-DO

- Agregar pin header a la salida del CD4017. Con esto se pueden probar varias PCB en cascada usando una sola PCB que contenga los IC CD4017 y NE555.
- Cambiar la entrada de energía por USB o por XH2.54, para facilitar la conexión de energía.
- ~~Cambiar el potenciómetro por unas resistencias~~ *(Completado en la versión SMD)*.
