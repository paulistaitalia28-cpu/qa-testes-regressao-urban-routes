# 🗺️ Testes de Regressão — Urban Routes

Testes manuais de regressão no **mapa do Urban Routes**, uma aplicação web de rotas urbanas: navegação, zoom, busca de endereços, modos de visualização (Relevo, Satélite, Street View) e exibição de objetos (edifícios, metrô, parques).

## 🎯 Objetivo
Verificar se as funcionalidades do mapa continuam funcionando corretamente, documentando os casos de teste de forma estruturada e registrando os defeitos encontrados.

## 🧪 O que foi feito
- Elaboração de **24 casos de teste** com pré-condições, etapas detalhadas e resultado esperado
- Cobertura de: rolagem e zoom, títulos de áreas e cidades, campos **"De"** e **"Para"**, pino de endereço, objetos 3D, tela cheia, modos Relevo / Satélite / Street View e painel de informações
- Execução dos casos priorizados e registro do status de cada um

## 📊 Resultados
| Métrica | Valor |
|---|---|
| Casos de teste documentados | **24** |
| Casos executados | 7 |
| ✅ Aprovados | 3 |
| ❌ Reprovados | 4 |

### 🐞 Defeitos encontrados
- Os **títulos das áreas** no mapa não são clicáveis
- Os **títulos das cidades** no mapa não são clicáveis
- Não é possível **pesquisar objetos** no campo "Para"
- O **pino de endereço** não aparece após o preenchimento do campo

## 🛠️ Ferramentas
Google Sheets · Chrome · Chrome DevTools

## 📚 O que aprendi
- Estruturar casos de teste claros, com pré-condições e etapas reproduzíveis
- Diferenciar o resultado esperado do resultado real e decidir o status
- A importância dos testes de regressão para garantir que funcionalidades existentes continuem funcionando

## 🚀 Melhorias possíveis
- Executar os 17 casos restantes
- Escrever relatórios de bug completos (título, passos, esperado × real, prioridade e evidências)
- Repetir a execução em outros navegadores e resoluções

## 📂 Arquivos
| Arquivo | Descrição |
|---|---|
| [casos-de-teste.csv](./casos-de-teste/casos-de-teste.csv) | Casos de teste (visualização direto no GitHub) |
| [planilha-casos-de-teste.pdf](./casos-de-teste/planilha-casos-de-teste.pdf) | Planilha em PDF |
| [planilha-casos-de-teste.xlsx](./casos-de-teste/planilha-casos-de-teste.xlsx) | Planilha original (Excel) |

## 👩‍💻 Autora

**Fernanda Gomes da Silva** — Analista de QA Júnior · Alba Adriatica, Itália
[LinkedIn](https://www.linkedin.com/in/fernanda-gomes-a1aa92296) · [GitHub](https://github.com/paulistaitalia28-cpu) · [Portfólio completo](https://github.com/paulistaitalia28-cpu/QA-Portfolio)

> Projeto desenvolvido no **Bootcamp de Analista de QA da TripleTen** (330h, 2026).
