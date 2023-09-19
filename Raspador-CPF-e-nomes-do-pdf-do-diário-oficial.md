### Regex
A biblioteca regex em Python é uma poderosa ferramenta para manipulação de expressões regulares. Ela oferece funcionalidades avançadas além das disponíveis na biblioteca padrão re. A regex suporta uma ampla gama de funcionalidades, incluindo correspondência avançada, busca, substituição e divisão de texto com base em padrões definidos por expressões regulares.
## Achando CPF com regex:
` padrao_cpf = r'\b\d{3}\.\d{3}\.\d{3}-\d{2}\b'`
## Achando nome com regex:
`pattern = re.compile(r'\b[A-Z][a-z]*\s[A-Z][a-z]*\b')`
## Em seguida:
A partir disso usamos a biblioteca PyMuPDF para abrir o pdf e transformar o texto do mesmo em uma string para em seguida aplicar a biblioteca regex e realizar as buscas necessárias.
