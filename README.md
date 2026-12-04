# n8n Multi-Agent Fullstack Factory Blueprint

Blueprint de arquitetura de um fluxo multiagente no n8n para gerar uma aplicação com tela, API e banco.

Este repositório é um **projeto de arquitetura**: mostra como um fluxo grande se divide em etapas, papéis e revisões. Não é template importável nem serviço pronto — o JSON publicado não executa por design.

## O que já funciona hoje

- `workflow/multi_agent_fullstack_factory_blueprint.json` preserva a topologia de **66 nós** e **59 ligações**.
- Anatomia do desenho: um chat classifica se a pessoa quer conversar ou pedir um sistema; se for pedido de sistema, o fluxo segue para requisitos, arquitetura, tela e banco em paralelo, frontend e backend em paralelo, três revisões em sequência (segurança, teste, código) e correção separada por módulo, até três voltas, terminando em um ZIP com Docker e link de download.
- Imagens do canvas e diagrama em `assets/`:

  - `assets/workflow_overview.png`
  - `assets/workflow_part1_chat_planning_design.png`
  - `assets/workflow_part2_dev_audit_loop.png`
  - `assets/workflow_part3_audit_devops_zip.png`
  - `assets/architecture_diagram.png`

- `examples/` ilustra o formato de relatório, com conteúdo genérico.

## Stack

n8n, JSON de workflow e diagramas de arquitetura.

## Como rodar

Não há execução. Para estudar o desenho:

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory.git
cd n8n-multi-agent-fullstack-factory
ls workflow assets examples
```

Abra o JSON no editor e as imagens de `assets/` para acompanhar o canvas. Prompts, schemas de saída, JavaScript, caminhos de webhook e credenciais foram removidos de propósito; os nós de código falham se alguém tentar executar.

## Como isso se aplica ao seu caso

| Se o seu caso é | O que aproveitar |
| --- | --- |
| Desenhar um fluxo grande antes de implementar | Divisão por etapa, laço de tarefa e limite de repetição |
| Controlar custo de modelo em automação | O desenho prevê limite de gasto que interrompe a execução |
| Definir revisão em paralelo | A separação entre revisão de segurança, de teste e de código |
| Mostrar arquitetura de orquestração | As imagens e o grafo como referência de conversa |

O que está aqui é o mapa. Implementar o fluxo em uma conta n8n real é escopo separado, com credenciais próprias.

## Limites e estado atual

- Projeto demonstrável em desenvolvimento, sem cliente real até o momento.
- Sem métrica de negócio para citar.
- **O JSON publicado não executa**: prompts, JavaScript de orquestração, fórmulas de custo e endereços de API foram removidos, e os nós de código foram trocados por trechos que falham de propósito.
- Não é template para importar em produção e não gera aplicação a partir desta cópia.
- Modelos citados no desenho original (`GPT-4o-mini`, `GPT-4o`, `DeepSeek`) são referência histórica do estudo, não dependência deste repositório.

## Contato

- E-mail: yohanvallier01@gmail.com
- LinkedIn: https://www.linkedin.com/in/yohan-vallier-895a342b7
- Site: https://yohanvallier.github.io/VALLIERFLUX/

Licença: todos os direitos reservados (`LICENSE`).
