# Bem-vindo ao **"Diário de Bordo" (Wiki) da Jornada-do-Desenvolvimento-2021!**

Projeto: gestão e medição de consumo de gás

Etapa_A.0: estrutura dos dados (payload) a ser armazenado e transmitido 

***

## 1. INTRODUÇÃO

Esta etapa ter sido elegida o marco zero não é por acaso, pois representa a definição da estrutura da carga útil (payload) que servirá de suporte para coleta/armazenagem de dados de todas as demais etapas.

Para tanto, adotaremos as seguintes premissas:
* otimizar a eficiência do payload (tão "enxutas" quanto práticas), transmitindo apenas dados relevantes (sem ALIAS, bytes extras ou marcações), abrindo mão de ferramentas formatadoras: [ArduinoJSON](https://arduinojson.org/) ou [CayenneLPP](https://developers.mydevices.com/cayenne/docs/lora/#lora);
* se preocupar unicamente com uplinks (dados que trafegam do end-devices para a rede TTN);
* explorar as mais diversas possibilidades de formatos de dados (words, bytes e bits); e
* ter ciência do patamar máximo de 51 bytes por transmissão. 

Outra consideração, ao ser enviada uma mensagem LoRaWAN, além do payload segue junto o número da porta. Esta informação (variável), a qual será denominada **events**, terá por finalidade informar a origem do evento que gerou a mensagem: 

`var events = {1: "interval", 2: "PIR", 3: "button", 4: "sensorGás"};`


## 2. RECURSOS NECESSÁRIOS

## 3. DESENVOLVIMENTO

### 3.1 Esquemático

### 3.2 Código

```
typedef struct __attribute__((__packet__)){
  byte b0:1; //RFU - reservado para uso futuro
  byte b1:1; //RFU
  byte b2:1; //RFU
  byte b3:1; //RFU
  byte b4:1; //RFU
  byte b5:1; //RFU
  byte b6:1; // sensor de presença (PIR)
  byte b7:1; // alerta de gás
  byte sensor[3]; //(0) RFU; (1) RFU; e (2) sensorGas
  unsigned int medidor1; //4 bytes
  unsigned int medidor2;
  unsigned int medidor3;
  unsigned int medidor4;
  unsigned int reserva; //RFU
}TxDadosLoRa_t;
```

### 3.3 Compilação

### 3.4 Resultados

## 4. CONCLUSÃO

## 5. REFERÊNCIAS CONSULTADAS

* [Payload Formatters - The Things Stack for LoRaWAN](https://www.thethingsindustries.com/docs/integrations/payload-formatters/)
