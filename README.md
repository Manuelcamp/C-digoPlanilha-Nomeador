# Automação de Documentos de Transporte (CTEs e OSTs)

Notebook em **Python** que separa, lê, renomeia e organiza PDFs digitalizados de uma transportadora, e preenche a planilha de controle.

## O problema

Trabalhando no administrativo de uma transportadora, eu recebia documentos digitalizados todos em um PDF só. Era preciso separar página por página, abrir cada uma, achar o número, renomear o arquivo e digitar os dados no Excel. Resolvi automatizar.

- **CTE:** Conhecimento de Transporte Eletrônico, o documento fiscal do frete.
- **OST:** Ordem de Serviço de Transporte.

```mermaid
flowchart LR
    A[PDF único do scanner] --> B[Separar páginas]
    B --> C[Ler com OCR e achar o número]
    C -->|número válido| D[Renomear o arquivo]
    C -->|fora do padrão| E[Pasta de erros]
    D --> F[Preencher a planilha]
    D --> G[Compactar em .zip]
```

## Tecnologias

Python · Google Colab · Tesseract (OCR) · PyMuPDF · PyPDF2 · pandas · openpyxl · expressões regulares

## As partes do notebook

| Parte | O que faz |
|---|---|
| Verificador | Conta os PDFs, para conferir se todos subiram |
| Criar pasta | Prepara a pasta `/content/CTEs` |
| Planilha | Lê os PDFs e grava data, número e nota fiscal no Excel |
| Separador | Divide um PDF longo em páginas numeradas |
| Nomeador | Lê a imagem com OCR, encontra o número do CTE ou da OST e renomeia |
| Exportar | Compacta o resultado em `.zip` |

## Como rodar

1. Abra o `.ipynb` no [Google Colab](https://colab.research.google.com).
2. Rode a célula que cria a pasta e envie os PDFs para ela.
3. Envie também o `MODELO.xlsx`, se for preencher a planilha.
4. Rode a célula da parte que você precisa. As dependências são instaladas nela mesma.

Este repositório não traz documentos reais: são dados fiscais de clientes da empresa.

## Resultado

Na última versão, o nomeador acertou cerca de **85%** dos documentos. O acerto depende da qualidade da digitalização, e o que não segue o padrão vai para uma pasta separada, para conferência manual.

## O que aprendi

- OCR erra, então o resultado precisa de validação. O código confere até o dígito verificador da chave de 44 números do CTE.
- Usar expressões regulares para achar informação em texto bagunçado.

Este foi um dos meus primeiros projetos, escrito com apoio de I.A.

## Próximos passos

- [ ] Transformar o notebook em um programa de linha de comando
- [ ] Criar documentos fictícios para teste
