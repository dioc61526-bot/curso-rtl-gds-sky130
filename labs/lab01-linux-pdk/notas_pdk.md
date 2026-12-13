# Notas del PDK · Lab01

**Nombre:** Diego Ivan Orozco Cruz
**PDK_ROOT que usé:** /foss/designs/pdks (copia con los .lib descomprimidos de /foss/pdks)
**Versión del PDK (hash de `ciel ls`):** 1689ac3f2dc763876eaf967227c7dfe831b031ae (2026.08.27)

## 1. Tres celdas por dentro

| Celda | Área (µm²) | Ancho × Alto (µm) | Sitios unithd | Pines de señal |
| --- | --- | --- | --- | --- |
| sky130_fd_sc_hd__nand2_1 | 3.7536 | 1.38 × 2.72 | 3 | A, B, Y |
| sky130_fd_sc_hd__dfrtp_1 | 25.024 | 9.2 × 2.72 | 20 | CLK, D, RESET_B, Q |
| sky130_fd_sc_hd__inv_1 | 3.7536 | 1.38 × 2.72 | 3 | A, Y |

## 2. Corners disponibles

- ff_100C_1v65
- ff_100C_1v95
- ff_n40C_1v56
- ff_n40C_1v65
- ff_n40C_1v76
- ff_n40C_1v95
- ss_100C_1v40
- ss_100C_1v60
- ss_n40C_1v28
- ss_n40C_1v35
- ss_n40C_1v40
- ss_n40C_1v44
- ss_n40C_1v60
- ss_n40C_1v76
- tt_025C_1v80
- tt_100C_1v80

## 3. Preguntas

1. ¿Por qué todas las celdas tienen el mismo alto?
   - Para acomodarlas en filas del mismo alto (2.72 µm), donde comparten los rieles de VPWR y VGND.
2. Para revisar **setup** (que el reloj alcance), ¿qué corner usarías? ¿Y para **hold**? ¿Por qué?
   - Setup en ss_100C_1v60, el más lento, donde las rutas tardan más. Hold en ff_n40C_1v95, el más rápido, donde el dato llega antes.
3. El `dfrtp_1` es el flip-flop que usará el semáforo. ¿Cuántas `nand2_1` caben en su área?
   - 25.024 / 3.7536 ≈ 6.7, así que caben 6 nand2_1 completas.
