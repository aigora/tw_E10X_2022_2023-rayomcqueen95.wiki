### **CONTENIDO Y OBJETIVO DEL TRABAJO**
- Nuestro trabajo contiene un programa informático programado en C, el cual inicialmente iba a consistir en que, a partir de un fichero.csv con diferentes datos mensuales de energías de 2021 y 2022, mostrara en pantalla esos datos según el año, el mes y el tipo de energía elegido y, a partir de esos datos, realizar operaciones matemáticos y estadísticos (_tales como el total o la moda_). No obstante, finalmente nos decantamos por simplemente mostrar las energías de todo un año y realizar operaciones más generales (_por ejemplo, el máximo de gigavatios por hora de energía eólica generados en 2021_).

### **FUNCIONES IMPLEMENTADAS**
- Para nuestro programa, utilizamos cuatro funciones normales (máximo, mínimo, media y total) y una función general (total global).
    - Las funciones normales se realizan después de haber elegido una cierta fuente de energía de un determinado año:
        - **Máximo**: permite calcular el máximo de gigavatios/hora.
(_Ejemplo: máximo de 2021_)
```
float mediaInd(int numfuente, energia vector_fuente[], int x)
{
	int i;
	float suma  = 0, media;
	if(x==1) //calcula la media para una fuente de 2021
	{
		for(i=0; i<12; i++)
		{
			suma = suma + vector_fuente[numfuente].gwh[i];
			//suma los datos de enero a diciembre
		}
		media = suma/12; //para obtener la media, se divide la suma entre 12 meses
	}
        return media; //devuelve la media obtenida de esa energía
}
```

        - **Mínimo**: calcula el mínimo de gigavatios/hora. (_Ejemplo: mínimo de 2022_) (**poner un ejemplo de código**)
        - **Media**: determina la media de gigavatios/hora.
        - **Total**: calcula el total de gigavatios/hora producidos.
        - Además, las funciones normales pueden convertirse en funciones globales si el usuario ha elegido mostrar los dos años (_se explicará más adelante_).
    - La función global "**Total global**" aparece después de haberse mostrado los datos de los dos años. Esta función realiza la suma de todas las fuentes de energía de un determinado año.

### **EXPLICACIÓN DEL FICHERO**
El documento utilizado en el proyecto es un archivo .csv (_Comma Separated Values_) en el cual se recogen los datos de la producción de energía de España en gigavatios por hora entre los años 2021 y 2022. 
(**imagen del fichero en excel**) 
- En primer lugar, como las primeras líneas no son importantes para el trabajo, implementamos un bucle `while` que cuente el número de líneas en el que hay que empezar a escanear:
```
char c; //declaramos una variable char para contar los saltos de línea
		int nlineas = 0; //iniciamos el contador en 0
		while(fscanf(plectura, "%c", &c) != EOF)
		{
			if(c == '\n')
			{
				nlineas++;
				//cada vez que encuentra un \n suma 1 al número de líneas
			}
			if(nlineas==5)
			{
				break;
				//para al final de la linea 5 para empezar a escanear en la 6
			}
		}
```
-Tras hallar la línea en la que se debe empezar a escanear, usamos un bucle `for` donde usar `fscanf`. Este bucle empieza en la sexta línea del fichero y recorre 17 filas del fichero, guardando los datos numéricos en vectores:
```
int i=0; //contador para el bucle for
		int nfuentes = 16; //líneas con los datos con los que se va a trabajar
		energia fuente[40]; //vector donde guardar los valores de las energías
		for(i; i<=nfuentes; i++)
		{
			fscanf(plectura, "%[^,]s", fuente[i].nombre); //fscanf del tipo de energía
			fscanf(plectura, "%c", &c); //fscanf para la coma que separa la fuente y los datos
			fscanf(plectura, "%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f,%f", 
			&fuente[i].gwh[0], &fuente[i].gwh[1], &fuente[i].gwh[2], &fuente[i].gwh[3], &fuente[i].gwh[4], &fuente[i].gwh[5], &fuente[i].gwh[6], &fuente[i].gwh[7], &fuente[i].gwh[8],
			&fuente[i].gwh[9], &fuente[i].gwh[10], &fuente[i].gwh[11], &fuente[i].gwh[12], &fuente[i].gwh[13], &fuente[i].gwh[14], &fuente[i].gwh[15], &fuente[i].gwh[16], &fuente[i].gwh[17], &fuente[i].gwh[18],
			&fuente[i].gwh[19], &fuente[i].gwh[20], &fuente[i].gwh[21], &fuente[i].gwh[22], &fuente[i].gwh[23]);
		}
```
