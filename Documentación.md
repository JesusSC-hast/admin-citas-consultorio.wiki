# Acerca de

Admin Citas Consultorio es una aplicación desarrollada en Java que simula un sistema de administración de citas para un consultorio clínico. Permite registrar doctores, pacientes y crear citas, además de relacionar cada cita con un doctor y un paciente específico.

### **Proyecto**
**Título**: Admin Citas Consultorio

**Contenido**:

## Proyecto

### Diagrama de Flujo

![Diagrama de flujo drawio](https://github.com/JesusSC-hast/admin-citas-consultorio/assets/128650738/f07105eb-4a03-4288-b02e-8b1368fba049)


### Descripción de Clases

#### Clase `SistemaCitas`
- **Propósito:** Maneja la lógica principal del sistema de citas.
- **Métodos:**
  - `cargarDatos()`: Carga los datos desde archivos CSV.
  - `guardarDoctores()`, `guardarPacientes()`, `guardarCitas()`, `guardarAdministradores()`: Guarda los datos en archivos CSV.
  - `agregarDoctor(Doctor doctor)`: Agrega un nuevo doctor.
  - `agregarPaciente(Paciente paciente)`: Agrega un nuevo paciente.
  - `agregarCita(Cita cita)`: Agrega una nueva cita.
  - `autenticarAdmin(String id, String password)`: Autentica a un administrador.
  - `ejecutar()`: Método principal que inicia la aplicación y muestra el menú principal.

#### Clase `Doctor`
- **Propósito:** Representa a un doctor en el sistema.
- **Atributos:**
  - `int id`: Identificador único del doctor.
  - `String nombreCompleto`: Nombre completo del doctor.
  - `String especialidad`: Especialidad del doctor.
- **Métodos:**
  - `toString()`: Devuelve una representación en formato CSV del doctor.

#### Clase `Paciente`
- **Propósito:** Representa a un paciente en el sistema.
- **Atributos:**
  - `int id`: Identificador único del paciente.
  - `String nombreCompleto`: Nombre completo del paciente.
- **Métodos:**
  - `toString()`: Devuelve una representación en formato CSV del paciente.

#### Clase `Cita`
- **Propósito:** Representa una cita en el sistema.
- **Atributos:**
  - `int id`: Identificador único de la cita.
  - `LocalDateTime fechaHora`: Fecha y hora de la cita.
  - `String motivo`: Motivo de la cita.
  - `Doctor doctor`: Doctor asignado a la cita.
  - `Paciente paciente`: Paciente asignado a la cita.
- **Métodos:**
  - `toString()`: Devuelve una representación en formato CSV de la cita.

#### Clase `Administrador`
- **Propósito:** Representa a un administrador en el sistema.
- **Atributos:**
  - `String id`: Identificador del administrador.
  - `String password`: Contraseña del administrador.
- **Métodos:**
  - `autenticar(String id, String password)`: Verifica si las credenciales del administrador son correctas.


