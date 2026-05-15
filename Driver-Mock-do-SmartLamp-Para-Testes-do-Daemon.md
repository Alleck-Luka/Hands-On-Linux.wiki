## Relatório

* Uma explicacao curta sobre por que o mock ajuda no desenvolvimento paralelo.
> O driver mock permite que o daemon sejam desenvolvidos e testados sem depender do hardware real do SmartLamp. Com isso, a equipe pode trabalhar em paralelo, simulando leituras e escritas pelo sysfs, acelerando o desenvolvimento, os testes e a depuração do software.

* Um print escrevendo um valor em /sys/kernel/smartlamp/ldr.
<img width="914" height="66" alt="Captura de tela de 2026-05-12 13-03-35" src="https://github.com/user-attachments/assets/71a92256-5c0f-4fc1-bcd0-7930cbe9fa86" />

* Um print lendo o mesmo valor de /sys/kernel/smartlamp/ldr.
<img width="775" height="69" alt="Captura de tela de 2026-05-12 13-01-59" src="https://github.com/user-attachments/assets/d3272ce5-ea26-41ea-9f40-9fdba32ad343" />

* Dificuldades encontradas.
>   Entender como o sysfs chama automaticamente as funções de leitura (attr_show) e escrita (attr_store).<br>
    Identificar corretamente qual arquivo estava sendo acessado usando attr->attr.name. <br>
    Corrigir erros de compilação causados por pequenos erros de sintaxe e digitação no módulo do kernel.<br>
    Trabalhar com permissões e carregamento do módulo usando insmod e rmmod.

* Contribuicoes de cada integrante.

  Reginaldo Castro: Desenvolvimento do esqueleto do módulo de Kernel, Implementação das funções de callback (show/store), testes e documentação
