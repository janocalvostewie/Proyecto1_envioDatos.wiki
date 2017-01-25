## Finalidad

La finalizad de este proyecto es realizar con éxito la comunicación entre dos activities.

Para ello, se ha diseñado una interfaz casi vacía con un menú en la toolbar. Dese este menú se puede acceder a la segunda activity, un menú de configuración.
En esta segunda activity aparecerán 4 radioButtons en el que podamos seleccionar el color de fondo de la activity_main y un botón que será el encargado de lanzar el método por el que se enviarán los datos.

##Activity 2: Configuracion

En el Layout se establecen 4 RadioButtons y un botón para aceptar. Una vez seleccionada una de las elecciones y pulsado el botón se lanzará un método onClick.
Este método genera un intent que vincula las dos activities y envía un String a través del método 'putextra()'. El contenido de esta String dependerá del RadioButton seleccionado a través del método radioButton.ischecked(); así pues, si se seleccionó el azul, la cadena String enviada será "azul". Tras enviar la cadena cierra la activity con un finish()

##Activity 1: Main_Activity

En esta activity sólo se ha imprementado un menú en la Toolbar desde el que se accede a la segunda actividad.
Una vez se cierra la segunda actividad se abre esta de nuevo, recogiendo el intent lanzado previamente gracias al getIntent().getStringExtra(). Esto almacena en una variable el valor recogido.
Ahora bien, puesto que esta parte del código está en el propio onCreate() necesitamos verificar si esa variable contiene algo o no; ya que de lo contrario, al lanzar la aplicación por primera vez estallará.
Sólo es necesario verificarlo con una condicional:

if (mensaje!= null && !mensaje.equals("")) Entendiendo que la variable 'mensaje' es donde hemos almacenado el String recibido.
Si esta condición se cumple modificará el color del fondo dependiendo del contenido del mensaje a través de condicionales y con un setBackgroundColor.
