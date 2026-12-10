# Persian (Farsi) Writing Skills for Claude Code

This Claude Code plugin includes two Agent Skills for writing and editing Persian. Use the formal skill for administrative letters, reports, and technical documentation. Use the informal skill for everyday messages, casual email, and social posts.

<div dir="rtl">

افزونه‌ای برای نگارش و ویرایش فارسی در Claude Code، با دو مهارت برای متن‌های رسمی و حرفه‌ای و پیام‌های روزمره و خودمانی.

</div>

| Skill | What it covers |
| --- | --- |
| [`persian-formal`](plugins/persian-writing/skills/persian-formal/SKILL.md) | Formal and technical writing, bilingual Persian–English documents, terminology, and a sample structure for an administrative letter (نامه‌ی اداری). |
| [`persian-informal`](plugins/persian-writing/skills/persian-informal/SKILL.md) | Colloquial writing (شکسته‌نویسی), contractions, register choices, and before-and-after rewrites. |

Both skills cover Persian spelling, the half-space (نیم‌فاصله, or ZWNJ), punctuation, numbers, and right-to-left (RTL) formatting.

## Install

In Claude Code, run:

```text
/plugin marketplace add mmgghh/persian-writing-skills
/plugin install persian-writing@mg-skills
```

To try a local checkout, clone the repository and load the plugin directly:

```sh
git clone https://github.com/mmgghh/persian-writing-skills.git
claude --plugin-dir ./persian-writing-skills/plugins/persian-writing
```

## Quick start

Describe the task in Persian or invoke a specific skill:

```text
/persian-writing:persian-formal مستندات این رابط برنامه‌نویسی را به فارسی رسمی بازنویسی کن.
/persian-writing:persian-informal یه پیام برای علی بنویس و بگو امشب نمی‌تونم بیام.
```

Other prompts you can try:

- «یک نامه‌ی اداری برای اداره‌ی آب بنویس و درخواست بررسی قبض این ماه را مطرح کن.»
- «این ایمیل رسمی رو برای یکی از همکارای نزدیکم خودمونی‌تر کن.»

## Style choices and portability

The formal skill uses `ه‌ی` for ezāfe after final `ه`. Use `هٔ` if your publisher follows the Academy standard. The skill also prefers parentheses for supplementary comments and includes sample terminology that you can adapt to your organization.

The plugin packages two Markdown skills and their metadata. If you adapt a skill for a host that expects [standard Agent Skills frontmatter](https://agentskills.io/specification), move the trigger guidance from Claude Code's `when_to_use` field into `description`.

## Support and license

[Open an issue](https://github.com/mmgghh/persian-writing-skills/issues) for questions or bugs. The project is distributed under the [MIT License](LICENSE).


## Find the skills in PersianSkills

Both skills are listed in the [PersianSkills directory](https://persianskills.com/#skills). Use the installation steps above to load the full plugin in Claude Code.
