![](https://user-images.githubusercontent.com/4766326/219923377-574378a5-6a3d-4064-9616-1fbdf0c3ce4d.png)
# BenchmarkVM

O projeto BenchmarkVM consiste em um script em Python que monitora e coleta estatísticas de desempenho de máquinas virtuais (VMs) em um ambiente QEMU/KVM. As estatísticas são coletadas a partir do hypervisor e registradas em um arquivo CSV.

***

# Objetivo
O objetivo do BenchmarkVM é fornecer informações precisas sobre o desempenho das VMs para ajudar os administradores a identificar gargalos, ajustar a alocação de recursos e melhorar o desempenho do sistema como um todo.

***

# Funcionamento
> O script do BenchmarkVM coleta estatísticas de desempenho de VMs específicas e as registra em um arquivo CSV. O usuário pode especificar as VMs que deseja monitorar, o tempo de medição e o intervalo de medição. As estatísticas coletadas incluem o tempo total de CPU usado pela VM, o tempo total do sistema usado pela VM, o tempo total de usuário usado pela VM, a quantidade de memória alocada, a quantidade de memória não utilizada, a quantidade de memória disponível, a quantidade de memória usável e a quantidade de caches de disco usados.

O script utiliza a biblioteca libvirt para se conectar ao hypervisor QEMU/KVM. O resultado da coleta das estatísticas é registrado em um arquivo CSV com cabeçalho contendo os nomes das colunas e linhas contendo os valores das estatísticas.


***

# Instalação
- Para utilizar o BenchmarkVM, é necessário instalar o Python e as bibliotecas necessárias:

`bash`
`Copy code`
`sudo apt install python3`
`sudo apt install python3-pip`
`pip3 install libvirt-python`

- Utilização
Para utilizar o BenchmarkVM, execute o seguinte comando na linha de comando:

`bash`
`Copy code`
`python3 benchmark.py`

Isso iniciará o script e abrirá uma janela Tkinter com uma barra de progresso que mostra o progresso da coleta das estatísticas. O benchmark será executado pelo tempo especificado pelo usuário, e os resultados serão gravados em um arquivo CSV chamado benchmark.csv.