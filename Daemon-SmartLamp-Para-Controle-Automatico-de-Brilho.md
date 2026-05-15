## Relatório

* Uma explicacao curta sobre por que o daemon pode usar tanto o mock quanto o driver real.
  * porque ambos expoem a mesma interface via sysfs

* Um print do daemon rodando manualmente.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e05700f1-a2ab-4e62-a1e5-fe663cc48b49" />

* Um print alterando o LDR pelo mock.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/72ba6805-aa82-45c2-b6dc-7901b42a6f07" />

* Um print dos logs do systemd ou do servico ativo.

<img width="2050" height="1166" alt="Screenshot_20260513_194216" src="https://github.com/user-attachments/assets/2361f7ea-72c3-41b5-8a05-410fdee73379" />

* Dificuldades encontradas.
  * Tentei rodar em um pc com dois monitores e nao aparecia os /sys/class/backlight/,
  * Entender como o mock interage com o arquivo sysfy, no controle da iluminacao tanto no mock quanto no dispositivo real do sistema

* Contribuicoes de cada integrante.
  * Reginaldo Castro: criacao da funcao, testes.