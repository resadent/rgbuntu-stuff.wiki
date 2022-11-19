En rgbuntu tenemos una gran cantidad de sistemas, y los requisitos de rendimiento son muy dispares entre unos y otros. Nuestras recomendaciones son las siguientes:

**NOTA**: las opciones de reducción de latencia son **frame delay**, **hard gpu sync** y **runahead**.

| Sistemas 2D / 3D básicos (mínimo funcional) | Sistemas 3D / reducción de latencia (mínimo recomendable) | Sistemas 3D / reducción de latencia+ (recomendado) | Ideal / reducción de latencia++ (óptimo) |
| ------------- | ------------- | ------------- | ------------- |
| CPU x86 de 64 bits | CPU Intel core/pentium gen 2 o superior / AMD Athlon basado en Zen  | CPU Intel core i5/i7 gen 4 o superior (Xeon equivalente) / AMD Ryzen o superior | CPU Intel core i3 gen 9 o superior / AMD Ryzen gen 3 o superior |
| 1GB de RAM  | 2GB de RAM  | 4GB de RAM | 8GB de RAM |
| Tarjeta ATI 9000  | Tarjeta AMD HD 5000 de 512MB de RAM  | [Tarjeta AMD GCN v1 o v2 de 1GB](https://en.wikipedia.org/wiki/List_of_AMD_graphics_processing_units#Radeon_HD_7000_series)*1 | - |
| Disco mecánico  | Disco SSD 32GB  | Disco SSD 64GB| - | - |


*1 columa architecture fab: gcn 1st gen, gcn 2nd gen
# Sistemas 2D / 3D básicos (mínimo funcional)
Un PC con estas características nos permitirá hacer funcionar la mayoría de sistemas que no soporten gráficos 3D. Sistemas 3D sencillos como PSX pueden funcionar, dependiendo del equipo.

# Sistemas 3D / reducción de latencia (mínimo recomendable)
Con este sistema podremos hacer funcionar la mayoría de sistemas con soltura. Dependiendo del emulador las opciones de reducción de latencia serán asequibles (frame delay 1-6 en RA), además los que utilizan 3D pueden dar problemas con una GPU de este tipo (Dreamcast entre otros). Los juegos más modernos pueden necesitar más RAM. Ejemplo: Pentium G3260 (~18 euros en AliExpress o Ebay), comprando en AliExpress procesador + RAM + placa base + disipador salen por ~90 euros.

# Sistemas 3D / reducción de latencia+ (recomendado)
Con un sistema de estas características podremos realizar el 90% de lo que permite RGBUntu, quitando las opciones de reducción de latencia más agresivas (frame delay 8-15 en RA) y algún sistema/juego especialmente exigente (pcsx2 por software). Ejemplo: Intel Xeon E3 1230 v3 (~50 euros en AliExpress o Ebay), comprando en AliExpress procesador + RAM + placa base + disipador salen por ~120 euros. Esta es posiblemente la mejor opción calidad-precio.

**NOTA**: PCSX2 por software puede beneficiarse de una CPU de seis núcleos o más. Si es nuestro principal emulador, puede interesarnos una de dicho número de núcleos (un ryzen ó un intel gama entusiasta haswell o mejor). El ajuste que permite esto no está incluido por defecto en RGBuntu a fecha 3 de junio de 2022.

# Ideal / reducción de latencia++ (óptimo)
Podremos utilizar la totalidad de opciones de RGBUntu sin hacer concesión alguna. Esto incluye **PCSX2** por software (mayor fidelidad), los juegos de **wine** más exigentes o las opciones más altas de **frame delay** en Mame y Retroarch. Nótese que las CPUs i3 gen 10 en adelante están incluidas en esta recomendación. Ejemplo recomendado: Intel Core i3 12100F (~120 euros), en este nos tendremos que rascar más el bolsillo con la placa y la memoria (~250 euros en total).