# Pines GPIO de Raspberry Pi 4

En muchos sentidos, la  Raspberry Pi 4 mejora las características establecidas por los modelos Pi anteriores. La computadora de placa única no solo admite más RAM, una velocidad de procesador más rápida y periféricos expandidos, sino que los pines GPIO conservan sus funciones estándar establecidas por modelos anteriores junto con funciones adicionales para los pines existentes. Echemos un vistazo a lo que hacen los 40 pines estándar en Pis, luego veremos cada una de estas funciones en detalle. 

<p align="center">
    <img  src="https://maker.pro/storage/g9KLAxU/g9KLAxUiJb9e4Zp1xcxrMhbCDyc3QWPdSunYAoew.png" alt="Pines GPIO">
</p>
<p align="center">La lista de pines de Raspberry Pi 4 y siguientes. Imagen cortesía de pinout.xyz.</p>

## Entrada / salida de uso general

La entrada / salida de uso general es lo que GPIO representa y describe perfectamente el trabajo de los pines en Raspberry Pis. Son muy similares a los puertos de clavija de Arduino, ya que se pueden configurar para leer entradas o escribir salidas. Estos pines permiten que su Pi interactúe con diferentes componentes como botones, potenciómetros y zumbadores.

Hay dos esquemas de nombres con los que debe familiarizarse: WiringPi y numeración Broadcom. Este último es el nombre oficial de cada pin, que se muestra en verde para los pines en la imagen de arriba. WiringPi, la biblioteca de interfaz GPIO que probablemente utilizará, tiene internamente su propio sistema de numeración independiente del hardware. Recuerde verificar en qué pin está escribiendo realmente al programar su Pi.

## Pines de alimentación y tierra

Los pines de alimentación y tierra se utilizan para alimentar circuitos externos. Todas las Raspberry Pis con los 40 pines GPIO estándar tendrán dos pines de 5V y dos pines de 3.3V, siempre en el mismo lugar.

Junto con los pines de 5V y 3.3V, están disponibles 8 pines de tierra. Los pines de alimentación y tierra son los que permiten que su Raspberry Pi alimente componentes como LED y motores en su proyecto. Sin embargo, recuerde que siempre se debe instalar el HAT o los circuitos externos adecuados antes de intentar alimentar cualquier cosa a través de estos pines. Alimentar algo con demasiado consumo de corriente o picos de voltaje significativos, como un motor sin el controlador de motor adecuado, dañará los pines y podría inutilizarlos.

## Funciones alternativas

Si bien muchos proyectos pueden llevarse bien con los pines de entrada y alimentación, a veces se requieren diferentes habilidades de un Pi. Afortunadamente, algunos pines GPIO funcionan como interfaces I2C, SPI y UART. El Pi 4 ha ampliado la capacidad de muchos pines al admitir estas interfaces en más de ellos que el Raspberry Pi 3b + anterior. A continuación se muestra una breve descripción de cada uno.

## I2C

I2C, o el protocolo de circuito integrado, permite que su Raspberry Pi controle múltiples sensores y componentes, conocidos como esclavos. La comunicación se realiza a través de SDA (pin de datos) y SCL (pin de velocidad de reloj). Cada dispositivo esclavo se crea con una dirección única para permitir una comunicación rápida con muchos dispositivos. Los pines ID_EEPROM también son I2C, pero se utilizan para comunicarse con HAT, no componentes esclavos.

## SPI

SPI, o Serial Peripheral Interface, también se usa para controlar componentes con una relación maestro-esclavo, aunque no es tan compacto. Requiere pines de reloj (SCLK), Master Out Slave In y Master In Slave out para funcionar. Los pines hacen lo que sus nombres implican, con SCLK regulando la velocidad de datos, MOSI solía enviar órdenes desde el Pi a los dispositivos conectados y MISO haciendo lo contrario.

## UART

Si ha jugado con Arduino antes, es posible que haya oído hablar de UART o Serial antes. El Receptor / Transmisor Asíncrono Universal se utiliza para conectar Arduinos a las computadoras que los programan y también para la comunicación entre otros dispositivos con los pines de recepción y transmisión. Estos pines se pueden usar para controlar su Pi a través de otra computadora si la consola serial está habilitada en raspi-config o para controlar un Arduino directamente si no puede usar un cable USB para su proyecto.

## PWM

Junto con estas funciones, todos los pines son capaces de software PWM, mientras que GPIO12, GPIO13, GPIO18, GPIO19 son capaces de modulación de ancho de pulso por hardware.

Lista oficial de RPi de 40 pines

Si bien el pinout estándar para todas las Raspberry Pis de 40 pines se ha mantenido igual, puede encontrar una lista actualizada de funciones de pin para Raspberry Pi 4 en el [oficial](https://github.com/RPi-Distro/raspi-gpio/commit/80fa7d04eafb3ea34fc6f2d32de5f1873b5fb369)  de raspi-gpio .

