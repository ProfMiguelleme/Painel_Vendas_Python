<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,100:00C2A8&height=150&section=header&text=Painel%20de%20Vendas%20TechSul&fontSize=34&fontColor=ffffff&fontAlignY=42" alt="Painel de Vendas TechSul" width="100%">
</p>

<p align="center">Painel de vendas em console que carrega, limpa e analisa as vendas (fictícias) da loja TechSul.<br>Projeto de avaliação final de bimestre da disciplina de Python.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge" alt="matplotlib">
</p>

## ✨ Funcionalidades

- 🧹 Carregamento e limpeza dos dados (linhas inválidas são descartadas e contabilizadas)
- 📈 Indicadores: faturamento total, ticket médio, melhor vendedor e top 5 produtos
- 🗂️ Faturamento agrupado por categoria, região ou vendedor
- 🖼️ Gráficos em PNG (por categoria, evolução mensal e top produtos)
- 📝 Relatório em Markdown
- 🛡️ Menu em console que não quebra com entradas inválidas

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
| dados/ e saida/ | Dados de entrada e arquivos gerados |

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

**Prof. Miguelleme** - Professor e consultor em Inteligência de Negócio

<p>
  <a href="https://www.linkedin.com/in/miguelleme"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:Miguel.a.leme@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://github.com/ProfMiguelleme"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,100:00C2A8&height=90&section=footer" alt="" width="100%">
</p>
