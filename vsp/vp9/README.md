# VP9 en el VSP (Unisoc T618)

- `armar_vp9.py`: arma, desde la cabecera y el FRAME_CONTEXT de un cuadro (formato de libvpx 1.3), las tres tablas
  que la CPU carga en el VSP (probabilidades 0x3000-0x37FF + 0x2800-0x2F3F, escaneos 0x4000-0x4BDF) y los registros
  de configuracion (1020, 1024, 103C, 1048, 1180, 1200-123C, cuantizacion, referencias).
- `vp9_publico.json`: tablas publicas de libvpx 1.3 (licencia BSD): cuantizacion, probabilidades de cuadro clave, escaneos.

Estado (15-dic-2026): terminado para VP9 perfil 0. La versión en C está en `vsp/lib/vsp_vp9.c` y el puente DXVA en
`video/vdec_vsp.c`. Salió idéntica a libvpx en tres videos de prueba (92, 65 y 36 cuadros), y uno de ellos se comprobó
en la tablet: 92 de 92 cuadros iguales. Lo de esta carpeta es el laboratorio de donde salió esa versión.
