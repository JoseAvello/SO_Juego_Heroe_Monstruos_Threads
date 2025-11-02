Tarea 2 - Sistemas Operativos
Simulación tipo "Doom"

Integrante(s):
Nombre: José Avello, Alvaro Valdevenito
Sección: 01
Profesor: Yerko Ortiz

Descripción:
El programa simula un héroe que se mueve dentro de un tablero siguiendo una ruta predefinida. Existen varios monstruos que atacan cuando el héroe entra en su rango de visión.
Cada héroe y monstruo se ejecuta en hilos (threads) independientes, y se usa sincronización con mutex para evitar conflictos de acceso a variables compartidas evitando problemas de concurrencia.

Compilación:
En una terminal Linux o UNIX, ejecutar:
make

Esto generará un ejecutable llamado:
Juego_SO

Ejecución:
Para ejecutar la simulación, usar:
./Juego_SO <archivo_config.txt>

ejemplo->
    ./Juego_SO ejemplo1.txt

El archivo de configuración define el tamaño del tablero, los datos del héroe, su ruta y las estadísticas de los monstruos.

Funcionamiento general:

1. Se lee la configuración del archivo de entrada.
2. Se crean hilos para el héroe y para cada monstruo.
3. El héroe sigue su ruta y ataca a los monstruos que estén dentro de su rango de ataque.
4. Los monstruos se mueven hacia el héroe cuando lo ven estos se encargan de alertar a los  demas monstruos que esten cerca en base a su rango de vision. Luego si se cumple la distancia de ataque para cada uno este ataca al heroe.
5. La simulación termina cuando el héroe completa su ruta o muere.

Requisitos:

* Sistema operativo Linux o UNIX.
* Compilador gcc con soporte para pthread.