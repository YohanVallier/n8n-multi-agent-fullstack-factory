# Fábrica de estudo no n8n — aplicação web

Desenho de um segundo fluxo no n8n, desta vez em volta de uma aplicação com tela, API e banco.

**Status:** em desenvolvimento, como estudo.  
**Quem faz:** Yohan Vallier, desenvolvedor full stack iniciante (front-end e back-end). Montei este material com o Cursor.  
**Cliente:** nenhum. Não há licenciamento e o arquivo publicado não executa.

Sou desenvolvedor full stack iniciante: estudo front-end e back-end, e este repositório é onde desenho uma aplicação com tela, API e banco. O desenho publicado não executa e não é um serviço. O foco principal do meu estudo agora continua em organizar planilha e automatizar com Python.

## O que dá para ver

`workflow/multi_agent_fullstack_factory_blueprint.json` preserva **66 nós** e **59 ligações**. Prompts, schemas de saída, JavaScript, caminhos de webhook e credenciais foram removidos. Os nós de código falham se executados. `examples/` mostra formato de relatório, com conteúdo ilustrativo.

Imagens:

- `assets/workflow_overview.png`
- `assets/workflow_part1_chat_planning_design.png`
- `assets/workflow_part2_dev_audit_loop.png`
- `assets/workflow_part3_audit_devops_zip.png`
- `assets/architecture_diagram.png`

## O que o desenho tentava encadear

Um chat classificava se a pessoa queria conversar ou pedir um sistema. Se fosse pedido de sistema, o fluxo seguia para requisitos, arquitetura, tela e banco em paralelo, frontend e backend em paralelo, três revisões em sequência (segurança, teste, código) e correções separadas por módulo, até três voltas. No desenho, o fim era um ZIP com Docker e um link de download.

Modelos citados no desenho: `GPT-4o-mini` no chat, `GPT-4o` em gestão, UI, banco, segurança, revisão e correção de banco, `DeepSeek` em arquitetura, frontend, backend, QA, DevOps e correções de tela e API.

Eu guardo isso para entender como um fluxo grande se divide. A cópia pública não chama API e não gera aplicação.

## Como tratar este repositório

Olhe o canvas. Não importe o JSON como fluxo de produção. Quando eu quiser mostrar algo que roda, aponto para [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline), [DataForge](https://github.com/YohanVallier/DataForge) e o site [VALLIERFLUX](https://github.com/YohanVallier/VALLIERFLUX).

Licença: todos os direitos reservados (`LICENSE`).

## Mapa do meu estudo

| Repositório | Função agora |
| --- | --- |
| [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) | Frente principal: juntar planilhas de vendas e estoque em um Excel |
| [DataForge](https://github.com/YohanVallier/DataForge) | Frente principal: praticar limpeza, ETL e um modelo simples |
| [BeaconOps](https://github.com/YohanVallier/BeaconOps) | Exploração: verificar se uma API responde |
| [Fábrica n8n de dados](https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science) | Exploração. O JSON publicado não executa |
| [Fábrica n8n full stack](https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory) | Este repositório: desenho de fluxo multiagente full stack. O JSON publicado não executa |
| [VALLIERFLUX](https://github.com/YohanVallier/VALLIERFLUX) | Site de estudo |
| [freelance_hunter](https://github.com/YohanVallier/freelance_hunter) | Ferramenta pessoal: guardar só o que eu declarar |
| [linux-terminal-vim-setup](https://github.com/YohanVallier/linux-terminal-vim-setup) | Ambiente de terminal para estudar no Ubuntu |

## English summary

A non-runnable n8n study blueprint for a web app workflow: 66 nodes and 59 links, with prompts and code removed. Yohan Vallier is a beginner using Cursor. This repo is outside the current study focus, which is spreadsheet cleanup and small Python automation. Not a product and not for license.
