# O fim do software de escritório

[![O fim do software de escritório](guia/assets/banner.jpg)](https://inematds.github.io/o-fim-do-software-de-escritorio/guia/)

**[Português](README.md) · [English](README.en.md) · [Español](README.es.md)**

## O que é

O fim do software de escritório é uma visão de Nei Maldaner sobre trabalhar com inteligência artificial a partir dos objetivos do negócio. É para profissionais, gestores e donos de empresas que gastam tempo preparando materiais, preenchendo sistemas e repetindo informações. O guia mostra como passar desse trabalho de preparação para um processo de decisão e execução acompanhada. Você encontra exemplos, um plano de transição e um kit gratuito para testar um processo com dados fictícios. Para começar, basta ler e escolher uma tarefa que você conheça bem.

## Guia e kit gratuitos

Leia o **[guia completo](https://inematds.github.io/o-fim-do-software-de-escritorio/guia/)** e baixe o **[kit](https://inematds.github.io/o-fim-do-software-de-escritorio/kit-inteligencia-operacional.zip)**.

- [Visão original de Nei Maldaner](docs/visao-original.md).
- [Pedido por resultado, exemplo e resposta esperada](kit/pedido-por-resultado.md).
- [Mapa do processo](kit/mapa-do-processo.md).
- [Medição de tempo e qualidade](kit/medir-antes-depois.csv).
- [Registro de decisão e acompanhamento](kit/decisao-e-acompanhamento.md).

## Executar o exemplo opcional

Requer Python 3.9+. Extraia o ZIP e abra o terminal na pasta que contém kit, ou execute na raiz deste repositório:

```bash
python3 kit/conferir_exemplo.py
```

Windows: `py -3 kit/conferir_exemplo.py`. Sem Python, siga a conferência manual no guia.

Esperado: C001 (76 dias) e C004 (46 dias), duplicidade C004 e data ausente C003. Zero mensagens enviadas. **Conferidor determinístico, sem IA ou rede.** Para usar IA, copie o pedido e anexe o CSV na conversa de uma ferramenta que você já utiliza. Nenhum ganho de produtividade empresarial foi medido.

## Quanto custa

O guia e o kit são gratuitos, e o conferidor roda no seu computador sem custo. Para testar com IA, você cola o pedido do kit na conversa de IA que já usa. O kit não cobra por uso, mas vale o limite do seu plano. Se for assinar um, confira o preço no site oficial.

- **🧠 IA:** Lê o pedido e a planilha fictícia, aponta falhas nos dados e sugere a próxima ação. Cada conversa gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O conferidor em Python calcula a lista por regra fixa, sem IA e sem internet. Também dá para conferir à mão.

## O que vem no kit

Este kit serve para redesenhar um processo de trabalho a partir do resultado, com modelos para preencher, um pedido pronto para a IA e um teste com dados fictícios. Para isso, você recebe:

**Modelos para redesenhar o trabalho**

- **[Pedido por resultado](kit/pedido-por-resultado.md)**: traz um texto pronto para a IA separar fatos de hipóteses, propor o próximo passo e aguardar a sua decisão.
- **[Mapa do processo](kit/mapa-do-processo.md)**: organiza quem recebe o resultado, as fontes, o que a IA prepara e o que depende de uma pessoa.
- **[Mapa de migração](kit/migrar-por-resultado.md)**: guia a mudança em quatro partes, do trabalho atual ao novo papel da pessoa, e inclui um pedido para a IA.
- **[Regras e exceções](kit/regras-e-excecoes.md)**: registra o que a IA pode fazer, os limites e quando chamar uma pessoa, com um exemplo de estoque.
- **[Novas funções](kit/novas-funcoes.md)**: compara cinco tarefas de hoje com novas formas de atuar e traz perguntas para você planejar a sua mudança.
- **[Registro da decisão](kit/decisao-e-acompanhamento.md)**: reúne fatos conferidos, alternativas, decisão, responsável, prazo e resultado numa ficha para preencher.
- **[Planilha de antes e depois](kit/medir-antes-depois.csv)**: oferece colunas vazias para você anotar minutos por etapa, erros e qualidade de cada caso.

**Para testar e usar em outros idiomas**

- **[Cadastro fictício de clientes](kit/clientes-ficticios.csv)**: simula um cadastro pequeno, com um cliente repetido e uma data faltando, para você testar o pedido na IA.
- **[Conferidor do exemplo](kit/conferir_exemplo.py)**: lista clientes há mais de 30 dias sem contato e aponta falhas no cadastro, por regra fixa e sem IA. Requer Python 3.9 ou mais novo.
- **[Modelos em inglês](kit/en)**: traz o pedido e as fichas em inglês, com a explicação de cada coluna da planilha de medição.
- **[Modelos em espanhol](kit/es)**: traz o pedido e as fichas em espanhol, com a planilha de medição e a explicação das colunas.

## Vídeo

🎬 [Assistir ao vídeo](https://inematds.github.io/o-fim-do-software-de-escritorio/videos/) — Vídeo com voz e legendas em português.

## Autoria e fontes

Tese de Nei Maldaner; conteúdo educacional aberto. Falências e redução de equipes são cenários, não previsões garantidas. [OIT (2025)](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure) · [Microsoft Work IQ](https://www.microsoft.com/en-us/copilot/features/work-iq).

## Manutenção

O conteúdo PT está em docs/guia-completo.md. `python3 scripts/gerar_guia.py` usa o template INEMA preservado e requer o pacote Python markdown. Traduções: inema-traduz pela assinatura. A geração do guia substitui o HTML PT; preserve qualquer embed de vídeo que já tiver sido publicado. Publicação via git/GitHub Pages.

## Migrar para a nova atuação

O kit inclui [mapa de migração](kit/migrar-por-resultado.md), [regras e exceções](kit/regras-e-excecoes.md) e [novas funções e responsabilidades](kit/novas-funcoes.md). São modelos de planejamento e teste, sem implantação automática.
