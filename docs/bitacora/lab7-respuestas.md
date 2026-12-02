# Laboratorio 6 · Respuestas · E059 

1. (C01) ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones
recomiendas y por qué?
LLAMADAS= 1 sesión: 7.6 llamadas/seg, 2 sesiones: 13.8 llamadas/seg, 8 sesiones: 11.9 llamadas/seg
P95= 1 sesión: 143 ms, 2 sesiones: 164 ms, 8 sesiones: 1096 ms
Recomendaría 2 sesiones, debido a que tiene el mayor número de llamadas por segundo y tiene la segunda mejor latencia con 164 ms, subir el número de sesiones bajaría el número de llamadas por segundo y además subiría los milisegundos de latencia, y tener solo 1 sesión supondría tener muchas llamadas por segundo. 

2. (C01) ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
Domina resmgr:cpu quantum, con un 71.9 % de las muestras, solo el 28.1 % del tiempo muestreado estuvo realmente en la CPU.

3. (C01) Comprueba la ley de Little (N = X · R) con tus tres medidas.
1 Sesión: 7.6 * 0.1288 = 0.978
2 Sesión: 13.8 * 0.1435 = 1.98
8 Sesión: 11.9 * 0.6605 = 7.86
La ley se cumple, el número calculado (N) coincide con el número de sesiones lanzadas (Son números muy próximos).


