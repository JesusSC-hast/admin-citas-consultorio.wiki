## Guías

### Configuración

1. Clona el repositorio:
    ```sh
    git clone https://github.com/JesusSC-hast/admin-citas-consultorio.git
    ```
2. Abre el proyecto en tu IDE (por ejemplo, IntelliJ IDEA).
3. Asegúrate de tener JDK 11 instalado y configurado.

### Ejecución del Programa

1. Compila el proyecto en tu IDE.
2. Ejecuta la clase `SistemaCitas` desde tu IDE.

### Crear un JAR Ejecutable

1. Ve a `File > Project Structure > Artifacts` en IntelliJ IDEA.
2. Añade un nuevo JAR, selecciona `From modules with dependencies`.
3. Configura la salida del JAR para que incluya todas las dependencias.
4. Compila el proyecto con `Build > Build Artifacts`.
5. El JAR ejecutable se generará en el directorio especificado. Usa el siguiente comando para ejecutar el JAR:
    ```sh
    java -jar ruta/al/archivo/AdminCitasConsultorio.jar
    ```