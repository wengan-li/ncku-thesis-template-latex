# Repository-local skills

- claude-design — [Skill](claude-design/SKILL.md). Design one-off HTML artifacts such as landing pages, decks, and prototypes.

For every repository task, read [IDSD](idsd-workflow/SKILL.md) and then
[repository maintenance](repo-maintenance/SKILL.md) before implementation.
Load each additional owner when its task applies:

| Owner | Detailed responsibility |
| --- | --- |
| [repo-maintenance](repo-maintenance/SKILL.md) | Compatibility, Git/action authority, package/release contracts and general validation |
| [documentation-management](documentation-management/SKILL.md) | Language, public voice, current-document lifecycle, protected title and guide pairs |
| [student-first-run](student-first-run/SKILL.md) | Student defaults, journeys, audience review and human/agent guidance |
| [codegraph](codegraph/SKILL.md) | Maintainer graph scope, readiness, synchronization, lookup and recovery boundaries |
| [unslop](unslop/SKILL.md) | Prose editing, subject to documentation management's public voice rules |

Student thesis writing uses the separately packaged
[writing skill](../../thesis/.agents/skills/ncku-thesis-writing/SKILL.md).
It grants no maintainer authority and contains no copies of maintenance skills.
Root CLAUDE.md and skill-directory aliases remain relative; maintenance owns
[their topology](repo-maintenance/SKILL.md#git-and-external-actions).
Do not add unrelated product, company, persona or private-workspace skills.
