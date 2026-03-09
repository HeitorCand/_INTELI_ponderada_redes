# Relatório Técnico

video explicativo: https://drive.google.com/file/d/1z6Wf-VO5fgZH5wcx1b0Uo8_ook3jSiuX/view?usp=sharing 

# 1. Introdução

A camada física é responsável pela transmissão de bits através do meio físico da rede, utilizando sinais elétricos, ópticos ou de rádio. Nesta atividade foram criados dois cenários experimentais utilizando o software Cisco Packet Tracer com o objetivo de analisar o comportamento da transmissão de dados em dois tipos de dispositivos de rede: hub e switch.

Foram analisados aspectos como:

* propagação do sinal
* comportamento do meio compartilhado
* funcionamento de PDUs
* impacto do dispositivo intermediário na comunicação

---

# 2. Cenário 1 – Rede com HUB

## 2.1 Topologia da Rede

A primeira topologia foi construída utilizando:

* 3 computadores (PC0, PC1 e PC2)
* 1 Hub
* cabos de par trançado

Endereçamento IP configurado:

| Dispositivo | Endereço IP |
| ----------- | ----------- |
| PC0         | 10.0.0.5    |
| PC1         | 10.0.0.6    |
| PC2         | 10.0.0.7    |

Máscara de rede:

```
255.0.0.0
```

Todos os dispositivos estão conectados ao hub através de cabos de par trançado.
![Topologia da Rede com HUB](imgs/image1.png)

---

## 2.2 Teste de Conectividade

Foi realizado teste de conectividade utilizando o comando **ping** entre todos os computadores:

* PC0 → PC1
* PC0 → PC2
* PC1 → PC2

Todos os testes foram bem sucedidos, indicando conectividade correta entre os dispositivos.

---

## 2.3 Simulação da Simple PDU

Foi enviada uma **Simple PDU** do **PC0 para PC2** no modo de simulação do Packet Tracer.

Durante a simulação observou-se que o quadro enviado pelo PC0 foi transmitido ao hub e posteriormente replicado para **todas as portas do dispositivo**.

Assim, tanto o **PC1 quanto o PC2 receberam o quadro inicialmente**.

![Simulação da Simple PDU no Hub](imgs/image2.png)

---

## 2.4 Perguntas

### a) Por que todos os nós recebem o quadro inicialmente dentro de um hub?

O hub funciona como um dispositivo da **camada física**. Ele não possui capacidade de interpretar endereços MAC ou analisar o conteúdo dos quadros.

Quando um sinal elétrico chega a uma porta do hub, o dispositivo simplesmente **repete esse sinal para todas as outras portas**, funcionando como um repetidor multiportas.

Dessa forma, todos os dispositivos conectados ao hub recebem o quadro transmitido, independentemente de serem o destino ou não da comunicação.

---

### b) Explique como isso se relaciona ao conceito de meio compartilhado com desempenho real na camada física.

Em uma rede com hub, todos os dispositivos compartilham o mesmo meio físico de transmissão. Isso significa que apenas um dispositivo pode transmitir dados por vez.

Esse modelo gera algumas consequências importantes:

* possibilidade de colisões de pacotes
* redução de desempenho conforme aumenta o número de dispositivos

Na prática, isso ocorre porque o sinal elétrico é propagado por todo o segmento de rede, fazendo com que todos os dispositivos recebam a transmissão.

---

# 3. Cenário 2 – Rede com SWITCH

## 3.1 Topologia da Rede

No segundo cenário, o hub foi substituído por um **switch modelo 2960**, mantendo:

* os mesmos computadores
* os mesmos endereços IP
* a mesma estrutura de conexão

Dispositivos:

* PC0
* PC1
* PC2
* Switch 2960

![Topologia da Rede com SWITCH](imgs/image3.png)

---

## 3.2 Estabilização e Teste de Conectividade

Após conectar os dispositivos ao switch, foi aguardada a estabilização das portas.

Posteriormente foram realizados testes de conectividade utilizando **ping** entre os computadores, todos com sucesso.

![Teste de Conectividade no Switch](imgs/image4.png)

---

## 3.3 Simulação da Simple PDU

Foi enviada novamente uma **Simple PDU do PC0 para PC2**.

Durante a simulação foi observado que o switch não replicou o quadro para todas as portas da mesma forma que o hub.

O switch identificou o destino da comunicação e encaminhou o quadro **apenas para a porta correspondente ao PC2**.

![Simulação da Simple PDU no Switch](imgs/image5.png)

---

## 3.4 Perguntas

### a) Compare o fluxo do sinal elétrico no switch versus hub.

No hub, o sinal elétrico recebido é simplesmente amplificado e retransmitido para todas as portas. O hub não analisa qualquer informação do quadro.

Já o switch opera na **camada de enlace de dados** e possui uma tabela de endereços MAC. Ao receber um quadro, o switch verifica o endereço MAC de destino e encaminha o quadro apenas para a porta associada ao dispositivo de destino.

Assim, o fluxo de transmissão no switch é **direcionado**, enquanto no hub é **difundido**.

---

### b) Por que agora a PDU não é propagada para todos os nós da mesma forma?

Isso ocorre porque o switch utiliza uma **tabela de endereços MAC (MAC Address Table)**.

Quando um dispositivo envia dados, o switch aprende automaticamente qual endereço MAC está associado a cada porta. Dessa forma, ao receber um quadro destinado a um dispositivo específico, o switch encaminha o tráfego apenas para a porta correta.

Isso evita que todos os dispositivos recebam o quadro desnecessariamente.

---

### c) O switch elimina o meio físico compartilhado? Justifique tecnicamente.

O switch reduz significativamente o compartilhamento do meio físico, pois cada porta do switch representa um **domínio de colisão independente**.

Diferentemente do hub, onde todos os dispositivos compartilham o mesmo domínio de colisão, no switch cada comunicação ocorre de forma isolada entre as portas.

No entanto, o meio físico ainda é compartilhado dentro de cada link específico entre dispositivo e switch. Portanto, o switch **não elimina completamente o meio físico**, mas segmenta a rede de forma a melhorar o desempenho e reduzir colisões.

---

# 4. Comparação Entre os Cenários

| Característica      | Hub                  | Switch                      |
| ------------------- | -------------------- | --------------------------- |
| Camada OSI          | Camada Física        | Camada de Enlace            |
| Propagação do sinal | Para todas as portas | Apenas para a porta destino |
| Meio compartilhado  | Total                | Segmentado                  |
| Colisões            | Frequentes           | Reduzidas                   |
| Desempenho          | Baixo                | Maior                       |

---

# 5. Conclusão

Através da simulação realizada no Cisco Packet Tracer foi possível observar claramente as diferenças entre redes que utilizam hubs e switches.

O hub atua apenas como um repetidor de sinais elétricos, propagando os dados para todos os dispositivos conectados, o que caracteriza um meio compartilhado e aumenta a possibilidade de colisões.

Já o switch utiliza informações de endereços MAC para encaminhar os quadros de forma direcionada, melhorando a eficiência da rede e reduzindo o tráfego desnecessário.

Essas diferenças demonstram por que os switches substituíram os hubs nas redes modernas, proporcionando maior desempenho, escalabilidade e eficiência na comunicação.
