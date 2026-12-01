---
title: "n8n for Beginners: Automate Tasks with AI for Free"
description: "Build an n8n AI workflow with local Ollama, compare free Community and Cloud trial limits, and understand hosting, model and plan costs before you begin."
lang: "en"
slug: "n8n-ai-automation-beginners"
translationKey: "n8n-ai-automation-beginners"
category: "ai-automation"
type: "guide"
pubDate: 2026-12-01
author: "NeuralScope Editorial Team"
tags: ["n8n tutorial", "AI automation", "n8n vs Zapier", "free AI workflow"]
draft: false
featured: false
---

n8n connects apps and services in visual workflows. Add an AI model and it can also summarize text, sort requests or prepare a draft. You can try it without paying n8n a software license fee, but “free” has limits: a self-hosted setup needs a computer or server, and an external AI model may charge for use.

This beginner’s guide explains the free and paid options, then walks through a small AI workflow for planning content. n8n’s Community Edition and Cloud prices were checked on **December 1, 2026** using the official pricing and documentation pages.

## Can You Use n8n for Free?

Yes, but the options are different:

| Option | What it costs | What to keep in mind |
|---|---|---|
| Community Edition, self-hosted | No n8n license fee; available indefinitely | You manage the computer or server, updates, backups and security |
| n8n Cloud free trial | 14 days; no card required to start | Includes Pro features, 1,000 executions and Starter-level compute; it is temporary |
| n8n Cloud Starter | **€20 per month, billed annually** on n8n’s pricing page | Includes 2,500 workflow executions per month; check the current terms and your checkout total |

n8n’s free Community Edition includes most of the product and is available indefinitely under its current terms, but requires self-hosting. The Community Edition is available for personal or non-commercial use and for your own internal business purposes under n8n’s Sustainable Use License. It is not the same as an unrestricted open-source license: check the terms before offering n8n itself as a paid service.

The official Cloud trial lasts 14 days, includes Pro features, and allows 1,000 executions with Starter-level computing power. It expires automatically without charges; n8n deletes the trial instance afterward, so export your workflows if you want to keep them.

The license fee is only one part of the cost. A self-hosted instance needs a computer or server that stays available when workflows should run. If you connect a paid AI API, storage or other services, those providers may charge separately. A local model can avoid a per-request model API bill, but uses your computer’s memory, storage and electricity.

## What You’ll Build

The example workflow takes a topic and turns it into a short content plan for a creator:

**Manual Trigger → Edit Fields → Basic LLM Chain + Ollama Chat Model → review the draft**

It uses a model running locally with Ollama, so you do not need a model API key for that local request. It prepares suggestions only; it does not publish or schedule posts automatically.

This workflow is a fixed sequence with an AI step, not a fully autonomous agent. If you want to understand the difference, read our guide to [AI agents and real examples](/neuralscope/en/articles/what-are-ai-agents/).

## Before You Start

For a no-license-fee local setup, you need:

- n8n Community Edition installed on a computer or server you control;
- Ollama installed and running with a model your computer can handle;
- enough disk space and memory for that model;
- a little time to follow the current setup guides and connect the services.

n8n’s current one-line setup for a new self-hosted instance requires Docker and Docker Compose:

```sh
curl -fsSL https://get.n8n.io | sh
```

On Windows, install Docker Desktop, make sure the Docker Compose v2 plugin is available, then run this shell command from WSL or another compatible shell. Important: n8n says the setup includes a development-and-testing sandbox whose runner has weak isolation. Use a dedicated machine or virtual machine with no sensitive work on it, and do not expose it to the internet. If you do not have an isolated machine, try the temporary Cloud trial instead. Self-hosting also means you are responsible for updates, backups and securing the instance.

Ollama can run models locally without an API key. For the current Ollama Quickstart example, install Ollama, then download and run the local model:

```sh
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

Ollama’s documentation says this download is about 7.2 GB and recommends 8 GB of available VRAM or unified memory; with less, it may use system RAM and respond more slowly. Model size and speed depend on your hardware. Review the license for the specific model before reusing or redistributing it.

If n8n runs in Docker Desktop but Ollama is installed directly on the host computer, set the Ollama Base URL to `http://host.docker.internal:11434`. If they run in separate Docker containers, connect them to the same user-defined network and use the Ollama container address, such as `http://ollama:11434`, rather than assuming `localhost` works.

## Build a First AI Workflow in n8n

### 1. Start with a manual trigger

Create a new workflow and add a **Manual Trigger**. It lets you test the workflow on demand instead of running it for every incoming message or on a schedule.

### 2. Add the information to use

Add an **Edit Fields** node with values such as:

- `topic`: the subject of the post;
- `audience`: who it is for;
- `format`: for example, three post ideas or a short outline;
- `tone`: the voice you want the draft to use.

Start with non-sensitive sample information. The fewer private details you send to a model or connected service, the easier it is to manage data safely.

### 3. Add a Basic LLM Chain

Connect a **Basic LLM Chain** node. In its prompt, tell the model exactly what to return. For example:

> “Using the topic, audience, format and tone provided, suggest three distinct post angles and write one short draft. Do not invent statistics or quotations. If a claim needs a source, mark it for review. Return the ideas as a numbered list.”

You can ask the chain to read the values from the previous node. If you choose the automatic prompt option, add or rename a text field in **Edit Fields** to `chatInput`. Otherwise, choose **Define below** and insert expressions such as `{{ $json.topic }}`, `{{ $json.audience }}`, `{{ $json.format }}` and `{{ $json.tone }}` into the prompt.

### 4. Connect an Ollama Chat Model

Add an **Ollama Chat Model** node to the model input of the chain. In its credentials, enter the URL for the Ollama instance and select a model that is already available there. For a local instance, the default address is usually `http://localhost:11434`.

If Ollama and n8n are in different containers, follow n8n’s Ollama credentials guide for the correct container address. Test the connection before troubleshooting the prompt.

### 5. Run it and review the result

Select **Execute Workflow** and check the output. If it is too generic, improve the input or prompt. If it contains a fact or a quotation, verify it before publishing. Keep the workflow manual until the results are consistent.

Once the first version works, you can add a spreadsheet or form trigger. Keep a human approval step before sending, scheduling or publishing anything.

## Common Problems and Fixes

- **The model node cannot connect:** confirm Ollama is running and that n8n uses the right instance URL. For separate Docker containers, use their shared network address rather than assuming `localhost` works.
- **The prompt is empty:** check the incoming data. Automatic prompt mode expects a `chatInput` field; otherwise, set the prompt explicitly.
- **The answers are slow or weak:** try a smaller model or shorter input, and check your computer’s available memory. Local inference speed depends on hardware.
- **The workflow runs more than once:** leave it on a manual trigger while testing; add schedule or event triggers only when you understand their behavior.
- **A workflow exposes private information:** review every connected service and credential. A local model does not make the entire workflow private if another node sends data to the cloud.

## n8n vs Zapier: What Should a Beginner Compare?

Both tools can connect apps and automate tasks. The key difference for this “free” setup is that n8n Community Edition is self-hosted: you get more control over where it runs, but you also manage the installation and upkeep. A managed cloud service handles more of that administration for you, but its free trial and paid-plan rules are different.

Before choosing, list the apps you need, check whether their integrations cover your exact actions, and decide whether you are comfortable managing a server. Compare the full cost—including hosting, AI usage and your maintenance time—not just the automation platform’s plan price.

## The Bottom Line

n8n can be used without a software license fee through its self-hosted Community Edition, and a local Ollama model can avoid a separate model API charge. Neither option removes the need for hardware, setup and ongoing maintenance. n8n Cloud is easier to start with, but its trial is temporary; the Starter plan is listed at €20 per month when billed annually.

For a low-risk first project, build a manual workflow that drafts content, review every output yourself, and automate more only after you know what can go wrong.

Sources: [n8n pricing](https://n8n.io/pricing/), [n8n Cloud trial terms](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial/), [n8n Community Edition features and license guidance](https://docs.n8n.io/deploy/host-n8n/community-edition-features/), [n8n one-line setup](https://docs.n8n.io/deploy/host-n8n/install-options/one-line-setup/), [n8n Basic LLM Chain](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.chainllm/), [n8n Ollama Chat Model and credentials](https://docs.n8n.io/integrations/builtin/credentials/ollama/), [n8n Ollama Docker connection troubleshooting](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatollama/common-issues/), and [Ollama Quickstart](https://docs.ollama.com/quickstart).
