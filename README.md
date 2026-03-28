# 🎯 Radar de Ponto Automatizado | ETL com Excel & Power Query

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-005571?style=for-the-badge&logo=data-camp&logoColor=white)

## 📖 Sobre o Projeto
O **Radar de Ponto Automatizado** é um sistema de auditoria e controle de jornada de trabalho desenvolvido para processar milhares de registros diários de colaboradores distribuídos em múltiplas regionais (Centro-Oeste). 

O projeto substitui processos manuais lentos e planilhas pesadas (repletas de `PROCV` e `SE` aninhados) por uma **arquitetura de dados relacional robusta**, utilizando o motor do **Power Query (Linguagem M)** para realizar o processo de ETL (Extração, Transformação e Carga) de forma 100% automatizada.

## ⚠️ O Problema
A gestão operacional enfrentava um cenário de "caos de dados":
- Dificuldade em cruzar a base de regras do RH (horários previstos, hierarquia, centros de custo) com o log bruto do relógio de ponto.
- Impossibilidade de identificar rapidamente infratores (atrasos, saídas antecipadas, excesso de almoço, falta de registro).
- Lentidão extrema no Excel devido ao uso excessivo de fórmulas voláteis para cruzar dados de diferentes regionais.

## 🛡️ A Solução (Arquitetura e Modelagem)
Foi construída uma modelagem de dados baseada em conceitos de *Star Schema*, separando as informações em Dimensão e Fato, processadas diretamente na memória do Power Query:

1. **dAtivos (Tabela Dimensão):** Base estática do RH contendo a "Lei" (Matrícula, Nome, Regional/BadgeID, Hierarquia e Horários Previstos por dia da semana).
2. **fBatidas (Tabela Fato):** O log diário das trincheiras. Arquivo bruto extraído do sistema de ponto.

### ⚙️ Motor de Regras (Linguagem M)
O coração do sistema roda em Power Query. Algumas das lógicas implementadas incluem:
- **Tipagem Sanguínea de Dados:** Conversão estrita de Data/Hora para garantir precisão matemática.
- **Merge Relacional:** Junção (Left Outer Join) entre `fBatidas` e `dAtivos` usando a Matrícula como chave primária.
- **Tratamento de Nulos e Exceções:** Uso de blocos `try ... otherwise` para evitar quebra de atualização quando ocorrem falhas de registro humano.
- **Cálculo de Duração:** Validação rigorosa do tempo de almoço (regra de 1 hora com tolerância sistêmica).

*Exemplo de código M utilizado para blindagem de cálculo de almoço:*

```
powerquery
if [Tempo_Almoco] = null then 
    "SEM REGISTRO" 
else if [Tempo_Almoco] > #duration(0, 1, 4, 59) then 
    "EXCESSO DE ALMOÇO" 
else if [Tempo_Almoco] &lt; #duration(0, 1, 0, 0) then 
    "ALMOÇO CURTO" 
else 
    "OK"
```

## 📊 O Dashboard Executivo (Tela de Disparo)
O output do Power Query alimenta uma Tabela Dinâmica otimizada, que atua como um painel de comando. Através de Slicers (Segmentação de Dados), o operador consegue, em 3 cliques:

1.	Filtrar a Regional (Centro de Custo).

2.	Filtrar o tipo de infração (Ex: ATRASO).

3.	Obter a lista exata de colaboradores e seus respectivos supervisores para disparo imediato de cobrança via WhatsApp.

## 📷 Estrutura
| ![Diretório](./img/projeto01.png)

🚀 Como Utilizar
A automação foi desenhada para exigir o mínimo de intervenção humana (Zero Code para o usuário final):

1.	Mantenha a estrutura de pastas: C:\Projeto_RH\Cadastro e C:\Projeto_RH\Batidas_Mensais.

2.	Salve o log diário na pasta de batidas com o nome Report.xlsx.

3.	Abra o painel principal e clique em Dados > Atualizar Tudo.
4.	O Power Query fará a varredura, limpeza, cruzamento e julgamento dos dados em segundos.

## 👨💻 Autor

Jarbas Domingos Cavalcante Júnior (Dev Júnior) Analista de QA Júnior | Transição para Dados e Front-end

Com anos de experiência forjados na infraestrutura pesada de telecomunicações, trago a disciplina do campo para a arquitetura de software e dados. Acredito que a tecnologia deve servir para trazer ordem ao caos, gerando valor real e decisões rápidas para o negócio.
# Radar_De_Ponto_RH
