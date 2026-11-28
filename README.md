> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/a11y-fixer)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/a11y-fixer/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# ♿ a11y-fixer

**Scan HTML, JSX, Vue and Svelte for WCAG 2.2 failures, then fix them. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/a11y-fixer)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/a11y-fixer?style=social)](https://github.com/milad-ahmd/a11y-fixer)
![Category](https://img.shields.io/badge/category-Frontend-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/a11y-fixer/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- a11y-fixer
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/a11y-fixer /tmp/a11y-fixer
mkdir -p ~/.claude/skills && cp -r /tmp/a11y-fixer/skills/a11y-fixer ~/.claude/skills/
```

**Per project:** copy `skills/a11y-fixer` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/a11y-fixer/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Audit this app for accessibility and fix the issues
Make the signup form screen-reader friendly
```

The full workflow, rules and output format are in [`SKILL.md`](skills/a11y-fixer/SKILL.md).

## 🔎 Sample output

`a11y_scan.py` is plain Python 3 with no dependencies and only reads files. Real output on a demo page and a React component with a few common mistakes:

```text
$ python3 a11y_scan.py .

a11y_scan: 10 findings in 2 of 2 files (high 7, medium 2, low 1)

index.html
     2  high    html-lang            [3.1.1]  <html>
        page language is not set -> fix: add lang to <html>, e.g. <html lang="en">
     5  high    img-alt              [1.1.1]  <img src="logo.png">
        image has no alt attribute -> fix: add alt that says what the image shows, or alt="" if it is decorative
     7  high    control-label        [4.1.2 3.3.2]  <input type="email" name="email">
        input type="email" has no label, aria-label or title -> fix: add a <label for=...> (or wrap it in <label>), or aria-label if no visible label fits
     8  high    button-name          [4.1.2]  <button>
        button has no text (empty) -> fix: add visible text, or aria-label on the button and aria-hidden="true" on the icon
    10  high    iframe-title         [4.1.2]  <iframe src="https://example.com/map">
        frame has no title -> fix: add a title that names the frame's content

src/Cart.jsx
     7  medium  alt-not-alternative  [1.1.1]  <img src={item.photo} alt="image" />
        alt="image" is placeholder text, not a description -> fix: replace the alt with what the image shows or does; use alt="" for decoration
     9  high    click-no-keyboard    [2.1.1 4.1.2]  <div className="remove" onClick={() => onRemove(item.id)}>
        <div> has a click handler but no role or key handler -> fix: use a <button> (or <a href>); otherwise add role, tabindex="0" and Enter/Space key handling
    12  low     heading-skip         [1.3.1]  <h4>
        h4 follows h2 -> fix: use the next heading level down, and style it with CSS if it must look smaller
    13  high    link-name            [2.4.4 4.1.2]  <a href="/checkout" tabIndex={3}>
        link has no text (empty) -> fix: add link text, or aria-label naming the destination
    13  medium  tabindex-positive    [2.4.3]  <a href="/checkout" tabIndex={3}>
        tabindex=3 changes the tab order -> fix: use tabindex="0" (or none) and fix the order in the DOM

Not checked (needs a browser or judgement): colour contrast, focus visibility, keyboard traps,
focus management in dialogs, target size, motion, captions, and anything rendered at runtime.
```

Every finding names its WCAG 2.2 criterion and a confidence level. The agent checks each one, fixes it in the source, and rescans; `--fail-on high` turns the scan into a CI gate. Contrast, focus order and anything rendered at runtime need a browser, and the scan says so.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
