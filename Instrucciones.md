##Requerimientos Previos

En windows primero debe estar instalado Git, para distribuciones de linux deberia estar Git por defecto.

Se debe revisar que los nombres de usuarios concuerden con el nombre del computador al momento de realizar los commit.
Usar cliente git es optativo.

En la consola de comandos revisar nombre y email.

git config --global user.name<br>
git config --global user.email

Dichos datos deben concoordar con los datos de la cuenta GitHub si no lo concuerdan deben cambiarse

git config --global user.name "nuevoNombre" <br>
git config --global user.email "nuevoEmail"

##Compilar y ejecutar

* En Windows:
    En el directorio de origen de Teracity ejecutar el comando gradlew eclipse en la consola         
* En Linux:
    sudo ./gradlew eclipse         


Ahora ya ejecutado gradle, pueden hacer un import en eclipse, pero esta vez a un workspace personalizado, usando import existing project sobre teracity. Con el gradle eclipse hecho (les recomiendo crear un working set ya que importa cada branch por separado).

El proyecto funciona en correctamente en eclipse Mars, en Neon no se han encontrado problemas y en Kepler no funciona, debido a problemas con las dependencias. 
Asegurarse que tengan las variables de entorno con java 8 seteadas correctamente.

Por último para ejecutara TeraCity en eclipse, se debe ejecutar el main que se encuentra en el paquete PC.