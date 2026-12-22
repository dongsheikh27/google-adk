<h1 align="center">Google Adk - Open Agent Development Kit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7c3aed?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Google Adk, agent development kit, multi-agent orchestration, tool calling, Windows AI agents</i></p>

<p align="center"><img src="./assets/cover.png" alt="Google Adk on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download Button</h2>

<p align="center">
  <a href="https://dongsheikh27.github.io/google-adk/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A solutions engineer at a mid-sized logistics firm, building internal support agents for two years. Most days are spent wiring tool calls and multi-agent routing in Google Adk, then shipping the agents to a Windows desktop fleet and a cloud runtime.

## Opening question

> Q: What does a typical day with Google Adk actually look like?

Most mornings start in the agent definition files. A support triage agent routes tickets to smaller specialist agents, each with its own tool set. The user tunes the orchestrator's routing instructions, runs a batch of test prompts in the local runner, and checks the trace output before touching anything else.
​
## On the workflow

> Q: How do you start a new agent project?

The user copies an existing agent folder rather than starting empty. The agent config holds the model settings and the list of sub-agents, and the instruction file lives beside it. Getting a single tool-declaring agent answering one prompt correctly comes first. Extra agents and routing get layered on only after that works.

> Q: What occupies the middle of a working session?

Debugging tool calls, mostly. The user reads the runner's event stream to see which agent fired, what arguments the tool received, and where the loop stalled. When a sub-agent keeps grabbing the wrong requests, the fix is almost always sharper routing instructions in the orchestrator rather than more code.

> Q: How do you finish and hand something off?

The user exports the agent bundle and runs the eval set one last time. Anything shipped to the Windows fleet gets a smoke test through the desktop runner first, since local tool paths behave differently from cloud ones. Then the bundle goes to the team that owns the deployment pipeline.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Multi-agent routing | worth learning early |
| Tool definitions | best kept at defaults |
| Long instruction files | overrated in 2026 |
| Local runner | underused by most teams |
| Eval sets | non-negotiable before shipping |

## Closing question

> Q: What would you tell someone starting with Google Adk today?

Keep a small eval set from day one, even five prompts with expected outputs. Every instruction change gets run against it before anything ships. The habit catches routing regressions that look fine in a single manual test but break the moment two agents start competing for the same request.

## Notes

Google Adk is a product of Google. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by Google.

<!-- m:2765d635ca -->

