## 1. Informações

Este repositório reúne os códigos e automações desenvolvidos durante meu estágio no **Tribunal de Justiça do Estado do Ceará (TJCE)**, realizado na área de **Contabilidade/Financeiro**, com atuação junto à **Gerência de Patrimônio**.

Os projetos foram desenvolvidos com o objetivo de automatizar atividades relacionadas à gestão, conferência, tratamento e análise de dados patrimoniais, buscando reduzir o tempo de execução das atividades, minimizar processos manuais e possibilitar o processamento de grandes volumes de informações.

Entre as principais soluções desenvolvidas, destacam-se:

* **Relatórios de demonstrativos financeiros:** desenvolvimento de rotinas para geração e tratamento de relatórios financeiros a partir da base de dados contendo os bens do TJCE. Devido ao grande volume de registros, o processamento direto em Excel apresentava limitações de desempenho e, em determinadas situações, impossibilidade de processamento. A automação permitiu realizar o tratamento desses dados de forma mais eficiente, especialmente em situações em que o sistema interno apresentava limitações ou falhas.

* **Automação da conferência de inventário:** desenvolvimento de uma automação para realizar a conferência dos bens patrimoniais nas comarcas. Um processo que anteriormente poderia demandar horas ou dias para cada comarca passou a ser executado em poucos minutos, além de possibilitar a execução de múltiplas conferências simultaneamente.

* **Coleta de informações dos imóveis:** desenvolvimento de rotinas para coleta automatizada dos endereços dos imóveis do TJCE, bem como dos respectivos setores e locais (subsetores). Essas informações são necessárias para o processo de transferência e organização dos dados patrimoniais para um novo sistema que será utilizado pela Gerência de Patrimônio.

* **Conversão de planilhas em PDF para Excel:** desenvolvimento de uma ferramenta para converter dados presentes em planilhas disponibilizadas em formato PDF para arquivos Excel, facilitando o tratamento, organização e utilização posterior dessas informações.

De forma geral, os códigos deste repositório foram desenvolvidos para **automatizar processos operacionais, tratar grandes volumes de dados e aumentar a eficiência das atividades relacionadas à gestão patrimonial**, utilizando principalmente Python, Selenium, Pandas e ferramentas de automação.

### **Observação sobre o desenvolvimento:**

Os códigos foram desenvolvidos, em grande parte, para atender **demandas específicas e necessidades urgentes** durante o período do estágio. Dessa forma, houve priorização da funcionalidade e da entrega das soluções dentro dos prazos necessários para atender às demandas da Gerência de Patrimônio.

Por esse motivo, alguns dos códigos podem apresentar **oportunidades de melhoria, otimização e expansão**, especialmente em aspectos relacionados à estrutura do código, tratamento de exceções, desempenho, reutilização de componentes e ampliação do nível de automação. O repositório representa, portanto, as soluções desenvolvidas para as necessidades existentes naquele período, estando sujeito a futuras melhorias e aperfeiçoamentos.


## 2. Arquivos

### 2.1 Automações com PyAutoGUI

#### `Coleta_Relatório_de_Bens_Por_Imóvel.ipynb`

Realiza o download automatizado dos relatórios de bens de todos os imóveis do TJCE. Os relatórios obtidos são utilizados como base para identificar os setores, códigos dos setores e locais existentes em cada comarca.

#### `Coleta_do_código_do_local.ipynb`

Realiza a coleta automatizada dos códigos dos locais, informação que não está disponível nos relatórios de bens por imóvel.

#### `Coleta_de_Endereço.ipynb`

Realiza a coleta automatizada dos endereços completos dos imóveis do TJCE.


### 2.2 Automações com Selenium

#### `Automação_da_conferencia_do_relatorio_financeiro.ipynb`

Realiza a conferência automatizada do inventário diretamente no sistema. Ao final do processo, gera um arquivo Excel que permite identificar inconsistências e realizar os ajustes necessários antes da inclusão do inventário no sistema.

#### `download_balancete_siafe.ipynb`

Realiza o download automatizado dos balancetes do SIAFE relacionados às informações de interesse da Gerência de Patrimônio.


### 2.3 Relatórios

#### `Código_Setor_e_Local_Nos_Relatório_de_Bens_Por_Imóvel.ipynb`

Consolida as informações dos relatórios de bens por imóvel e gera um relatório contendo os imóveis, setores, códigos dos setores e locais do TJCE.

#### `Relatórios_Demonstrativo_e_Depreciação.ipynb`

Realiza o processamento dos dados patrimoniais e gera os relatórios de demonstrativo financeiro e de depreciação.


### 2.4 Tratar PDF

#### `Pesquisa_de_Termos_em_PDF.ipynb`

Realiza a pesquisa de termos em arquivos PDF, retornando as páginas em que os termos são encontrados e o respectivo contexto para facilitar a localização das informações.

#### `Transformar_PDF_em_Excel.ipynb`

Realiza a extração e conversão de tabelas presentes em arquivos PDF para arquivos Excel, facilitando o tratamento e a utilização dos dados.



## 3. Links