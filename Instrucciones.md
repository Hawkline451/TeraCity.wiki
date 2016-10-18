##Requerimientos Previos

En windows primero se debe instalar Git
Se debe revisar que los nombres de usuarios concuerden con el nombre del computador al momento de realizar los commit.
Usar cliente git es optativo

En la consola de comandos revisar nombre y email.

git config --global user.name
git config --global user.email

Dichos datos deben concoordar con los datos de la cuenta GitHub si no lo concuerdan deben cambiarse

git config --global user.name "nuevoNombre"
git config --global user.email "nuevoEmail"

##Compilar y ejecutar

<ul class="ulStyle">
<li>En Windows:
En el directorio de origen en la consola ejecutar el comando gradlew eclipse</span></li>         
<li>En Linux:
sudo ./gradlew eclipse</li>           
</ul>

Ahora ya ejecutado gradle, pueden volver a hacer un import existing project en eclipse, pero a un workspace personalizado, esta vez usando import existing project sobre teracity, con el gradle eclipse hecho, les deberia dejar importar el proyecto (les recomiendo crear un working set ya que importa cada branch por separado).

El proyecto funciona en correctamente en eclipse Mars, en Neon se han encontrado problemas y en Kepler no funciona. 
Asegurarse que tengan las variables de entorno con java 8 seteadas correctamente
