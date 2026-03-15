1. Objetivo del proyecto

Desarrollar un sistema robótico marino autónomo modular capaz de explorar la costa mediterránea española.

El sistema combina:

Boya inteligente de superficie

Vehículo submarino tipo ROV

Operación autónoma o manual desde tierra

La arquitectura prioriza:

robustez en mar abierto

autonomía energética parcial

comunicaciones permanentes

capacidad de inspección submarina

2. Concepto general del sistema

El sistema está compuesto por tres niveles:

OPERADOR EN TIERRA
│
│ comunicaciones
▼
BOYA INTELIGENTE (superficie)
│
│ tether corto
▼
ROV / DRON SUBMARINO 3. Filosofía de arquitectura

Se adopta un modelo maestro–esclavo.

Boya (maestro)

Encargada de:

navegación global

comunicaciones

posicionamiento GPS

gestión energética

planificación de misión

control de alto nivel

enlace con operador

registro de datos

ROV (esclavo)

Encargado de:

propulsión submarina

control de profundidad

estabilización

sensórica submarina

captura de vídeo

El ROV ejecuta órdenes de la boya.

4. Plataforma submarina elegida

Para evitar diseñar un submarino desde cero, se parte de una plataforma existente:

CPS-5 underwater drone

Motivos:

diseño probado

documentación disponible

arquitectura modular

propulsores y control ya resueltos

reduce riesgo técnico

La prioridad del proyecto es innovar en el sistema completo, no reinventar el ROV.

5. Modos operativos del sistema

Se definieron tres modos principales.

5.1 Modo tránsito

Objetivo: desplazamiento eficiente.

Características:

ROV acoplado a la boya

resistencia hidrodinámica mínima

sin cable expuesto

sistema compacto

BOYA
│
ROV
5.2 Modo exploración

El ROV se desacopla y opera bajo la boya.

Características:

tether corto

movimiento controlado

exploración local

BOYA
│
│ tether
│
ROV
5.3 Modo manual

El operador en tierra puede tomar control del ROV.

Flujo:

operador
│
▼
boya
│
▼
ROV

Esto permite:

inspecciones precisas

resolución de incidentes

control directo del vídeo

6. Sistema de acople ROV–boya

Se diseñó un sistema de docking mecánico simple y robusto.

Principios:

autoalineación

cierre automático

apertura activa

pocas piezas móviles

tolerante a errores

Diseño del acople

Componentes:

Embudo de captura

Barra transversal en el ROV

Dos pestillos con muelle

Corredera de liberación

Funcionamiento
Aproximación

ROV sube bajo la boya.

\ /
\ /
V
│
─────
│
Entrada

La barra abre los pestillos.

[\ /]
O
Captura automática

Los pestillos cierran.

[< >]
O
Desacople

Una corredera abre ambos pestillos.

7. Materiales del sistema de docking

Partes críticas:

barra del ROV → acero inoxidable 316 o titanio

ejes → acero inoxidable

muelles → acero inoxidable marino

Partes imprimibles:

embudo

guías

carcasa del mecanismo

Regla de diseño:

el plástico guía
el metal soporta carga 8. Sistema energético
Boya

Contiene:

baterías principales

gestión energética

posible carga solar

convertidores DC-DC

electrónica principal

ROV

Inicialmente mantiene su batería interna.

Fase posterior:

posible alimentación desde la boya

batería del ROV como respaldo

No se recomienda usar directamente el puerto de carga del ROV como alimentación principal.

9. Comunicaciones
   Tierra → boya

Opciones:

4G / 5G

satélite

radio largo alcance

Boya → ROV

Mediante tether:

Opciones:

Ethernet

cobre + señal

fibra óptica

10. Tether

Características deseadas:

corto

casi vertical

resistente

baja flotabilidad

mínima posibilidad de enredo

En tránsito se evita cable libre.

11. Estabilidad de la boya

La boya debe ser:

autoadrizante

resistente a oleaje fuerte

estanca

estable

Características:

centro de gravedad bajo

casco vertical tipo torpedo

quilla inferior

antenas en la parte superior

12. Sensores posibles en la boya

GPS

IMU

sensores ambientales

cámara superficial

sensores del tether

tensión

ángulo

longitud

13. Seguridad

El sistema debe contemplar:

ascenso automático del ROV

liberación de emergencia

localización independiente

watchdog

grabación redundante

14. Estrategia de desarrollo

Se propone un desarrollo en fases.

Fase 1

ROV casi stock.

Objetivo:

validar arquitectura

probar docking

probar comunicaciones

Fase 2

Mejoras:

tether energético

control automático

navegación autónoma

Fase 3

Posible rediseño del ROV optimizado para:

eficiencia

rol de tractor submarino

mayor autonomía

15. Principales conclusiones

El ROV es la parte más compleja del sistema.

Es mejor partir de un diseño probado (CPS-5).

La innovación del proyecto está en la arquitectura distribuida boya-ROV.

El modo tránsito debe minimizar resistencia.

El docking mecánico debe ser simple y pasivo.

El cable debe evitar tramos horizontales.

El control debe ser dual:

autónomo

manual desde tierra.

16. Descripción final del sistema

Sistema robótico marino compuesto por:

Boya inteligente de superficie + ROV submarino acoplable + comunicaciones con operador, capaz de operar de forma autónoma o manual para exploración submarina costera.
