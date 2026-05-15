## Relatório
* Uma explicacao curta sobre o papel de um daemon.
  *  Um daemon é um programa que fica rodando em segundo plano no sistema, trabalhando automaticamente sem que o usuário precise executá-lo manualmente o tempo todo. No projeto SmartLamp, o daemon é responsável por ler os valores de luminosidade do sensor (LDR) e ajustar o brilho da tela de forma automática conforme a ldr.
* Um print do daemon lendo o LDR.

<img width="926" height="142" alt="Captura de tela de 2026-05-13 16-07-46" src="https://github.com/user-attachments/assets/cb000da2-49a1-48a3-a1b2-84c6795d99b4" />

* Um print alterando o LDR pelo mock e o daemon reagindo.

<img width="850" height="630" alt="Captura de tela de 2026-05-13 16-09-04" src="https://github.com/user-attachments/assets/36988230-1c3e-4bc2-a035-66bc6803159e" />

* Dificuldades encontradas.
  * A principal dificuldade foi entender como o daemon se comunica com os arquivos sysfs do driver e como transformar os valores lidos do LDR em níveis válidos de brilho. Também houve alguns desafios na configuração e testes do daemon rodando em segundo plano.

* Contribuicoes de cada integrante.
  - Reginaldo Castro - Implementação das funcões.