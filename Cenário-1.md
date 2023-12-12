### Requisitos
* 3 sub-redes sendo:
  * Rede 1: 10 computadores e IP classe A
  * Rede 2: 10 computadores e IP classe B
  * Rede 3: 5 computadores e IP classe C
* A rede deve ser interligada com 2 HUB's e 3 Switch's
* Ser funcional e rápida

### Equipamentos necessários
* 25 computadores
* 2 HUB's
* 3 Switch's
* 1 Router
* 28 Cabos Ethernet
* 2 Cabos trançados

### Configuração das máquinas
* Sistema operacional Windows
* Para a rede 1:
  * 10 PC's com IP de classe A: 10.0.0.2 ao 10.0.0.11
  * Gateway padrão: 10.0.0.254
* Para a rede 2:
  * 10 PC's com IP de classe B: 172.16.0.2 ao 172.16.0.11
  * Gateway padrão: 172.16.0.254
* Para a rede 3:
  * 5 PC's com IP de classe C: 192.168.1.2 ao 192.168.1.6
  * Gateway padrão: 192.168.1.254


### Montagem
| Rede 1 | Rede 2 | Rede 3 |
|---|---|---|
| <img width="280" alt="Rede 1" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/d104a828-3f25-4859-81b3-cfc40c828207"> | <img width="280" alt="Rede 2" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/f9f10acb-980f-43ae-8747-280d6471bd09"> | <img width="270" alt="Rede 3" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/3f08271d-3631-44db-9b6f-99799f4d4d34"> | 

### Testes
| Rede 1>Rede 1 | Rede 1>Rede 2 | Rede 1>Rede 3 |
|---|---|---|
| <img width="280" alt="Rede 1" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/2b5a772a-62cf-4c03-876c-a95d54ad1a0b"> | <img width="280" alt="Rede 2" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/dc08d659-bea5-4268-a083-ed5370a9c300"> | <img width="270" alt="Rede 3>Rede 3" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/0ee90cff-2cda-48f2-99d7-1fcc1c8f079b"> |

| Rede 2>Rede 2 | Rede 3>Rede 3 |
|---|---|
| <img width="280" alt="Rede 2" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/a035bd9a-a203-4ac7-aab8-4b9e89dfdd7d"> | <img width="270" alt="Rede 3>Rede 3" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/11c7d3e5-dec8-4b68-bab9-d6c11f2ef514"> | 


### Topologia completa

<img width="380" alt="Topologia completa" src="https://github.com/mylennabra/packet-tracer-simulation/assets/74362841/ffdde859-ee2c-47b1-82bf-5a6d339d4ccb">

<a href="https://github.com/mylennabra/packet-tracer-simulation/blob/main/redeehnos.pkt">Acesse aqui o arquivo!<a>