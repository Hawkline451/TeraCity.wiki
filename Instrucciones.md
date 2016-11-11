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

Deben clonar el rep de https://github.com/Hawkline451/TeraCity/
Para los commit deben crear una branch en el proyecto con el nombre 2016_2_TuRequisito, luego moverse a la nueva branch para ello:
*     git checkout -b 2016_2_TuRequisito
* revisar si estas en la rama con git status
* Si se agregaron archivos nuevos (Solo si se agregaron!!!) ejecutar git add modules/DirectorioDeLosArchivosAgregados
* Realizar el commit git commit -A -m "Este es mi mensaje para el commit"
* Realizar el push para subir el repo git push -u 2016_2_TuRequisito






##Compilar y ejecutar

* En Windows:
    En el directorio de origen de Teracity ejecutar el comando gradlew eclipse en la consola         
* En Linux:
    sudo ./gradlew eclipse         


Ahora ya ejecutado gradle, pueden hacer un import en eclipse, pero esta vez a un workspace personalizado, usando import existing project sobre teracity (les recomiendo crear un working set ya que importa cada branch por separado).

El proyecto funciona correctamente en eclipse Mars, en Neon no se han encontrado problemas y en Kepler no funciona, debido a problemas con las dependencias. 
Asegurarse que tengan las variables de entorno con java 8 seteadas correctamente.

Por último para ejecutara TeraCity en eclipse, se debe ejecutar el main que se encuentra en el paquete PC.