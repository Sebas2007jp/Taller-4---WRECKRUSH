# Ajuste rápido de ritmo y navegación

- Flecha de orientación después del tutorial: lleva a objetos, mejoras, puertas o consola según la meta pendiente.
- Panel B: total de objetos destruidos, daño acumulado, daño que falta y objetos pendientes por coloso.
- Viaje directo a la consola de cada coloso cuya isla ya esté desbloqueada. Las islas bloqueadas abren su compra. Viajar cancela las peleas activas para evitar ataques desde otra zona.
- Movimiento de 22 unidades por segundo, aceleración 110, frenado 100 y retroceso al 80 %. Mayús permite correr un 40 % más rápido.
- Recompensas de objetos multiplicadas por dos, conservando precios y premios de los jefes.
- Despertar de jefes con 14, 16 y 18 destrucciones. Placas con 500, 650 y 800 de vida; núcleos con 500, 600 y 700.

Se usó IA para implementar y comprobar este bloque. El tamaño geométrico de la ciudad se mantiene; los viajes directos reducen los recorridos. Falta cronometrar una partida completa para validar el balance con jugadores.

## Integración tras el pull

Se resolvieron los cinco archivos en conflicto del respaldo de navegación sobre `7e083dd`, conservando los nombres del equipo y las mejoras locales. El respaldo de Git se conserva.

El salto se calcula con los parámetros del equipo: 1,5 metros de altura y 0,8 segundos en el aire. Los ataques de suelo vuelven a intervalos de 6, 5 y 4 segundos: la fórmula remota dejaba al tercer jefe con intervalo cero. Las pruebas verifican el salto configurado, los requisitos reducidos y los textos actuales.

Validación: 162 pruebas sin fallos, más comprobación de escena para estadísticas, orientación y viajes con protección de islas bloqueadas. Las pruebas se ejecutaron en una copia temporal con guardado separado. Falta probar visualmente el salto y cronometrar una partida completa. Se usó IA para resolver conflictos y detectar estas dos incoherencias de combate y salto.
