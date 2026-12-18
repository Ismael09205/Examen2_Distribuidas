# Escuela Politecnica Nacional

**Nombre:** Ismael Narvaez

**Repositorio:** [Ismael09205/Examen2_Distribuidas](https://github.com/Ismael09205/Examen2_Distribuidas)

## Evidencia solicitada

### Funcionamiento simultaneo de los cuatro contenedores

Las aplicaciones web y los servidores de base de datos funcionan simultaneamente.

### Registro de informacion desde ambas aplicaciones web

Registro realizado desde la primera aplicacion web, disponible en el puerto `8082`.

![Registro en la primera web mediante el puerto 8082](assets/evidencia-01.png)

## Bases de datos

### Base de datos principal

![Base de datos principal](assets/evidencia-02.png)

### Base de datos replicada (secundaria)

![Base de datos replicada](assets/evidencia-03.png)

## Registro desde la segunda instancia web

Registro realizado desde la primera aplicacion web mediante el puerto `8085`.

![Registro en la primera web mediante el puerto 8085](assets/evidencia-04.png)

### Primera base de datos (principal)

![Tabla de la primera base de datos](assets/evidencia-05.png)

### Segunda base de datos (secundaria)

![Tabla de la segunda base de datos](assets/evidencia-06.png)

### Replicacion de datos entre los nodos primario y secundario

![Evidencia de replicacion entre nodos](assets/evidencia-07.png)

## Servidor primario

![Servidor primario](assets/evidencia-07.png)

## Servidor secundario

![Servidor secundario](assets/evidencia-08.png)

## Prueba de tolerancia a fallos

Se detuvo el servidor web 2 para comprobar el funcionamiento de la instancia restante.

### Fallo del servidor web 2

![Evidencia del fallo del servidor web 2](assets/evidencia-09.png)

### Servidor web detenido

![Servidor web 2 detenido](assets/evidencia-10.png)

### Registro en la segunda instancia

![Registro realizado en la segunda instancia](assets/evidencia-11.png)

### Base 1 - registro

![Registro en la base 1](assets/evidencia-12.png)

### Base 2 - registro

![Registro en la base 2](assets/evidencia-13.png)

### Replicacion posterior al fallo

![Replicacion de los registros posteriores al fallo](assets/evidencia-13.png)
