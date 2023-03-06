#Documentação: BenchmarkVM

***

Este código é um script Python que permite medir o desempenho de máquinas virtuais (VMs) usando a biblioteca libvirt e a GUI Tkinter.

***

#Funcionamento

* O script funciona da seguinte maneira:

* Define as VMs que serão monitoradas e o tempo de medição em segundos.

* Abre uma conexão com o hypervisor libvirt e armazena as VMs em uma lista.

* Define as colunas do cabeçalho do arquivo CSV e inicializa a lista de linhas vazia.

* Cria uma janela Tkinter com uma barra de progresso e um botão "Parar Benchmark".

* Coleta as estatísticas das VMs a cada intervalo de medição especificado e armazena os resultados na lista de linhas.

* Atualiza a barra de progresso da janela Tkinter e escreve as linhas no arquivo CSV a cada intervalo de medição.

* Encerra a conexão com libvirt e fecha a janela Tkinter ao final da medição.

***

#Como usar
Para usar este código, é necessário ter o Python 3 instalado, bem como as bibliotecas libvirt e Tkinter.

O código pode ser executado a partir do terminal com o comando python nome_do_arquivo.py. Certifique-se de que o arquivo CSV de saída não esteja aberto em outro programa, pois isso pode causar erros de gravação.

Ao ser executado, o script exibirá uma janela Tkinter com a barra de progresso e o botão "Parar Benchmark". Para interromper o benchmark antes do tempo de medição especificado, basta clicar no botão.

***
#Disclaimer:
Este código pode ser útil para medir o desempenho de VMs em um ambiente de virtualização e identificar gargalos de performance. É importante ressaltar que os resultados obtidos podem variar dependendo do hardware e do sistema operacional do host e das VMs.
