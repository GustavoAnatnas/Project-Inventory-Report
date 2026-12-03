# Inventory Report

Gerador de relatórios de estoque em Python: lê dados de produtos em CSV, JSON ou XML e gera um relatório simples ou completo com as datas mais relevantes e a quantidade de produtos por empresa.

## Contexto

Projeto acadêmico desenvolvido no curso de **Desenvolvimento Web Full Stack da Trybe** (fevereiro de 2023).

A Trybe forneceu a classe `Product`, o relatório colorido (`colored_report.py`), a fábrica de produtos usada nos testes, os arquivos de dados de exemplo e a configuração de Docker e lint. Minha parte foi implementar os importadores, os relatórios simples e completo, a classe `Inventory` e parte dos testes. O objetivo era praticar:

- programação orientada a objetos: herança, classes abstratas e métodos de classe;
- leitura de formatos de dados diferentes (CSV, JSON e XML) com um formato de saída único;
- testes automatizados com pytest.

### O que foi desenvolvido por mim

| Arquivo | O que faz |
| --- | --- |
| `inventory_report/importer/importer.py` | Classe abstrata que define o contrato `import_data` |
| `inventory_report/importer/csv_importer.py`, `json_importer.py`, `xml_importer.py` | Um importador por formato, todos devolvendo uma lista de dicionários |
| `inventory_report/inventory/inventory.py` | Escolhe o importador pela extensão do arquivo e gera o relatório pedido |
| `inventory_report/reports/simple_report.py` | Relatório simples |
| `inventory_report/reports/complete_report.py` | Relatório completo, que reaproveita o simples |
| `tests/product/test_product.py` | Teste da criação de um `Product` |
| `tests/product_report/test_product_report.py` | Teste da descrição textual de um `Product` |

Os requisitos do iterador (`inventory_iterator.py`), da refatoração (`inventory_refactor.py`), do teste do relatório colorido e da linha de comando (`main.py`) **não foram implementados**: esses arquivos continuam vazios.

## Principais funcionalidades

- **Importação de CSV, JSON e XML** em classes separadas que seguem a mesma interface. O XML é lido com `xmltodict`. Os três formatos geram o mesmo relatório para os mesmos dados.
- **Validação de extensão**: cada importador lança `ValueError` se receber um arquivo de outro formato.
- **Relatório simples**: data de fabricação mais antiga, data de validade mais próxima e empresa com mais produtos.
- **Relatório completo**: o relatório simples mais a quantidade de produtos em estoque por empresa.
- **Relatório colorido** (fornecido pela Trybe): aplica cores ANSI a qualquer um dos relatórios, no padrão *decorator*.

Exemplo de relatório completo gerado a partir de `inventory_report/data/inventory.json`:

```
Data de fabricação mais antiga: 2020-09-06
Data de validade mais próxima: 2023-09-17
Empresa com mais produtos: Target Corporation

Produtos estocados por empresa:
- Target Corporation: 4
- Galena Biopharma: 2
- Cantrell Drug Company: 2
- Moore Medical LLC: 1
- REMEDYREPACK: 1
```

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Também usa `csv`, `json` e `abc` da biblioteca padrão, `xmltodict` para XML, `factory-boy` e `Faker` nos testes, e Flake8 e Black para lint e formatação.

## Estrutura do projeto

```
.
├── inventory_report/
│   ├── data/                   # inventory.csv, inventory.json, inventory.xml
│   ├── importer/               # importadores por formato (desenvolvido por mim)
│   ├── inventory/
│   │   ├── inventory.py        # ponto de entrada da geração do relatório (desenvolvido por mim)
│   │   └── product.py          # classe Product (fornecida pela Trybe)
│   ├── reports/
│   │   ├── simple_report.py    # (desenvolvido por mim)
│   │   ├── complete_report.py  # (desenvolvido por mim)
│   │   └── colored_report.py   # (fornecido pela Trybe)
│   └── main.py                 # linha de comando (não implementada)
├── tests/
├── Dockerfile
├── docker-compose.yml
└── dev-requirements.txt
```

## Como rodar localmente

```bash
git clone https://github.com/GustavoAnatnas/Project-Inventory-Report.git
cd Project-Inventory-Report

python -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -r dev-requirements.txt
```

A linha de comando `inventory_report` não foi implementada. Para gerar um relatório, use o Python na raiz do projeto:

```python
from inventory_report.inventory.inventory import Inventory

print(Inventory.import_data("inventory_report/data/inventory.csv", "simples"))
print(Inventory.import_data("inventory_report/data/inventory.xml", "completo"))
```

O segundo parâmetro aceita `"simples"`. Qualquer outro valor gera o relatório completo.

Também há um `Dockerfile` (Python 3.9) e um `docker-compose.yml`, mas não testei essa opção.

## Como rodar os testes

```bash
python -m pytest
```

Os três testes passam. Testei no Python 3.12 em dezembro de 2026, e a instalação e o código funcionaram sem ajustes.

- `test_product.py` e `test_product_report.py` verificam a classe `Product`.
- `test_report_decorator.py` ainda está vazio (contém só `pass`).

Os importadores e os relatórios não têm testes neste repositório. Conferi que eles funcionam executando os exemplos acima.

## O que aprendi

- **Dados em vários formatos, uma saída só**: normalizar CSV, JSON e XML para a mesma estrutura (lista de dicionários) para que o resto do código não dependa da origem.
- **Orientação a objetos aplicada**: uma classe abstrata define o contrato dos importadores, e o relatório completo reaproveita o simples em vez de repetir a lógica.
- **Agregações simples sobre os dados**: menor data, item mais frequente e contagem por grupo, sem bibliotecas externas.
- **Testes com pytest**: testes unitários para a classe `Product`, com dados fixos e comparação exata do texto gerado.
