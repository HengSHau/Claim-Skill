# Claim Skill

A Claude Code plugin with one skill, **claim-breakdown-audit**. It audits student assistant claim forms against the matching Team A or Team B monthly salary breakdown workbook. It identifies the team from the duty codes and rates, then reconciles hours and pay and checks the Salary sheet formulas.

## Install

```
/plugin marketplace add HengSHau/Claim-Skill
/plugin install claim-skill@claim-skill-marketplace
```

Or from a terminal:

```
claude plugin marketplace add HengSHau/Claim-Skill
claude plugin install claim-skill@claim-skill-marketplace
```

## Layout

```
.claude-plugin/
  marketplace.json   # marketplace catalog (lists this repo as the plugin)
  plugin.json        # plugin manifest
skills/
  claim-breakdown-audit/
    SKILL.md
```

## Usage

Once it is installed, ask Claude to audit a claim form against the salary breakdown, or call the skill directly with `/claim-skill:claim-breakdown-audit`.
