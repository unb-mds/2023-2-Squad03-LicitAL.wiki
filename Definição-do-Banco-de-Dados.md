## Estrutura Temporária do Banco de Dados
Nossa aplicação usará o PostgreSQL para armazenar metadados sobre os diários oficiais, bem como os próprios arquivos PDF e TXT. Abaixo está a estrutura do banco de dados:

### Tabela diarios_oficiais
 - 'id' (Chave primária): Identificador para cada dado da tabela.
 - 'municipio': Nome do município associado ao diário oficial.
 - 'valor':  Armazena algum valor encontrado do diário oficial.
 - 'termo': Armazena o titulo do trecho de onde o valor foi encontrado.

## Fluxo de Dados
1. O bot Python realiza o web scraping do site http://www.diariomunicipal.com.br/ama/ para obter os diários oficiais em formato PDF.
2. Os dados do diário oficial são inseridos na tabela diarios_oficiais do PostgreSQL. Os PDFs são armazenados na coluna arquivo_pdf.
3. Os PDFs são convertidos em arquivos de texto (TXT) e os dados são armazenados na coluna arquivo_txt.
4. Os arquivos TXT são separados em arquivos individuais para cada município com base no nome do município.
5. Os metadados (nome do município, data etc.) são associados a cada arquivo TXT correspondente na tabela diarios_oficiais.

## Manipulação do Banco de Dados Temporária
- O diretório que contém o notebook compartilhado que faz a manipulação dos arquivos está nesse [repositório](https://github.com/unb-mds/2023-2-Squad03/blob/main/BOTS/database.ipynb).

