# Prevenção de quedas em pacientes da AACD

Projeto de extensão do UniSENAI com a AACD: análise de uma base anonimizada de quedas para responder a duas perguntas da equipe.

1. **Quais pacientes priorizar** para prevenir quedas?
2. **O que mudar na coleta** para que os dados consigam prever quedas no futuro?

🔗 **Página do projeto no portfólio:** [amandinha-gomes.github.io/projetos/aacd.html](https://amandinha-gomes.github.io/projetos/aacd.html)

---

## Os dados

Base anonimizada da Semana de Prevenção de Quedas da AACD, com **282 pacientes** com deficiência física ou neurológica (amputação, AVC ou lesão encefálica, lesão medular, paralisia cerebral, Parkinson, poliomielite, entre outras):

| Grupo | Pacientes |
|---|---|
| 60 anos ou mais | 166 |
| Menos de 60 anos | 116 |

Para cada pessoa há dados pessoais, histórico de quedas no último ano e testes físicos e cognitivos: velocidade de marcha, preensão, sentar e levantar, ponte, BlazePod e dupla tarefa.

> A base não está neste repositório: os dados pertencem à AACD e foram usados apenas no projeto.

## O que foi feito

| Atividade | Conteúdo |
|---|---|
| 1. Limpeza e auditoria | Junção das abas 60+ e 60−, um ID por pessoa, contagem de ausentes, valores sinalizados para a equipe confirmar, custo da dupla tarefa |
| 2. Perfil e fatores associados | Mann-Whitney, qui-quadrado/Fisher, correlação de Spearman e teste dos pontos de corte clínicos |
| 3. Modelos de classificação | Comparação de abordagens com validação cruzada e teste final em pacientes que o modelo não viu |

Nada foi apagado da base: idades com "?" e registros estranhos ficaram listados para a equipe confirmar, e valores ilegíveis ficaram fora dos cálculos.

## Principais resultados

- **54,4%** dos idosos caíram pelo menos uma vez no último ano, e **31,2%** tiveram duas quedas ou mais.
- **77,4%** dos idosos que caminham ficaram abaixo de 0,8 m/s, o corte da diretriz. Com pacientes que já têm uma deficiência, esse corte marca quase todos como risco e não diferencia quem cai.
- Sinais de atenção no grupo 60+: quedas anteriores, marcha domiciliar (63,3% caíram), polifarmácia (59,6%) e uso de muleta ou bengala. Nenhuma diferença foi estatisticamente significativa; a polifarmácia ficou no limite (p = 0,051).
- O melhor modelo foi um **Random Forest com 5 variáveis** (idade, sexo, status de marcha, velocidade e polifarmácia), com **AUC média de 0,60 ± 0,06** em 30 divisões: um pouco melhor que o acaso, mas ainda não serve para decidir sozinho quem tem risco.

## Recomendações para a coleta

- Reavaliar os pacientes em 6 e 12 meses e registrar novas quedas: só assim dá para testar previsão.
- Definir um pacote mínimo de testes para todos.
- Registrar "não realizou" com o motivo, em vez de deixar em branco.
- Usar listas fechadas para diagnóstico, aditamento, status de marcha e suporte social.
- Um ID único por pessoa, em uma só linha.

## Ferramentas

Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · Seaborn · Google Colab

## Estrutura do repositório

```
├── Projeto_AACD.ipynb   # notebook com as três atividades
└── README.md
└── Banner_Projeto_AACD_final # banner final apresentado 
```

## Equipe

Amanda Ferreira Gomes, Carlos, Gabrielly e Giovanna, com orientação da professora Aruane Pineda (UniSENAI).
