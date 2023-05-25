### **CONTENIDO Y OBJETIVO DEL TRABAJO**
- Nuestro trabajo contiene un programa informático programado en C, el cual inicialmente iba a consistir en que, a partir de un fichero.csv con diferentes datos mensuales de energías de 2021 y 2022, mostrara en pantalla esos datos según el año, el mes y el tipo de energía elegido y, a partir de esos datos, realizar operaciones matemáticos y estadísticos (_tales como el total o la moda_). No obstante, finalmente nos decantamos por simplemente mostrar las energías de todo un año y realizar operaciones más generales (_por ejemplo, el máximo de gigavatios por hora de energía eólica generados en 2021_).

### **FUNCIONES IMPLEMENTADAS**
- Para nuestro programa, utilizamos cuatro funciones normales (máximo, mínimo, media y total) y una función general (total global).
    - Las funciones normales se realizan después de haber elegido una cierta fuente de energía de un determinado año:
        - **Máximo**: permite calcular el máximo de gigavatios/hora.
        - **Mínimo**: calcula el mínimo de gigavatios/hora.
        - **Media**: determina la media de gigavatios/hora.
        - **Total**: calcula el total de gigavatios/hora producidos.
        - Además, las funciones normales pueden convertirse en funciones globales si el usuario ha elegido mostrar los dos años (_se explicará más adelante_).
    - La función global "**Total global**" aparece después de haberse mostrado los datos de los dos años. Esta función realiza la suma de todas las fuentes de energía de un determinado año.

### **EXPLICACIÓN DEL FICHERO**
El documento utilizado en el proyecto es un archivo .csv (_Comma Separated Values_)

