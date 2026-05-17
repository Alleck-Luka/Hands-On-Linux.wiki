# AVISO
***
Apesar do código ter sido terminado e entregue nessa sexta-feita (15/05/2026), este relatório teve início no dia 16/05/2026. Isso significa que -- enquanto os relatórios das tasks 2.1, 2.2, 2.3 e 2.4 eram escritos --, estive sem acesso à protoboard do SmartLamp, que fica guardada na sala de aula.

Dito isso, para poder registrar as fotos e listar os comandos solicitados pelas tarefas do Hands-On-Linux, percebi que só havia uma única saída clara: comprar os meus próprios ESP32, jumpers, resitores, LEDs, protoboard, LDR e cabo de alimentação. 

Tendo os itens em mãos, repliquei o mesmo circuito da subequipe "Firmware e Protótipo" (1.1, 1.2, 1.3, 1.4). No entanto, por falta de recursos, utilizei o ESP32 modelo QinHeng Electronics CH340 (ao invés do ESP32 Silicon Labs CP2102, que é usado em sala) e não pude colocar um LDR na protoboard (que ainda assim pude testar, pois o pino 32 pôde detectar variações no ambiente e mostrar números aleatórios entre 0 e 50). O código utilizado para o firmware continua sendo o mesmo feito pela equipe anterior, porém com "ldrPin = 32".

Segue uma foto para garantir ao professor que, na prática, o circuito aqui feito é o mesmo montado pela subequipe "Firmware e Protótipo": 

* Cicuito construído pela subequipe "Driver Smartlamp": 
<img width="400" height="300" alt="20260517_153225" src="https://github.com/user-attachments/assets/18b7db63-4639-40c5-9608-a0392c6d035c" />

* Cicuito construído pela subequipe "Firmware e Protótipo" (veja a secão "Prototipação e Teste do LED"): 
<img width="273" height="163" alt="590775219-a5a4bd49-1663-42ed-a96c-a142f8d8cc88" src="https://github.com/user-attachments/assets/cb502603-dd0e-45bf-b8cb-bf6641f7aed9" />
