# ENEM Diário 🎓

App de estudos diários para o ENEM, feito para rodar como **artefato ao vivo do Cowork (Claude)**, com aulas, simulados e correção de redação gerados por IA.

## 🌐 Veja o app no ar

**[zanitchy.github.io/enem-diario](https://zanitchy.github.io/enem-diario/)**

No site você navega pelo app completo (agenda, simulados, folha de redação, temas claro/escuro), **já carregado com um histórico real de estudos** — aulas, simulados e redações corrigidas são importados automaticamente do `enem-diario-dados.json` deste repositório na primeira visita. As funções de geração por IA só rodam dentro do Cowork.

## Funcionalidades

- **Agenda semanal**: segunda a sexta cobrem as 4 áreas do ENEM + Redação; sábado tem simulado e simulador de redação; domingo é revisão.
- **Aulas geradas por IA**: cada aula traz ilustração, subtópicos aprofundados com diagramas didáticos em SVG, explicação visual, "Aula da professora" em painéis, 3 questões práticas e fontes reais para conferir (busca Exa).
- **Capa premium (opcional)**: gera uma imagem de capa real para a aula via conector Higgsfield AI (usa créditos da conta Higgsfield).
- **Simulado semanal**: 20 questões (A–E) sobre as áreas 1 a 4.
- **Simulador de redação**: folha de 30 linhas com correção pelas 5 competências e painel de evolução das notas.
- **Pergunte ao Professor** e **Mente Calculosa** (calculadora de matemática por IA com passo a passo).
- **Ofensiva (streak)**, tema claro/escuro e **exportar/importar todos os dados**.

## Como usar

1. Abra o Cowork (app desktop do Claude) e crie um artefato com o conteúdo de `enem-diario.html` — as funções de IA (`window.cowork.askClaude` e conectores MCP) só funcionam dentro do Cowork.
2. Abrir o HTML direto no navegador também funciona para **ver o histórico salvo**, mas sem as funções de IA.
3. Para restaurar um histórico de estudos: no app, botão **📤 → 📂 Importar dados** e selecione `enem-diario-dados.json`.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| `enem-diario.html` | O app completo (HTML/CSS/JS em um único arquivo) |
| `enem-diario-dados.json` | Exportação de dados de estudo (aulas, simulados e redações) |

## Avisos

- Conteúdo e ilustrações são gerados por IA (Claude) e podem conter imprecisões — confira sempre.
- Base: Matriz de Referência do ENEM/INEP · provas e gabaritos oficiais em [gov.br/inep](https://www.gov.br/inep).
