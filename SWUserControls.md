# SWLauchForm
`version 1.0`
## Propiedades

**'*'** = obligatorio

- Description: Se añade la descripción del botón
- ***ClassName**: Se introduce el nombre de la dll con la extension `.dll` siempre
- ***FormName**: Se introduce el `namespace` + `form`
- *AccessLevel: Se usará para validar el nivel de acceso del usuario
- InitialImagePath & HoverImagePath: rutas de imagenes locales para mostrar en el `picturebox`
- HoverFontColor & HoverBackColor: `Arrays` de ints para código RGB de color ("formato: x;x;x , `0 =< x =<255`, delimitador '`;`' obligatorio).
> Nota: Los campos que no son obligatorios tomarán por defecto los valores del "`parent`" que hereden(ejemp. panel, contaiener, form, flowLayoutPanel)
Todas las propiedades deberá de insertarse dentro de la DB > Tabla: UserOptions como nuevo registro o modificar los existentes. Posterior a esto, se hará una query de esta tabla en el frmMain para poder hacer la validacion de AccessLevel y luego asignar las propiedades al controlo

## Eventos
pendiente :d