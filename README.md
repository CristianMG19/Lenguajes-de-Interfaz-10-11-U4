# Prácticas de Unidad 4

Alumno: Medina González Cristian Roberto - 23170234  
Materia: Lenguajes de Interfaz  
Docente: Ing. José Luis Medina Jiménez  
Horario: 10:00 - 11:00

## Práctica 01. Cursor y colores

Muestra texto amarillo sobre fondo azul y coloca ABCD en una posición de la consola. Después cambia los colores y escribe XY sobre las letras centrales, de modo que queda AXYD. Hay que presionar una tecla en cada pausa para seguir los cambios. Conviene usar una consola de al menos 80 columnas.

Archivo: Practica01/main.asm.

## Práctica 02. C y ensamblador

El programa en C envía los números 20 y 13 al procedimiento Sumar. El ensamblador hace la suma y devuelve el resultado en EAX. C lo muestra en pantalla.

Archivos: Practica02/main.c y Practica02/Sumar.asm. Los dos forman un mismo proyecto y deben compilarse para 32 bits.

## Práctica 03. Unidades de almacenamiento

Consulta las letras de las unidades disponibles y las muestra en pantalla. Para observar una unidad nueva, se conecta una memoria y se presiona una tecla para actualizar. ESC cierra el programa.

Archivo: Practica03/main.asm. La consulta muestra las unidades lógicas disponibles; no distingue cuáles son USB ni compara automáticamente la lista anterior con la nueva. El cambio se observa al actualizar la pantalla.

## Cómo abrirlas

1. Extraer el ZIP completo.
2. Tener Visual Studio 2022 con las herramientas de C++ para escritorio, MASM y un SDK de Windows. Irvine32 debe estar instalado en C:\Irvine; si está en otra ubicación, ajustar IrvineDir en el proyecto.
3. Abrir Practicas_U4.sln para ver las tres prácticas, o la solución individual dentro de cada carpeta.
4. Seleccionar Debug y x86. En la solución general, establecer como proyecto de inicio la práctica que se quiera ejecutar.
5. Compilar y ejecutar. Para observar la salida de la práctica 02 antes de que cierre la ventana, usar Ctrl+F5.
