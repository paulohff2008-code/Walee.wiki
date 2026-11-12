# Montagem do sensor ultrassônico

O sensor ultrassônico HC-SR04 funciona de forma muito parecida com o sistema de orientação dos morcegos, usando ondas sonoras para medir a distância até um objeto sem precisar tocar nele.
<img width="480" height="212" alt="Robo Walee" src="https://github.com/user-attachments/assets/80afc837-9b89-4c0f-89a6-65b45c2b891b" />

## Como o processo acontece?

O sensor possui dois "olhos" na frente. Um deles funciona como um alto-falante, e o outro funciona como um microfone. Quando o seu Arduino (ou outro microcontrolador) manda um sinal rápido para o pino Trig (Trigger, que significa gatilho), o "alto-falante" emite um pulso sonoro de alta frequência. Esse som é ultrassônico, o que significa que é agudo demais para o ouvido humano escutar.

Esse pulso sonoro viaja pelo ar em linha reta. Quando ele encontra um obstáculo pela frente, como uma parede ou a sua mão, o som bate nesse objeto e volta na direção do sensor, formando um eco.

Assim que o pulso sonoro é enviado, o pino Echo fica em alerta. Ele permanece ativado esperando o som voltar. No exato momento em que o "microfone" do sensor capta o eco, o pino Echo desliga e informa ao seu código quanto tempo durou toda essa viagem.

