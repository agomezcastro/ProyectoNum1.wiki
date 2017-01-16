Creo 2 activity mas con fragments y 3 layouts xml.

En la MainActivityFragment llamo al método onClickListener del botón de dicho fragment creando un Intent que pasará los datos a la segunda activity llamada con el método startActivityForResult(). En esta clase y fuera del onCreate() sobreescribimos el método onActivityResult que enviará al constructor de la superclase los parámetros, solo si el mensaje que viene tenga el mismo CODIGO con el que fue enviado.

En la MainActivity2Fragment recogemos el mensaje con un TextView usando el método getIntent() y después llamamos al método onClickListener del botón del fragment creando un nuevo Intent para devolver un mensaje a la activity anterior con el método setResult();