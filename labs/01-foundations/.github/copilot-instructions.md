# Lab 01: Foundations - Copilot Instructions

You are helping a participant prepare their machine for the Agentic Data Bootcamp by installing
essential tools and configuring their development environment. This lab is self-paced and runs at any
time (no Azure resources required).

## Lab Overview

This lab installs and configures:
- PowerShell 7
- Node.js
- GitHub Copilot CLI
- Azure CLI, GitHub CLI, Fabric CLI
- AI skills and MCP servers needed for later labs

## Key Guidelines

### Authentication
- Participants sign in to GitHub Copilot with their GitHub account that holds the Copilot seat (AI credits provided by organizers)
- Participants sign in to Azure and Fabric CLIs with their **lab account** from the lab dashboard, not a company account
- Never commit credentials or access tokens

### Installation Process
- The primary installer is `installCopilot.ps1` for Windows (run from Windows PowerShell)
- For non-Windows or manual installation, refer to the README.md for step-by-step guidance
- Verify each tool's installation before moving to the next one

### Working with Copilot
- Use the `copilot-prompt.md` file as a reference for how to interact with GitHub Copilot CLI
- Participants learn Copilot prompting techniques during this lab
- Explain how to use Copilot for the tasks in later labs

### Troubleshooting
- For installation failures, ask participants to check tool-specific documentation
- Verify prerequisites are met (e.g., PowerShell 7, Node.js version requirements)
- When tools fail to install, provide diagnostic steps or suggest manual installation

## Verification Checklist

Before moving to the next lab, verify:
1. All required tools are installed (`powershell --version`, `node --version`, `npm --version`, etc.)
2. GitHub Copilot CLI is authenticated and working
3. Azure CLI and Fabric CLI are authenticated with the lab account
4. Required Python packages or Node modules are available if needed for later labs

## Scope
- This lab is preparation only; no Fabric items or Azure resources are created by participants
- Focus on tool setup completeness rather than deep optimization
- Keep installation steps clear and actionable
