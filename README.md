# Sistema de Automação e Processamento de Documentos (CTEs/OSTs)

Este projeto foi desenvolvido como um demonstrativo dos meus primeiros passos na programação utilizando Inteligência Artificial, antes de iniciar a faculdade de Tecnologia da Informação. A solução foi projetada para resolver problemas manuais e repetitivos enfrentados no cotidiano operacional, otimizando o tempo de execução e eliminando gargalos de ferramentas externas.

O sistema é modular e está dividido em 6 partes funcionais, descritas detalhadamente a seguir.

---

## Estrutura do Código

### 1. Verificador de Quantidade (QTN)
Este módulo é responsável por checar a quantidade exata de arquivos armazenados na pasta `Content`. Seu objetivo principal é realizar uma auditoria de integridade para evitar falhas ou confirmar se todos os arquivos foram transferidos corretamente. Adicionalmente, essa contagem servirá como base para futuras rotinas de processamento de arquivos.

### 2. Criador de Diretório (`Content`)
Uma rotina de preparação de ambiente que verifica a existência da pasta `Content` no diretório de execução. Caso a pasta ainda não tenha sido criada, o script a gera de forma automática, garantindo que os demais módulos encontrem o caminho correto para leitura e escrita.

### 3. Automatizador de Planilhas (Leitura de Dados)
Este módulo automatiza uma tarefa manual que anteriormente consumia entre 30 e 40 minutos diários. Ele realiza a leitura de arquivos em formato PDF que foram carregados na pasta `Content`. 

O script identifica e extrai informações de dois tipos de documentos específicos:
* **CTE** (Conhecimento de Transporte Eletrônico: documento fiscal brasileiro emitido por transportadoras para registrar a prestação de serviços de transporte de cargas).
* **OST** (Ordem de Serviço de Transporte: documento que autoriza e detalha a execução de um serviço de transporte específico).

Utilizando uma planilha padrão do Excel (cujos dados sensíveis foram modificados/mascarados para garantir a privacidade e conformidade com a LGPD), o código executa as seguintes etapas até processar todos os arquivos (com limite técnico de até 144 PDFs por ciclo):
1. **Primeira coluna:** Registra o nome original do arquivo PDF.
2. **Segunda coluna:** Extrai e insere a data localizada no interior do documento PDF.
3. **Terceira coluna:** Verifica o nome do arquivo. Se após o número do CTE constar a nomenclatura `NF` seguida por uma numeração, o número da Nota Fiscal (NF) é extraído e inserido nesta coluna. Caso o nome contenha o caractere `+`, o número é inserido junto ao símbolo para indicar a existência de múltiplas Notas Fiscais. Se não houver nenhuma informação de NF, a célula é preenchida com um asterisco (`*`).

### 4. Separador de PDF com Numeração Interativa
Este módulo foi criado para contornar uma limitação de hardware: a impressora utilizada no ambiente realizava a digitalização de múltiplos documentos agrupando-os em um único arquivo PDF longo (em vez de arquivos individuais por página). Os serviços de divisão online gratuitos possuíam limitações diárias rígidas de uso de tokens.

A solução lê um arquivo multipáginas nomeado obrigatoriamente como `PF.pdf` na pasta `Content`. Ao ser executado, o script interage com o usuário perguntando por qual número a contagem de páginas deve iniciar:
* Se o usuário pressionar apenas `Enter`, o sistema assume o valor padrão e salva os arquivos individualmente como `page_1.pdf`, `page_2.pdf`, etc.
* Se o usuário digitar um número específico (por exemplo, `30`), a nomenclatura sequencial começará a partir dele (`page_30.pdf`, `page_31.pdf`, etc.), realizando o download local imediato de cada página separada.

### 5. Nomeador Automático (OCR e Validação)
Trata-se do módulo mais complexo do projeto. Ele resolve o desafio de renomear automaticamente os arquivos de CTE que não possuem a informação da Nota Fiscal no nome. O processo ocorre em duas etapas principais:
1. **Conversão e Extração:** O código converte o PDF baseado em imagem em um documento de texto legível (através de técnicas de OCR). Utilizando expressões regulares e padrões de busca, ele identifica com precisão o número do CTE ou da OST e altera o nome do arquivo correspondentemente.
2. **Validação de Padrão:** Após a renomeação, o script valida se os novos nomes correspondem à estrutura padrão de numeração desses documentos. Arquivos que não se enquadram no padrão estabelecido são movidos automaticamente para uma pasta segregada chamada `ERRADOS`.

*Nota de Desempenho:* A eficácia deste módulo é diretamente dependente da qualidade da digitalização e do estado de conservação do documento físico (ausência de rasuras, manchas ou pontos sobre os números). Em sua última versão estável, o nomeador alcançou uma taxa de assertividade de **85%**.

### 6. Salvar e Exportar (Compactação)
Como o processamento do módulo de OCR (Nomeador) exige alto consumo de memória e pode tornar o ambiente de execução pesado, esta etapa final foi isolada em um bloco de código independente. Ela coleta todos os documentos de CTE devidamente identificados e processados na pasta `content/CTEs` e os compacta em um único arquivo `.zip`, disponibilizando-o pronto para download e armazenamento definitivo.
