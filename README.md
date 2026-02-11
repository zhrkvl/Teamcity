# Teamcity

A read-only TeamCity skill for Claude Code. It can
- list and download artifacts, though if you mean some specific files somewhere inside .zip files in artifacts it's better to provide the specific path
- read build errors
- check build dependencies
- check build logs
and so on

# Installation

1. `git clone https://github.com/zhrkvl/Teamcity.git ~/.claude/skills/teamcity`.
2. Set the **`TC_TOKEN`** environment variable with your tc access token.

# Workflow

Send this to claude:
- Load the teamcity skill and analyse the build *build_url* logs, stored in artifacts.
