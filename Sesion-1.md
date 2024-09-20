# Motores y encoders:
## ¿Cómo se puede minimizar el ruido eléctrico generado por los motores DC para evitar interferencias en las señales de los encoders incrementales?

Se pueden usar condensadores cerámicos (0.1 µF) en paralelo con los terminales del motor para reducir el ruido, y apantallar los cables de los encoders.

# Encoders:
## ¿Qué método recomiendas para el filtrado de señales de los encoders incrementales al leer altas velocidades de rotación, y cómo podrías implementarlo en Arduino MEGA?

Implementa un filtro de software (debouncing) o usa resistencias pull-up en las líneas de los encoders, además de procesar las señales usando interrupciones.

# Arduino MEGA:
## ¿Cómo se gestionan las interrupciones simultáneas de los encoders incrementales en un Arduino MEGA sin afectar el rendimiento general del sistema?

Usa pines de interrupción separados para cada encoder y optimiza el código para que las rutinas de interrupción sean lo más cortas posible

# Sensor de ultrasonidos:
## ¿Cómo se puede optimizar la colocación del sensor de ultrasonidos para evitar falsos positivos causados por las ruedas en movimiento o vibraciones mecánicas?

# Sensor óptico de distancia:
## ¿Cómo afecta la variabilidad de la reflectividad del material del entorno a la precisión del sensor óptico de distancia y cómo compensar estos errores en el software?

# Gestión de potencia:
## ¿Qué tipo de diodos de protección y condensadores de desacople serían los más adecuados para proteger los circuitos del Arduino MEGA y otros componentes frente a picos de tensión y fluctuaciones de la batería?
## ¿Son suficientes los “H-Bridge” comerciales utilizados ? 

# Cableado de motores:
## ¿Cuál es la mejor manera de enrutar los cables de alimentación y control de los motores para evitar inducción electromagnética y mantener una señal estable para los sensores?

# LED RGB de estado:
## ¿Cómo gestionarías el control del LED RGB para asegurarte de que no interfiera en las señales PWM utilizadas para el control de los motores DC?