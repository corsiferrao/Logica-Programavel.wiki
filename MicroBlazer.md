# Introdução
Implementar um processador na FPGA para controle dos LEDs da placa Nexys 4. Para mais informações sobre a implementação, consulte o documento :

_Using the MicroBlaze Processor to Accelerate Cost-Sensitive Embedded System Development_

## 1. Criando o projeto no Vivado

![Criando o projeto](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/inicio_projeto.gif)

## 2. Adicionando um Block Design
 Criei um projeto no Vivado da mesma maneira que foi utilizado anteriormente, não há necessidade de adicionar nenhum arquivo .vhd.
 
 Adicione o **io\_basico.xdc** da pasta : **/Logica-Progrmavel/Problemas/io\_basico.xdc**
 
![Criando o projeto](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte1.gif)

## 3. Adicionando o uC

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte2.gif)

## 4. Configurando o clock

Nessa etapa vamos configurar um PLL no dispositivo que recebe um clock do pino de 100 Mhz e gera um novo clock de 50 Mhz para uso do processador

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte3.gif)

## Adicionando agora periféricos GPIO

Vamos adicionar dois periféricos para gestão dos GPIOs, um para as chaves (in) e outro para os leds (out).

Valide o projeto para detectar possíveis erros.

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte4.gif)

### Atualize os nomes das portas de saída e entrada

Para as chaves, utilize **gpio_SW** e para os leds **gpio_SW*

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte7.gif)