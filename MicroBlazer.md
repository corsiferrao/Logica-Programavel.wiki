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

## 5. Adicionando agora periféricos GPIO

Vamos adicionar dois periféricos para gestão dos GPIOs, um para as chaves (in) e outro para os leds (out).

Valide o projeto para detectar possíveis erros.

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte4.gif)

### 5. b.  Atualize os nomes das portas de saída e entrada

Para as chaves, utilize **gpio_SW** e para os leds **gpio_SW*

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte7.gif)

## 6. Vamos configurar o uC

Explore as possíveis configurações

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte6.gif)

## 7. Gerando os arquivos necessários para o Vivado

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte9.gif)

## 8. Criando um toplevel que vai mapear os pinos da fpga com o projeto do microblazer

Após essa etapa, compile o projeto e gere o bitsteam !

```vhdl

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Uncomment the following library declaration if using
-- arithmetic functions with Signed or Unsigned values
--use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx leaf cells in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity toplevel is
  Port ( 
            clk         : in std_logic;  -- clock 100 Mhz (pino)
            btnCpuReset : in std_logic;  -- rst em 0 (pino)
            
            sw  : in  std_logic_vector(15 downto 0); -- chaves (pinos)
            led : out std_logic_vector(15 downto 0)  -- LEDs   (pinos)
  );
end toplevel;

architecture Behavioral of toplevel is

-- declarando componente do microprocessador
component uc_GPIO_wrapper is
  port (
     clk_in1 : in STD_LOGIC;
     gpio_led_tri_o : out STD_LOGIC_VECTOR ( 15 downto 0 );
     gpio_sw_tri_i : in STD_LOGIC_VECTOR ( 15 downto 0 );
     reset : in STD_LOGIC;
     reset_rtl : in STD_LOGIC
  );
end component;

signal rst_interno : std_logic := '0';

begin

-- Rst interno é borda de subida, rst externo é borda de descida!
rst_interno <= not btnCpuReset;

u1 : uc_GPIO_wrapper 
    port map(
        clk_in1          => clk,
        gpio_led_tri_o   => led,
        gpio_sw_tri_i    => sw,
        reset_rtl        => rst_interno,
        reset            => rst_interno    
    );

end Behavioral;

```

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte14.gif)

## 9. Programe a FPGA

Grave o projeto na FPGA !

## 10. Gerando os arquivos necessários para o SW

![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte10.gif)

## 11. Abrindo o SDk
![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte11.gif)

## 12. Criando um projeto no SDK
![Adicionando o uC](https://github.com/corsiferrao/Logica-Programavel/blob/master/Aulas/Slides/MicroBlazer/parte12.gif)