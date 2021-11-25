# Driver Open Source para Control de Motores DC

El proyecto busca convertir señales analógicas transmitidas a través de puertos de computador en entradas válidas y utilizables en circuitos que requieran de ciertas señales para generar movimiento. Para ello, el fuerte del producto será el driver generado en un sistema operativo open source, de manera que dicho código permita la transmisión de ciertas señales a puertos físicos, específicamente de tipo USB, para ser recibidos en un circuito externo al equipo en el que está ejecutándose.

El proyecto se divide en cuatro grandes etapas, las cuales se explican más a fondo en su respectiva sección. Para el funcionamiento del sistema se recomienda compilar/ejecutar las etapas en el siguiente orden:

1. Driver
2. Servidor/Biblioteca
3. Interfaz gráfica
4. Hardware 