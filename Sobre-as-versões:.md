# Versão 3.0
_Apenas para fins de documentação_

**Principais Mudanças:**

- Em vez de usar a função exit(0) para encerrar o programa, foi adicionado uma mensagem de saída para avisar que o benchmark foi concluído com sucesso.
- Adicionado uma barra de progresso para mostrar o andamento do benchmark
- Adicionado um botão para interromper o benchmark
- Adicionado um título para a janela principal da interface gráfica
- Adicionado um bloco try-except-finally para tratar possíveis erros de conexão com o hypervisor e para garantir que a conexão seja sempre fechada no final do programa, mesmo em caso de erros.
- Movido o código de escrita do arquivo CSV para dentro do loop de coleta de estatísticas, para que os dados sejam escritos periodicamente, a cada Intervalo de medição.
- Correção de erros

*** 

# **Versão 4.0 (Em desenvolvimento)**
** Principais Mudanças: **

**Adicionado novas métricas: **

* Espaço em Disco Alocado
* Espaço em Disco Livre
* Leituras de Disco
* Escritas de Disco

***
### Projeto

O Projeto é desenvolvido por PotateirosDEV
@wilianfialho 
@leonardo329cf 