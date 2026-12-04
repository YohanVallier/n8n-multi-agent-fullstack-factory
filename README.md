<a id="top"></a>

<div align="center">

# 🏗️ n8n Multi-Agent Fullstack Factory Blueprint

### Full-stack app orchestration map · Mapa de orquestração de aplicação full stack

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=66+n%C3%B3s+e+59+liga%C3%A7%C3%B5es;Tela+e+banco+em+paralelo;Tr%C3%AAs+revis%C3%B5es+em+sequ%C3%AAncia;Blueprint+de+arquitetura%2C+n%C3%A3o+template" alt="Project Typing Banner" />

<p>
  <kbd>🧭 Blueprint de arquitetura</kbd>&nbsp;<kbd>⚙️ n8n</kbd>&nbsp;<kbd>🔒 Todos os direitos reservados</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=github,git&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>

## 🇺🇸 English Documentation

> **How a chat request becomes a reviewed full-stack delivery, drawn node by node.**

This repository documents a study blueprint for a second n8n workflow, this time around a web application with UI, API and database. The published JSON preserves **66 nodes** and **59 connections**; prompts, output schemas, JavaScript, webhook paths and credentials were removed on purpose.

> [!IMPORTANT]
> **Blueprint / architecture project.** The published JSON does not execute by design: code nodes fail if run. License: **all rights reserved**.

<p align="center">
  <kbd><a href="#en-overview">🎯 Overview</a></kbd>
  <kbd><a href="#en-features">✨ What you can see</a></kbd>
  <kbd><a href="#en-architecture">🏗️ Architecture</a></kbd>
  <kbd><a href="#en-install">🚀 How to inspect</a></kbd>
  <kbd><a href="#en-limits">🛡️ Limits</a></kbd>
  <kbd><a href="#en-license">📄 License</a></kbd>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
<tr>
<td width="50%" valign="top">
<h4>Problem</h4>
<ul>
<li>Turning a chat request into an application needs many distinct steps.</li>
<li>Parallel front-end and back-end work is hard to coordinate.</li>
<li>Review and correction loops tend to be implicit, not designed.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Who it is for</h4>
<ul>
<li>People studying n8n multi-agent orchestration for web apps.</li>
<li>Anyone designing intake, parallel build and staged review.</li>
<li>Readers looking for an architecture reference, not an importable template.</li>
</ul>
</td>
</tr>
</table>

<a id="en-what-you-can-see"></a>
### ✨ What you can see

<table>
<tr>
<td width="50%" valign="top">
<h4>In the repository</h4>
<ul>
<li><code>workflow/multi_agent_fullstack_factory_blueprint.json</code> with 66 nodes and 59 connections.</li>
<li><code>assets/workflow_overview.png</code> — full canvas.</li>
<li><code>assets/workflow_part1_chat_planning_design.png</code> — chat, planning, design.</li>
<li><code>assets/workflow_part2_dev_audit_loop.png</code> — development and audit loop.</li>
<li><code>assets/workflow_part3_audit_devops_zip.png</code> — audit, DevOps and ZIP.</li>
<li><code>assets/architecture_diagram.png</code> — overall architecture.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Illustrative examples</h4>
<ul>
<li><code>examples/sample_audit_report.json</code></li>
<li><code>examples/sample_delivery_summary.md</code></li>
<li>Generic content, shown only to illustrate the report format.</li>
<li>Models cited in the drawing: <code>GPT-4o-mini</code>, <code>GPT-4o</code>, <code>DeepSeek</code>.</li>
</ul>
</td>
</tr>
</table>

<a id="en-technology-stack"></a>
### 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| Orchestration (design) | n8n |
| Roles in the drawing | `GPT-4o-mini`, `GPT-4o`, `DeepSeek` |
| Format | JSON workflow export, PNG diagrams, Markdown |

<a id="en-architecture-flows"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart TD
    C[Chat] --> Q{Conversation or system request?}
    Q -->|conversation| A[Answer]
    Q -->|system request| REQ[Requirements]
    REQ --> ARC[Architecture]
    ARC --> UI[UI design]
    ARC --> DB[Database design]
    UI --> FE[Frontend]
    DB --> BE[Backend]
    FE --> REV1[Security review]
    BE --> REV1
    REV1 --> REV2[Test review]
    REV2 --> REV3[Code review]
    REV3 --> FIX[Fixes per module<br/>up to 3 rounds]
    FIX --> ZIP[(ZIP with Docker + download link)]
```

```mermaid
flowchart LR
    W[blueprint JSON<br/>66 nodes · 59 links] --> I[Images in assets]
    W --> E[Examples in examples]
    I --> A[Architecture study]
    E --> A
```

<a id="en-how-to-inspect"></a>
### 🚀 How to inspect

<details>
<summary><strong>Reading the blueprint</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory.git
cd n8n-multi-agent-fullstack-factory
python -c "import json;d=json.load(open('workflow/multi_agent_fullstack_factory_blueprint.json'));print(len(d['nodes']),'nodes',len(d['connections']),'links')"
```

Open the PNG files in `assets/` to follow the flow, and inspect the JSON to see node names and connections.
</details>

<a id="en-security-limitations"></a>
### 🛡️ Security & Limitations

<table>
<tr>
<td width="50%" valign="top">
<h4>Security</h4>
<ul>
<li>Prompts, schemas, code, webhook paths and credentials were removed.</li>
<li>Code nodes fail on purpose if executed.</li>
<li>No credential is present in the repository.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitations</h4>
<ul>
<li>The JSON does not run as published.</li>
<li>Not importable as a ready workflow or template.</li>
<li>No application is generated by the published copy.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Blueprint project in development; this is an architecture map for study and reference.

<a id="en-license"></a>
### 📄 License

All rights reserved — see [`LICENSE`](LICENSE).

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)</p>

---

<a id="portugues"></a>

## 🇧🇷 Documentação em Português

> **Como um pedido no chat vira uma entrega full stack revisada, nó por nó.**

Este repositório documenta um blueprint de estudo para um segundo fluxo no n8n, agora em volta de uma aplicação web com tela, API e banco. O JSON publicado preserva **66 nós** e **59 ligações**; prompts, schemas de saída, JavaScript, caminho de webhook e credencial foram removidos de propósito.

> [!IMPORTANT]
> **Projeto de blueprint / arquitetura.** O JSON publicado não executa por design: nó de código falha se for executado. Licença: **todos os direitos reservados**.

<p align="center">
  <kbd><a href="#pt-overview">🎯 Visão Geral</a></kbd>
  <kbd><a href="#pt-features">✨ O que dá para ver</a></kbd>
  <kbd><a href="#pt-architecture">🏗️ Arquitetura</a></kbd>
  <kbd><a href="#pt-install">🚀 Como inspecionar</a></kbd>
  <kbd><a href="#pt-limits">🛡️ Limites</a></kbd>
  <kbd><a href="#pt-license">📄 Licença</a></kbd>
</p>

<a id="pt-visão-geral"></a>
### 🎯 Visão Geral

<table>
<tr>
<td width="50%" valign="top">
<h4>Problema</h4>
<ul>
<li>Transformar pedido de chat em aplicação exige muitas etapas distintas.</li>
<li>Trabalho paralelo de front-end e back-end é difícil de coordenar.</li>
<li>Laço de revisão e correção costuma ficar implícito, não desenhado.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Para quem é</h4>
<ul>
<li>Quem estuda orquestração multiagente no n8n para aplicação web.</li>
<li>Quem desenha intake, construção em paralelo e revisão em etapas.</li>
<li>Quem procura referência de arquitetura, não template importável.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-o-que-dá-para-ver"></a>
### ✨ O que dá para ver

<table>
<tr>
<td width="50%" valign="top">
<h4>No repositório</h4>
<ul>
<li><code>workflow/multi_agent_fullstack_factory_blueprint.json</code> com 66 nós e 59 ligações.</li>
<li><code>assets/workflow_overview.png</code> — canvas completo.</li>
<li><code>assets/workflow_part1_chat_planning_design.png</code> — chat, planejamento, design.</li>
<li><code>assets/workflow_part2_dev_audit_loop.png</code> — desenvolvimento e laço de auditoria.</li>
<li><code>assets/workflow_part3_audit_devops_zip.png</code> — auditoria, DevOps e ZIP.</li>
<li><code>assets/architecture_diagram.png</code> — arquitetura geral.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Exemplos ilustrativos</h4>
<ul>
<li><code>examples/sample_audit_report.json</code></li>
<li><code>examples/sample_delivery_summary.md</code></li>
<li>Conteúdo genérico, só para ilustrar o formato do relatório.</li>
<li>Modelos citados no desenho: <code>GPT-4o-mini</code>, <code>GPT-4o</code>, <code>DeepSeek</code>.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-stack-tecnológica"></a>
### 🧰 Stack Tecnológica

| Camada | Tecnologia |
| --- | --- |
| Orquestração (desenho) | n8n |
| Papéis citados no desenho | `GPT-4o-mini`, `GPT-4o`, `DeepSeek` |
| Formato | Exportação JSON do workflow, diagramas PNG, Markdown |

<a id="pt-arquitetura-e-fluxos"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart TD
    C[Chat] --> Q{Conversa ou pedido de sistema?}
    Q -->|conversa| A[Resposta]
    Q -->|pedido de sistema| REQ[Requisitos]
    REQ --> ARC[Arquitetura]
    ARC --> UI[Design de tela]
    ARC --> DB[Design de banco]
    UI --> FE[Frontend]
    DB --> BE[Backend]
    FE --> REV1[Revisão de segurança]
    BE --> REV1
    REV1 --> REV2[Revisão de teste]
    REV2 --> REV3[Revisão de código]
    REV3 --> FIX[Correção por módulo<br/>até 3 voltas]
    FIX --> ZIP[(ZIP com Docker + link de download)]
```

```mermaid
flowchart LR
    W[JSON do blueprint<br/>66 nós · 59 ligações] --> I[Imagens em assets]
    W --> E[Exemplos em examples]
    I --> A[Estudo de arquitetura]
    E --> A
```

<a id="pt-como-inspecionar"></a>
### 🚀 Como inspecionar

<details>
<summary><strong>Lendo o blueprint</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory.git
cd n8n-multi-agent-fullstack-factory
python -c "import json;d=json.load(open('workflow/multi_agent_fullstack_factory_blueprint.json'));print(len(d['nodes']),'nós',len(d['connections']),'ligações')"
```

Abra os PNG em `assets/` para acompanhar o fluxo e inspecione o JSON para ver nome de nó e ligação.
</details>

<a id="pt-segurança-e-limitações"></a>
### 🛡️ Segurança e Limitações

<table>
<tr>
<td width="50%" valign="top">
<h4>Segurança</h4>
<ul>
<li>Prompt, schema, código, caminho de webhook e credencial foram removidos.</li>
<li>Nó de código falha de propósito se for executado.</li>
<li>Nenhuma credencial está no repositório.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitações</h4>
<ul>
<li>O JSON não roda como está publicado.</li>
<li>Não é importável como fluxo pronto ou template.</li>
<li>A cópia publicada não gera aplicação.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Projeto de blueprint em desenvolvimento; este é um mapa de arquitetura para estudo e referência.

<a id="pt-licença"></a>
### 📄 Licença

Todos os direitos reservados — veja [`LICENSE`](LICENSE).

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)</p>
