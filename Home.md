# Bem-vindo ao **"Diário de Bordo" (Wiki) da Jornada-do-Desenvolvimento-2021!**

Este espaço visa corroborar com o **Concurso Cultural**; tratando-se de um repositório no qual as ideias, esboços do projeto e resultados das etapas de trabalho, referentes ao projeto **"gestão e medição de consumo de gás"**, serão anotados.

***

## 1. INFORMAÇÕES BÁSICAS

**1.1 Comparativo de recursos**

Uma das primeiras necessidades para entender as placas (EduKit Redfox e Franzinhinho-WiFi) propostas para o desenvolvimento do projeto é compará-las com soluções mais usuais no mercado, de modo a "melhorar o sentimento" e discernimento dos recursos que se dispõe. Esta é a proposta da tabela a seguir **(em elaboração)**:

<...>|Arduino UNO|Edukit Redfox|Franzininho-WiFi ([Docs](https://franzininho.github.io/docs-franzininho-site/docs) e [github](https://github.com/orgs/Franzininho/repositories))|ESP32 DevKit V1
---|:---:|:---:|:---:|:---:
Corrente|40 mA /pin|40 mA /pin|< 220 mA|220 mA
Microcontrolador|ATmega328P|ATmega328|Xtensa® Single-Core LX7|Xtensa® Dual-Core LX6
Módulo (datasheet)|Arduino UNO|Arduino Nano V3|[ESP32-S2](https://www.espressif.com/sites/default/files/documentation/esp32-s2_datasheet_en.pdf)|[ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
Arquitetura (bits)|8|8|32|32
Clock (MHz)|16|16|até 240|160-240
Bluetooth|Não|Não|Não|Clássico e BLE
WiFi (802.11b,g,n)|Não|Não|Sim|Sim
SRAM (KBytes)|2|2|320+16(RTC)|520+16(RTC)
ROM (KBytes)|1|1|128|448
Flash / [PSRAM]|32 KB|32 KB|0, 2 ou 4 MB / [0 ou 2 MB]|4, 8 ou 16 MB
Nr GPIO placa / [GPIO módulo]|22|14 (dig) e 8 (ana)|36 / [43]|25 (todos PWM) / [34]
DAC|0||2× 8-bit|2× 8-bit
ADC|6||2× 13-bit SAR, até 20 Ch|12-bit SAR, até 18 Ch
Interfaces avançadas|SPI, I2C(TWI) e UART||14× touch; 4× SPI; 1× I2S; 2× I2C; 2× UART; RMT(TX/RX); LED PWM, até 8 Ch; 1× full-speed USB OTG; 1× temp sensor; 1× DVP 8/16 camera interface (I2S); 1× LCD interface (8-bit serial RGB/8080/6800)(SPI2); 1× LCD interface (8/16/24-bit parallel)(I2S); 1× TWAI® (CAN)|10× touch; 4× SPI; 2× I2S; 2× I2C; 3× UART; 1 host (SD/eMMC/SDIO); 1 slave (SDIO/SPI); Ethernet MAC interface with dedicated DMA and IEEE 1588 support; TWAI® (CAN); IR(TX/RX); Motor PWM; LED PWM, até 16 Ch; Hall sensor
Qtde pinos na placa|||40|30 ou 36
Rcs adicionais na placa de desenvolvimento||Sigfox (HT32SX)|Led RGB|

Outra possibilidade muito interessante: [product-comparison](https://products.espressif.com/#/product-comparison)


**1.2 Pinagem da placa de desenvolvimento**

Outra informação crucial é o **pinout** (pinagem) da placa de desenvolvimento, ei-la no caso do Franzinho-WiFi:
![Pinagem](https://github.com/Mario-Camara/Jornada-do-Desenvolvimento-2021/blob/main/Pinagem_Franzininho-WiFi.jpg?raw=true)

***


## 2. PROPOSTAS DE PROJETO

**2.1 Link para lista dos projetos selecionados**
(Até 4 Set: avaliação das propostas e divulgação dos selecionados)
* [Parabéns aos contemplados!](https://www.sympla.com.br/jornada-do-desenvolvimento__1239330)

**2.2 Este projeto**
(Em elaboração: **"gestão e medição de consumo de gás"**)

Pois é ... não rolou a química para este projeto. Mas, um NÃO faz parte do jogo e vamos ter que reprojetar com um outra placa. O trabalho seguirá com a placa ESP32 DevKit V1 e - pessoal - não percam as duas oficinas online (Hands-On).

![Segunda Etapa: Hands On](https://www.embarcados.com.br/wp-content/uploads/2021/08/Site-Jornada-1200x675-2.png)

***
  

## 3. LINKS RELACIONADOS À JORNADA

- [Resumo da PRIMEIRA ETAPA com os vídeos](https://www.embarcados.com.br/jornada-do-desenvolvimento-mouser-electronics/)
- Link para a plataforma de inscrições: [SYMPLA](https://www.sympla.com.br/jornada-do-desenvolvimento__1239330)
- Concurso Cultural. Não perca de vista o [Regulamento](https://www.newtoncbraga.com.br/arquivos/regulamento.pdf). 
- [Franzininho-WiFi](https://www.embarcados.com.br/franzininho-wifi/). Ver complemento no [Github Franzininho-WiFi](https://github.com/Franzininho/Franzininho-WIFI)
- Livro Kit: [IoT SigFox com Edukit RedFox](https://www.curtocircuito.com.br/kit-livro-iot-sigfox-com-edukit-redfox.html)
- Livro: [Desenvolvendo Projetos Eletrônicos no Brasil](https://play.google.com/store/books/details/Newton_C_Braga_Desenvolvendo_Projetos_Eletr%C3%B4nicos?id=Nb86EAAAQBAJ)
- Revista: [Instituto NCB](https://www.newtoncbraga.com.br/index.php/component/finder/search.html?q=Revista+INCB+Eletr%C3%B4nica&Search=&t%5B%5D=790) (Newton C. Braga)
- [Mouser Electronics Brasil](https://br.mouser.com/)
- Ferramenta para desenho de placa (PCB layout): [KiCad](https://www.kicad.org/)
