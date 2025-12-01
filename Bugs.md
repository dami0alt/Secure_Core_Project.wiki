# Error Path
Un error recurrente que salta en el diseñador de visual estudio cuando cargamos la clase `BaseDeDades`.
Este error surgió desde que se implemento la funcionalidad de encriptar la `connection string` del projecto cada vez que se instancie la clase (porque el metodo de encriptación está en su constructor).
## Soluciones
para solucionarlo, deberemos de colocar:
```c#
if(DesignMode) return;
//Instancia de la clase
dbManager = new BaseDeDades();
```
Cabe recalcar, que deberemos de colocar esto en CADA CONTROL O FORMULARIO que insancie la clase en su evento load