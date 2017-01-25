## Finalidad

La finalizad de este proyecto es realizar con éxito la comunicación entre dos activities.

Para ello, se ha diseñado una interfaz casi vacía con un menú en la toolbar. Dese este menú se puede acceder a la segunda activity, un menú de configuración.
En esta segunda activity aparecerán 4 radioButtons en el que podamos seleccionar el color de fondo de la activity_main y un botón que será el encargado de lanzar el método por el que se enviarán los datos.

##Paso 1: Main_Activity

En esta activity sólo se ha implementado un menú en la Toolbar desde el que se accede a la segunda actividad a través de un **startActivityforRequest()**. Esto abrirá la segunda actividad pasando un intent con un **REQUEST_CODE**. Además, existe una variable de valor fijo que emplearemos para su posterior verificación.

##Paso2: Activity_Configuracion

Una vez se abre esta activity pueden verse en el Layout 4 RadioButtons y un botón para aceptar. Una vez seleccionada una de las elecciones y pulsado el botón se lanzará un método onClick.
Este método recoge el intent enviado por la primera activity con **getIntent()**. Acto seguido se verifica el RadioButon seleccionado y se crea una String que contendrá información del colro selccionado. Esto se logra a través del método **radioButton.ischecked()**; así pues, si se seleccionó el azul, la cadena String enviada será "azul"; que integraremos en el intent con el método **putExtra("color", color);**; donde "color" es el nombre del parámetro y color la variable String. Para responder al request se emplea el método **setResult()** en este método hay que pasar por parámetro el propio resultado de la request **RESULT_OK**o bien **RESULT_CANCELLED** junto con el intent. Tras esto se cerrará la segunda activity con el método **finish()**.

##Paso 3: Main Activity
Una vez se cierra la segunda actividad volvemos a la primera. Lo primero que se debe hacer es si el resultado de la request es OK. Para ello, se emplea el método **onActivityResult(int requestCode, int resultCode, Intent data)**, donde vemos que ha de recibir el **request_code** de verificación, el **result_code** y el intent devuelto.

if (requestCode == REQUEST_CODE) {
            if (resultCode == RESULT_OK) {

 Si todo va bien, entraremos en el segundo **IF** donde se almacena la orden. Recogemos el intent devuelto gracias al getIntent().getStringExtra(). Esto almacena en una variable el valor recogido. Necesitamos verificar si esa variable contiene algo o no; ya que de lo contrario, al lanzar la aplicación por primera vez estallará.
Sólo es necesario verificarlo con una condicional:
if (mensaje!= null && !mensaje.equals("")) Entendiendo que la variable 'mensaje' es donde hemos almacenado el String recibido.
Si esta condición se cumple modificará el color del fondo dependiendo del contenido del mensaje a través de condicionales y con un setBackgroundColor.