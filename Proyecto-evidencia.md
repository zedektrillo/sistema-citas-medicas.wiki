Clase: Usuario 

Es la clase base (padre) que contiene los atributos comunes para cualquier persona en el sistema. Al ser abstracta, no se pueden crear "Usuarios" genéricos, solo Doctores o Pacientes.

    Variables:

        id (String): Identificador único.

        nombre (String): Nombre completo del usuario.

    Métodos:

        getId(), getNombre(): Métodos getter para acceder a la información.

Clase: Doctor 

Representa al personal médico.

    Variables:

        especialidad (String): Área médica del doctor (Ej: Pediatría).

    Métodos:

        toString(): Método sobrescrito para mostrar la información del doctor con formato profesional.

Clase: Paciente 

Representa a las personas que solicitan las citas.

    Métodos:

        toString(): Muestra los datos del paciente con su ID.

Clase: Cita

Es la clase relacional que conecta a todos los elementos.

    Variables:

        id (String): Folio de la cita.

        fechaHora (String): Momento programado de la cita.

        motivo (String): Descripción del malestar o consulta.

        doctor (Doctor): Objeto del tipo Doctor que atenderá.

        paciente (Paciente): Objeto del tipo Paciente que será atendido.

    Métodos:

        toString(): Genera el formato de la ficha de la cita para impresión en consola.

Clase: Main 


Es el motor de la aplicación y donde se gestiona la persistencia de datos.

    Variables:

        doctores, pacientes, citas: Listas (ArrayList) que almacenan los objetos en memoria.

    Métodos clave:

        inicializarSistemaArchivos(): Regenera los archivos en la carpeta /db si no existen.

        menu(): Gestiona la navegación del usuario.

        crearCita(): Lógica para validar que el doctor y el paciente existan antes de agendar.

        guardarEnArchivo(): Escribe los datos en los archivos de texto para persistencia.
