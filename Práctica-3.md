# **Resumen**
**El comando awk** permite explorar archivos y realizar acciones como buscar patrones, procesar datos y hacer operaciones como impresión, cálculos y modificaciones. Utiliza su propio lenguaje de programación y opera línea por línea en los archivos de texto.

**El manejo de scripts** implica crear, editar y ejecutar archivos de texto con comandos para automatizar tareas en un sistema operativo. Los scripts, escritos en lenguajes como Bash o Python, se usan para tareas repetitivas y ayudan a ahorrar tiempo y reducir errores mediante la automatización, depuración y mantenimiento continuo.
# **Introducción**
El comando **awk** te permite explorar archivos y llevar a cabo determinadas acciones. Permite buscar patrones específicos, procesar datos y realizar operaciones como impresión, cálculos y modificaciones. **awk** utiliza su propio lenguaje de programación y opera línea por línea en los archivos de texto.

**El manejo de scripts** involucra la creación, edición y ejecución de archivos de texto que contienen una serie de comandos para automatizar tareas en un sistema operativo. Estos scripts se utilizan para tareas repetitivas y pueden estar escritos en varios lenguajes de scripting, como Bash o Python. El proceso incluye la creación del script, su edición para corregir errores o agregar funcionalidades, la ejecución para realizar tareas automatizadas, la depuración para resolver problemas, y el mantenimiento para actualizaciones futuras. Los scripts son herramientas útiles para ahorrar tiempo y reducir errores en procesos rutinarios.
## **Objetivos**
### **Objetivo General**
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
### **Objetivos Específicos**
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
# **Desarrollo**
## **Script 1:**
Para generar un script en bash a través de menú se hace lo siguiente:
* Primero se ingresa en superusuario.

`$ su -`
* Luego con nano se crea el menú.

`# nano Menu.sh`
* Después mostramos los archivos que contiene shell

`cat /etc/shells`

* Configuramos nuestro menú.

#!/bin/bash

#Función para listar los usuarios:

`listar_usuarios() {
    echo "Usuarios existentes en el sistema"
    cut -d: -f1 /etc/passwd
}`

#Función para listar los grupos:

`listar_grupos() {
    echo "Grupos existentes en el sistema"
    cut -d: -f1 /etc/group
}`

#Función para listar las terminales disponibles:

`listar_terminales() {
    echo "Terminales disponibles en el sistema"
    who -a | awk '{print $1, $2, $3}' | sort | uniq
}`

#Función para mostrar los grupos de un usuario:

`mostrar_grupos_usuario() {
    read -p "Introduce el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos a los que pertenece el usuario $usuario:"
        id -nG "$usuario"
    else
        echo "Error: el usuario '$usuario' no existe."
    fi
}`

#Función para mostrar información de un usuario:

`info_usuario() {
    read -p "Introduce el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Información del usuario $usuario:"
        id "$usuario"
    else
        echo "Error: el usuario '$usuario' no existe."
    fi
}`

#Menú principal:

`while true; do
    echo "Seleccione una opción:"
    echo "1) Listar usuarios existentes"
    echo "2) Listar grupos existentes"
    echo "3) Listar terminales disponibles"
    echo "4) Mostrar grupos de un usuario"
    echo "5) Mostrar información de un usuario"
    echo "6) Salir"
    read -p "Opción: " opcion
    case $opcion in
        1) listar_usuarios ;;
        2) listar_grupos ;;
        3) listar_terminales ;;
        4) mostrar_grupos_usuario ;;
        5) info_usuario ;;
        6) echo "Saliendo..."; exit 0 ;;
        *) echo "Opción no válida. Intente de nuevo." ;;
    esac
    echo ""
done`

* Damos permisos de ejecución.

`chmod +x Menu.sh`

* Ejecutamos el script.

`./Menu.sh`
## **Script 2:**
Validar el usuario o grupo que exista, caso contrario mostrar mensaje de error hacemos lo siguiente:

#!/bin/bash

read -p "jairo2006" usuario

if getent passwd "$jairo" > /dev/null 2>&1; then
else
    echo "Error: El usuario '$usuario' no existe."
## **Script 3:**
Para subir el archivo logs al servidor se hace lo siguiente usando SCP:

`scp ~/Descargas/documentos [jairo2006@192.168.18.12:/home/admin/descargas/](mailto:jairo2006@192.168.18.12:/home/admin/descargas/)` 
## **Script 4:**
Hacer un filtrado *awk* para ver la lista con valores únicos de ¨Nombre completo de usuario¨, ¨Nombre de evento¨ e ¨Dirección IP¨ hacemos lo siguiente:

`awk -F',' 'NR > 1 {print $2}' logs.csv | sort | uniq > usuarios_unicos.txt
awk -F',' 'NR > 1 {print $7}' logs.csv | sort | uniq > eventos_unicos.txt
awk -F',' 'NR > 1 {print $9}' logs.csv | sort | uniq > ips_unicas.txt
`
*Se seleccione un nombre completo de usuario y de tal usuario visualice ¨Nombre de evento¨ y la marca de tiempo.
#!/bin/bash

read -p "JAIRO EDUARDO SISALEMA TONATO: " usuario

if grep -q "$usuario" usuarios_unicos.txt; then
    # Filtrar datos del usuario
    awk -F',' -v user="$usuario" 'NR==1 || $2==user {print $7";"$1}' logs.csv > "${usuario// /}-$(date +%d%m_%Y).csv"
    echo "Archivo generado: ${usuario// /}-$(date +%d%m_%Y).csv"
else
    echo "Error: JAIRO EDUARDO SISALEMA TONATO'$usuario'"
fi

*De esa selección generar un archivo de salida separado por ¨;¨ con el nombre de archivo ¨usuario-fechaActual.csv¨

fecha_actual=$(date +'%d_%m_%Y')
archivo_salida="${nombre_usuario// /_}-${fecha_actual}.csv"
awk -F',' -v usuario="$nombre_usuario" '$2 == usuario {print $7 ";" $1}' logs.csv > "$archivo_salida"
echo "Archivo CSV generado: $archivo_salida"
# **Conclusiones**
*El comando awk* es una herramienta poderosa y versátil para la manipulación y procesamiento de archivos de texto en sistemas Unix y Linux. Permite a los usuarios buscar patrones específicos, realizar cálculos y modificar datos directamente desde la línea de comandos. Su lenguaje de scripting propio facilita la automatización de tareas repetitivas, lo que lo convierte en una herramienta esencial para administradores de sistemas y desarrolladores.

*El manejo de scripts* implica la creación, edición y ejecución de archivos de texto que contienen una serie de comandos para automatizar tareas en un sistema operativo. Los scripts, escritos en lenguajes como Bash o Python, son herramientas valiosas que permiten a los usuarios automatizar procesos repetitivos, ahorrar tiempo y reducir errores. Al utilizar scripts, se pueden realizar tareas de administración del sistema, procesamiento de datos, generación de informes y mucho más de manera eficiente.

Estas herramientas son fundamentales para mejorar la productividad y la gestión de sistemas en entorno Linux.
# **Recomendaciones**
*Comando *awk**
1. Escribir y ejecutar scripts.
2. Usar variables y matrices.
3.Manipular cadenas y números.
4. Manejo de caracteres especiales y patrones.
5. Combinación con otros comandos.

*Manejo de los Scripts*
1. Mantén tus scripts organizados.
2. Prueba tus scripts.
3. Usa nombres de variables claros.
4. Implementa medidas de seguridad.
5. Gestiona los permisos de forma adecuada.
6. Registra las operaciones importantes.
7. Planifica la ejecución de scripts.
# **Referencias**
[Comando AWK:]
(https://www.ionos.com/es-us/digitalguide/servidores/configuracion/comando-awk-de-linux/?srsltid=AfmBOooKK8enTbOzsX57oISMBa2UkZzeATQTnmdgyBEmm8CNN46aksBI)

[Manejo de los Scritps:]
(https://www.inboundcycle.com/diccionario-marketing-online/script)

[Uso de AWK:]
(https://es.linkedin.com/advice/0/what-some-tips-using-awk-command-linux-skills-operating-systems-xyvbf?lang=es&lang=es)

[Uso de Scritps:]
(https://axarnet.es/blog/bash-script)