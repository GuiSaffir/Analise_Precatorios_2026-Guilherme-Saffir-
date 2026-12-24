# Precatórios pagos pelo TRF2 em 2026

Análise de 23.264 pagamentos de precatórios (R$ 6,41 bilhões) feitos pelo Tribunal Regional Federal da 2ª Região em março de 2026.

Precatório é uma dívida que o governo foi condenado pela Justiça a pagar.

## Principais resultados

- Os não alimentares são só 5% dos pagamentos, mas levam 45% do dinheiro
- O 1% maior dos pagamentos concentra 48% do valor total
- O pagamento típico (mediana) é de cerca de R$ 96 mil, bem abaixo da média de R$ 276 mil

## Simulação de preço

O projeto inclui uma função que estima quanto vale hoje um precatório a ser pago no futuro, conforme o prazo e a taxa de retorno. As taxas são hipotéticas, e o resultado não é recomendação de investimento.

## Limitações

Todos os pagamentos são do mesmo mês, e a lista só traz quem já recebeu. Por isso, os dados não permitem prever prazos.

## Arquivos

- `analise_precatorios_trf2_2026.ipynb`: análise completa
- `precatorios_2026.csv`: dados tratados, sem o CPF/CNPJ parcial dos beneficiários

## Ferramentas

Python, Pandas e Google Colab

## Fonte dos dados

TRF2, lista em ordem cronológica de pagamento de precatórios, 2026.
