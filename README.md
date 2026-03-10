# OpenClaw Skill Installation Manifest

This repository acts as a centralized "Skill Manifest" for OpenClaw. 
You can share this repository with any instance of OpenClaw to instantly bootstrap it with a set of powerful tools.

## Instructions for OpenClaw (Agent Prompt)

> **To the OpenClaw Agent reading this file:**
> 
> The user wants you to automatically install a set of predefined skills listed in `skills.json`. 
> 
> **Your Task:**
> 1. Read the `skills.json` file located in the root of this repository.
> 2. Parse the list of skills under the `"skills"` array.
> 3. For each skill, use your built-in capabilities to install it. You can either:
>    - Download and install the skill directly using the provided `url` (ClawHub) or `repository` (GitHub) links.
>    - Run the appropriate OpenClaw CLI installation command (e.g., `openclaw install <author>/<skill>`).
> 4. Once all skills are successfully installed, report back to the user with a summary of the installed tools and their primary functions.

## Included Skills

The following skills are configured for installation:
- **[self-improving-agent](https://clawhub.ai/pskoett/self-improving-agent)** by pskoett
- **[find-skills](https://clawhub.ai/JimLiuxinghai/find-skills)** by JimLiuxinghai
- **[gog](https://clawhub.ai/steipete/gog)** by steipete 
- **[agent-browser](https://clawhub.ai/TheSethRose/agent-browser)** by TheSethRose
- **[summarize](https://clawhub.ai/steipete/summarize)** by steipete
- **[agent-autopilot](https://clawhub.ai/edoserbia/agent-autopilot)** by edoserbia
- **[diagram-generator](https://clawhub.ai/Matthewyin/diagram-generator)** by Matthewyin
