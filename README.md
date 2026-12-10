# Data Pipeline | Python & OOP

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Estudo de construção de pipelines de dados em Python, com objetivo de evoluir para uma implementação modular e orientada a objetos.

## Cenário

O projeto utiliza dois arquivos de entrada em formatos distintos (JSON e CSV) para explorar a ingestão e a futura integração de fontes heterogêneas.

## Estrutura atual

| Caminho | Descrição |
| --- | --- |
| [data_raw/](data_raw/) | Dados de entrada em JSON e CSV |
| [notebooks/](notebooks/) | Notebook inicial de leitura e exploração do JSON |

## Como explorar

```bash
git clone https://github.com/FranciscoPNeto/pipeline-oop-py.git
cd pipeline-oop-py
python -m pip install notebook
jupyter notebook
```

Abra o notebook em `notebooks/` e execute as células com o diretório de trabalho correspondente.

## Próximas etapas

- [ ] Padronizar leitura de JSON e CSV.
- [ ] Modelar componentes de ingestão e transformação em classes.
- [ ] Validar esquemas e consolidar as fontes.
- [ ] Adicionar persistência, logs e testes.

**Status:** estudo inicial; o pipeline orientado a objetos ainda é um objetivo, não uma implementação concluída.

**Autor:** [Francisco Neto](https://github.com/FranciscoPNeto).
