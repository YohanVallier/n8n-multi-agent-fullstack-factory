<a id="top"></a>
<div align="center">

# 🏗️ n8n Multi-Agent Fullstack Factory Blueprint
### Full-Stack Multi-Agent Blueprint · Blueprint multiagente fullstack

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Design+the+workflow+before+building;Split+frontend+and+backend+carefully;Keep+the+blueprint+redacted+by+design;Use+the+diagrams+as+the+source+of+truth" alt="Project Typing Banner" />

<p>
  <kbd>🤖 n8n blueprint</kbd>&nbsp;
  <kbd>🧩 Redacted workflow</kbd>&nbsp;
  <kbd>🗂️ JSON artifacts</kbd>&nbsp;
  <kbd>📄 All rights reserved</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=git,github&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>
## 🇺🇸 English Documentation

> **A redacted n8n blueprint that documents how a full-stack factory is supposed to move.**

This repository is a design study for a multi-agent n8n flow that coordinates a full-stack delivery. The blueprint keeps the structure, the visual diagrams, and the sample artifacts, while the runnable details were intentionally removed so the JSON does not behave like a production workflow.

<p align="center">
  <a href="#en-overview">Overview</a> ·
  <a href="#en-features">Features</a> ·
  <a href="#en-previews">Previews</a> ·
  <a href="#en-stack">Stack</a> ·
  <a href="#en-architecture">Architecture</a> ·
  <a href="#en-setup">Setup</a> ·
  <a href="#en-usage">Usage</a> ·
  <a href="#en-security">Security</a> ·
  <a href="#en-license">License</a>
</p>

> [!IMPORTANT]
> The included JSON is intentionally redacted. The blueprint is the main artifact, and the published workflow copy is not meant to run as-is.

<a id="en-overview"></a>
### 🎯 Overview

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>What it solves</h4>
      <ul>
        <li>Shows how a large full-stack workflow can be broken into phases.</li>
        <li>Separates frontend and backend work while keeping the orchestration visible.</li>
        <li>Uses review loops to show how security, tests, and code audit can gate delivery.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Who it's for</h4>
      <ul>
        <li>People studying full-stack orchestration in n8n.</li>
        <li>Teams that need a design reference before building a live automation.</li>
        <li>Readers who need a blueprint with images, not a runnable export.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-features"></a>
### ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Workflow structure</h4>
      <ul>
        <li>The blueprint preserves 66 nodes and 59 connections.</li>
        <li>It starts with chat triage, then routes into requirements, architecture, UI, and backend work.</li>
        <li>Security, testing, and code review appear as separate gates before final packaging.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Reference assets</h4>
      <ul>
        <li>`assets/` contains workflow screenshots and an architecture diagram.</li>
        <li>`examples/` contains generic delivery samples for reference.</li>
        <li>The blueprint is the canonical artifact for the study.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-previews"></a>
### 🖼️ Visual Previews

<details>
<summary><strong>Open the workflow images</strong></summary>

<p align="center">
  <img src="assets/workflow_overview.png" alt="Workflow overview" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part1_chat_planning_design.png" alt="Chat planning and design" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part2_dev_audit_loop.png" alt="Development and audit loop" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part3_audit_devops_zip.png" alt="Audit and zip delivery" width="100%" />
</p>

<p align="center">
  <img src="assets/architecture_diagram.png" alt="Architecture diagram" width="100%" />
</p>

</details>

<a id="en-stack"></a>
### 🧰 Technology Stack

| Area | What is used |
| --- | --- |
| Orchestration concept | n8n |
| Artifacts | JSON workflows, sample delivery summaries, sample audit reports |
| Reference visuals | PNG diagrams in `assets/` |
| Status | Redacted study blueprint |

<a id="en-architecture"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
  A[Chat triage] --> B[Requirements and architecture]
  B --> C[UI and backend planning]
  C --> D[Parallel implementation]
  D --> E[Security review]
  E --> F[Test review]
  F --> G[Code review]
  G --> H[Correction loop]
  H --> I[Packaging and ZIP delivery]
```

<a id="en-setup"></a>
### 🚀 Prerequisites, Installation & Configuration

> [!NOTE]
> There is no runnable deployment to configure here. This repository is for inspection and study.

<details>
<summary><strong>Inspect the repository</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory.git
cd n8n-multi-agent-fullstack-factory
ls workflow assets examples
```

</details>

<a id="en-usage"></a>
### 💻 Usage, Commands & Examples

Open the blueprint JSON and the screenshots to follow the design from chat intake to final ZIP delivery. The sample files in `examples/` show generic output shapes without exposing implementation details.

<details>
<summary><strong>Primary files</strong></summary>

| File or folder | Purpose |
| --- | --- |
| `workflow/multi_agent_fullstack_factory_blueprint.json` | Main full-stack blueprint. |
| `assets/` | Screenshots and architecture image. |
| `examples/` | Sample audit and delivery artifacts. |

</details>

<a id="en-security"></a>
### 🛡️ Security & Limitations

> [!WARNING]
> The published workflow copy is intentionally non-executable. This repository is a reference design, not a live automation package.

- Prompts, JavaScript orchestration, cost formulas, API paths, and credentials were removed on purpose.
- The repository does not generate an application by itself.
- The models mentioned in the original study are historical references only.
- There is no automated test suite because this is a blueprint repository.

<a id="en-license"></a>
### 📄 License

All rights reserved (`LICENSE`).

[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)

---

<a id="portugues"></a>
## 🇧🇷 Documentação em Português

> **Um blueprint n8n redigido para documentar como uma fábrica fullstack deveria funcionar.**

Este repositório é um estudo de desenho de um fluxo multiagente em n8n para entrega fullstack. O blueprint preserva a estrutura, os diagramas visuais e os exemplos, enquanto os detalhes executáveis foram removidos de propósito para que o JSON não se comporte como um workflow de produção.

<p align="center">
  <a href="#pt-visao-geral">Visão Geral</a> ·
  <a href="#pt-funcionalidades">Funcionalidades</a> ·
  <a href="#pt-previas">Prévia Visual</a> ·
  <a href="#pt-stack">Stack</a> ·
  <a href="#pt-arquitetura">Arquitetura</a> ·
  <a href="#pt-configuracao">Pré-requisitos e Configuração</a> ·
  <a href="#pt-uso">Uso</a> ·
  <a href="#pt-seguranca">Segurança</a> ·
  <a href="#pt-licenca">Licença</a>
</p>

> [!IMPORTANT]
> O JSON incluído é intencionalmente redigido. O blueprint é o artefato principal e a cópia publicada do workflow não foi feita para rodar como está.

<a id="pt-visao-geral"></a>
### 🎯 Visão Geral

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>O que resolve</h4>
      <ul>
        <li>Mostra como um fluxo grande fullstack pode ser dividido em fases.</li>
        <li>Separa o trabalho de frontend e backend mantendo a orquestração visível.</li>
        <li>Usa laços de revisão para mostrar como segurança, testes e código podem bloquear a entrega.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Para quem é</h4>
      <ul>
        <li>Pessoas estudando orquestração fullstack em n8n.</li>
        <li>Times que precisam de uma referência de desenho antes de construir uma automação viva.</li>
        <li>Leitores que precisam de um blueprint com imagens, não de uma exportação executável.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Estrutura do workflow</h4>
      <ul>
        <li>O blueprint preserva 66 nós e 59 conexões.</li>
        <li>Ele começa com triagem por chat, depois segue para requisitos, arquitetura, UI e backend.</li>
        <li>Segurança, testes e revisão de código aparecem como gates separados antes do empacotamento final.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Ativos de referência</h4>
      <ul>
        <li>`assets/` contém capturas do workflow e um diagrama de arquitetura.</li>
        <li>`examples/` contém amostras genéricas de entrega para referência.</li>
        <li>O blueprint é o artefato canônico do estudo.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-previas"></a>
### 🖼️ Prévia Visual

<details>
<summary><strong>Abrir as imagens do workflow</strong></summary>

<p align="center">
  <img src="assets/workflow_overview.png" alt="Visão geral do workflow" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part1_chat_planning_design.png" alt="Chat, planejamento e design" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part2_dev_audit_loop.png" alt="Loop de desenvolvimento e auditoria" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part3_audit_devops_zip.png" alt="Auditoria e entrega em ZIP" width="100%" />
</p>

<p align="center">
  <img src="assets/architecture_diagram.png" alt="Diagrama de arquitetura" width="100%" />
</p>

</details>

<a id="pt-stack"></a>
### 🧰 Stack Tecnológica

| Área | O que é usado |
| --- | --- |
| Conceito de orquestração | n8n |
| Artefatos | Workflows JSON, resumos de entrega de exemplo, relatórios de auditoria de exemplo |
| Visuais de referência | Diagramas PNG em `assets/` |
| Estado | Blueprint de estudo redigido |

<a id="pt-arquitetura"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
  A[Triagem por chat] --> B[Requisitos e arquitetura]
  B --> C[Planejamento de UI e backend]
  C --> D[Implementação em paralelo]
  D --> E[Revisão de segurança]
  E --> F[Revisão de testes]
  F --> G[Revisão de código]
  G --> H[Laço de correção]
  H --> I[Empacotamento e entrega em ZIP]
```

<a id="pt-configuracao"></a>
### 🚀 Pré-requisitos, Instalação & Configuração

> [!NOTE]
> Não existe implantação executável para configurar aqui. Este repositório é para inspeção e estudo.

<details>
<summary><strong>Inspecionar o repositório</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory.git
cd n8n-multi-agent-fullstack-factory
ls workflow assets examples
```

</details>

<a id="pt-uso"></a>
### 💻 Uso, Comandos & Exemplos

Abra o JSON do blueprint e as capturas para seguir o desenho desde a triagem por chat até a entrega final em ZIP. Os arquivos em `examples/` mostram formatos genéricos de saída sem expor detalhes de implementação.

<details>
<summary><strong>Arquivos principais</strong></summary>

| Arquivo ou pasta | Finalidade |
| --- | --- |
| `workflow/multi_agent_fullstack_factory_blueprint.json` | Blueprint principal fullstack. |
| `assets/` | Capturas e imagem de arquitetura. |
| `examples/` | Artefatos de auditoria e entrega de exemplo. |

</details>

<a id="pt-seguranca"></a>
### 🛡️ Segurança & Limitações

> [!WARNING]
> A cópia publicada do workflow é intencionalmente não executável. Este repositório é um desenho de referência, não um pacote de automação vivo.

- Prompts, orquestração em JavaScript, fórmulas de custo, caminhos de API e credenciais foram removidos de propósito.
- O repositório não gera uma aplicação sozinho.
- Os modelos citados no estudo original são apenas referência histórica.
- Não há suíte automática de testes porque este é um repositório de blueprint.

<a id="pt-licenca"></a>
### 📄 Licença

Todos os direitos reservados (`LICENSE`).

[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)
