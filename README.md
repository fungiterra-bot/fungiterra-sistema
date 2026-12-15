# fungiterra-sistema
Sistema de cotizaciones y repositorio Fungiterra

## Cambios de precios FungiBolsas 2027 (cotizador v24, 15 dic 2026)
- **Todos los precios de FungiBolsas van con IVA incluido.** La cotización muestra el total con IVA y el desglose del IVA (subtotal sin IVA + IVA 16%) solo de las partidas que lo llevan (FungiBolsas). Los demás productos no llevan IVA y se muestran tal cual.
- Si un cliente no quiere IVA, se maneja por fuera del cotizador; el cotizador siempre muestra el precio con IVA. Ya no se suma 16% por factura.
- 5 tramos: 1-50, 51-100, 101-500, 501-999 y 1,000+.
- Modelo nuevo **MC (Mediana corta, 20 × 38 × 15 cm)**, con todos sus especiales.
- Sección nueva **FungiBolsa Básica** (sin filtro) = sencilla − $1.25; solo sencilla, sin logo.
- Especiales = sencilla + prima fija (opaca +4.50 / +7.00 / +9.50; transparente +5.75 / +8.25 / +10.75).
- Logo +$2.25 opaca / +$3.00 transparente (antes $2.00 / $2.50 sin IVA); orificio modificado +$0.50.
- Clientes antiguos (hasta el 31 dic 2026): precio del catálogo 2026 original tal cual, tomado como precio con IVA incluido (logo $2.00 / $2.50). MC y Básica van con la lista 2027.
- El IVA se desglosa en un renglón del cuadro de totales: "Incluye IVA 16% (FungiBolsas)".
- Primero se publica en `cotizadorD_prueba.html` para revisarlo; después pasa a `cotizadorD.html`.
