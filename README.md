# RGB_control

Driver MOSFET dual MIC4425YN 3A, encapsulado 8-DIP.

Características:

Voltaje de funcionamiento: 4.5V ~ 18V
Corriente pico de salida: 3A
Temperatura de operación: - 65°C ~ 150°C
Temperatura de almacenamiento: - 55°C ~ 150°C
Encapsulado: DIP-8

Un detalle importante: el MIC4425 tiene salidas inversoras. Hay que considerar esa inversión al diseñar el PWM.

             ESP32
          PWM_R  PWM_G
            │     │
            ▼     ▼
         ┌───────────┐
         │ MIC4425YN │
         │           │
         │ OUTA OUTB │
         └──┬─────┬──┘
            │     │
           10Ω   10Ω
            │     │
           GATE  GATE
            │     │
          MOSFET MOSFET
            │     │
           LED R LED G

El ESP32 entrega PWM al MIC4425YN.

El MIC4425YN alimentado, por ejemplo, con 10–12 V, entrega una señal de compuerta de mayor tensión.

El IRFZ44N puede trabajar correctamente con esa excitación.

Lista de componentes 

2 × MIC4425YN (R G B). o TC4427.

3 × IRFZ44N. o IRF740.

3 × resistencias de compuerta de 10–22 Ω.

3 × resistencias de 10 kΩ entre Gate y Source.

1 x LED RGB 10 W
