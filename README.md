# 📊 Painel de Vendas TechSul

Projeto de avaliação final de bimestre da disciplina de Python: um painel de vendas em console que carrega, limpa e analisa as vendas (fictícias) da loja TechSul.

## ✨ Funcionalidades

- Carregamento e limpeza dos dados de vendas (linhas inválidas são descartadas e contabilizadas)
- Indicadores: faturamento total, ticket médio, melhor vendedor e top 5 produtos
- Faturamento agrupado por categoria, região ou vendedor
- Geração de gráficos em PNG (por categoria, evolução mensal e top produtos)
- Relatório em Markdown
- Menu em console que não quebra com entradas inválidas

## 🧰 Tecnologias

- Python 3
- pandas
- matplotlib

## 📁 Estrutura

| Arquivo | Função |
|---|---|
| main.py | Ponto de entrada: prepara pastas, carrega os dados e abre o menu |
| configuracao.py | Configurações e preparo das pastas |
| gerar_dados.py | Gera dados/vendas.csv com vendas fictícias (inclui linhas sujas de propósito) |
| dados.py | Carga e limpeza das vendas |
| indicadores.py | Cálculos com pandas (só calcula, não exibe) |
| graficos.py | Geração dos gráficos |
| relatorio.py | Geração do relatório e formatação de moeda |
| menu.py | Interface de menu no console |
| verificar_ambiente.py | Verifica se o ambiente está pronto |
| dados/ | Dados de entrada |
| saida/ | Gráficos e relatório gerados |

## ▶️ Como executar

```bash
git clone https://github.com/ProfMiguelleme/Painel_Vendas_Python.git
cd Painel_Vendas_Python
pip install -r requirements.txt
python main.py
```

Menu do programa:

```
1 - Ver indicadores na tela
2 - Gerar graficos (PNG)
3 - Gerar relatorio (Markdown)
4 - Faturamento por... (categoria/regiao/vendedor)
0 - Sair
```

## 👤 Autor

Prof. Miguelleme - [GitHub](https://github.com/ProfMiguelleme)
