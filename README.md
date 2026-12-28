# PowerFlex 525 · aprender a programarlo

Guía interactiva en español para aprender a programar el variador PowerFlex 525 desde su teclado.

Material de estudio interno del taller eléctrico.

Todo está en un solo archivo: `index.html`.

---

## Módulos

- **Teclado:** las teclas, la pantalla y la rutina para cambiar un parámetro.
- **Tu equipo:** el modelo del variador, la placa del motor y la del reductor, con el cálculo de torque, velocidad y carga.
- **Puesta en marcha:** preguntas que arman la lista de parámetros y dibujan el cableado de control.
- **Aplicaciones:** ejemplos resueltos, con cableado, parámetros y simulador del portón.
- **Bornes:** la regleta, 2 y 3 hilos, entradas, salidas y analógicas, con sus dibujos.
- **Parámetros:** los 509, con buscador, valor de fábrica, rango, opciones y página del manual. Trae el revisor de valores.
- **Fallas:** los códigos F, qué revisar, cómo borrarlos y qué mirar si no arranca.
- **StepLogic:** secuencias con L180 a L187, con escalera, simulador sobre el dibujo del cableado, temporizador y contador.
- **PID:** preguntas que arman el lazo, consigna en porcentaje y cómo afinarlo.
- **Posición:** encoder, cuentas por unidad, modos y home.
- **Red:** dirección IP desde el teclado, Modbus RTU, palabra de mando y de estado.
- **Glosario.**

---

## Aplicaciones

Casos completos: qué hace la máquina, cómo se cablea y qué parámetros se tocan.

- De nuestro taller: el portón con un pulsador y dos finales de carrera (plano rev 2).
- Casos típicos: pulsadores con potenciómetro, banda de tres velocidades, subir y bajar, ventilador con 4 a 20 mA, bomba con PID, mezcladora, contador y PLC por EtherNet/IP.

---

## Armar y leer

La guía trabaja en las dos direcciones.

- **Armar:** contestas preguntas y sale la lista. El botón «Revisar esta lista» la pasa al revisor.
- **Leer:** escribes los valores que tiene un variador y dice qué hace cada uno y cuáles ya no están de fábrica.
- Si la lista trae códigos `L180` a `L187`, explica la secuencia y la abre en el armador de StepLogic.
- En StepLogic, el valor de un paso se escribe directo sobre la pantalla del armador, o en la tabla de la secuencia, y las respuestas se marcan solas.

---

## Tu equipo

Escribes lo que dicen las placas y las cuentas se hacen solas.

- **Variador:** con el número de catálogo, por ejemplo `25B-D4P0N104`, dice familia, voltaje, corriente, potencia, bastidor y filtro.
- **Motor:** con potencia y rpm sale el torque nominal, los polos y el deslizamiento.
- **Reductor:** con la relación sale la velocidad y el torque en el eje de salida.
- **Carga:** con un diámetro sale la velocidad lineal y la fuerza. Con la corriente y la potencia que marca el variador, qué tan cargado va el motor.

Avisa si el motor no cabe en el variador o si el reductor queda chico.

---

## El simulador

Está en StepLogic › Simulador. También hay un atajo en la portada.

La secuencia corre sobre el dibujo del cableado.

- Tocas un pulsador o un final de carrera en el dibujo y se cierra o se abre.
- Los hilos con tensión se pintan de verde.
- La escalera marca el paso en curso y los contactos que se cumplen.
- Ahí mismo se elige qué hay en cada entrada: pulsador, contacto abierto o contacto cerrado.

---

## El motor en el simulador

Debajo de la pantalla una franja dice si el motor gira o está parado.

- Da el sentido, la frecuencia y el voltaje aproximado en U, V y W.
- En el dibujo, el motor gira cuando el variador le manda salida.
- El voltaje sale en voltios si está escrito el de placa en Tu equipo. Si no, sale en porcentaje.
- En el variador, la frecuencia real está en `b001` y el voltaje en `b004`.

---

## Dos finales de carrera en una entrada

Es el cableado del plano del portón.

- K2, Relay 2, bornes R5 y R6: cerrado en reposo. Deja pasar a LS-A.
- K1, Relay 1, bornes R1 y R2: abierto en reposo. Deja pasar a LS-B.
- Los dos relés siguen a la salida StepLogic: `t076 = 24` y `t081 = 24`.

El simulador lee LS-A o LS-B según el paso, igual que el variador.

---

## Revisar valores

Está en Parámetros › Revisar valores.

Escribes un parámetro por línea, por ejemplo `P046 = 2`.

La guía dice si el variador acepta ese valor, qué significa, si ya no es el de fábrica y si se contradice con los demás.

---

## Qué quiere decir «válido»

Que el variador acepta ese valor.

No dice que sea el que tu máquina necesita.

Los límites que dependen del tamaño del variador, como las corrientes, se comprueban si escribes su modelo.

---

## Cómo usarla sin internet

1. Descarga `index.html`.
2. Ábrelo con Chrome.

No necesita conexión ni instalar nada.

En Android, el visor de archivos no ejecuta los botones. Elige «Abrir con» y luego Chrome.

---

## Las páginas del manual

Cada parámetro y cada falla dice en qué página del manual está.

Al tocar la página se abre el manual en línea, en la biblioteca de Rockwell. Eso sí pide internet.

---

## Usar tu PDF descargado

Funciona en una computadora.

1. Guarda el PDF del manual en la misma carpeta que `index.html`.
2. Ponle el nombre `520-um001_-es-e.pdf`.
3. Al pie de la guía, elige «Abrir mi PDF descargado».

Desde entonces cada página abre tu PDF, sin internet.

---

## De dónde salen los datos

Del manual del usuario del variador PowerFlex serie 520, publicación 520-UM001O-ES-E de Rockwell Automation, de septiembre de 2025.

El manual no está en este repositorio. Se descarga gratis en la biblioteca de Rockwell: rok.auto/literature.

Los nombres de las otras familias PowerFlex son los del catálogo de productos de Rockwell Automation.

---

## Aviso

Es material de estudio independiente, escrito con palabras propias.

No es un documento de Rockwell Automation ni reemplaza al manual.

Confirma cada valor en el manual de tu variador antes de ponerlo en marcha.

---

## Lo que no cubre

- Instalación de potencia: cables, fusibles y puesta a tierra.
- La función de seguridad (desconexión de par segura) a fondo.
- Motores de imanes permanentes y de reluctancia.
- Configurar el variador dentro del programa de un PLC.

Para eso, el manual.

---

## Tipografías

El archivo lleva incrustadas Atkinson Hyperlegible, IBM Plex Mono y Saira Condensed.

Las tres tienen licencia SIL Open Font License 1.1.
