# T3 Code — Codex Theme & Custom Sidebar CSS

A persistent official theme + Custom CSS for **T3 Code** (survives app updates in `~/.t3/userdata/themes/`), combining:

- **Codex App global color palette** (Light & Dark modes): neutral monochrome surfaces (`#ffffff` / `#f9f9f9` in light, `#181818` / `#121212` in dark) with Codex's `#339cff` accent blue.
- **Soft blush-pink user message bubble**:
  - Light mode: `#fceaf2` background, `#3d1f2b` text, `#e7d7de` inline code pill.
  - Dark mode: `#341e29` background, `#fceaf2` text, `#4a2c3b` inline code pill.
- **Codex-style 2-line sidebar**:
  - Compact `10px` rounded 2-line cards (`~54px` tall): Line 1 shows clean flush-left `title + status/time` (redundant project monogram hidden), Line 2 shows a flush-left path breadcrumb (`project/branch` on the local machine; `env/project/branch` on remote machines, e.g., `aws-mac-dev/t3-theme/main`) + `subagents` / `pullRequest` badges.
  - **Working** section pinned & sticky at the top with a 3×3 neural compute matrix loader placed after the `Working` status text (replaces the static dashed circle, stays visible while scrolling, stacks up to 3 active cards cleanly, no top-edge clipping).
  - **Waiting** status (e.g., background subagent running) is automatically surfaced into the top sticky **Working** section alongside active tasks, with a matching 3×3 standby matrix (dim neutral frame + warm amber middle-row pulse) placed after the `Waiting` text.
  - **Remote machine icons** replace the default machine icon on all non-local threads with a Codex-style **remote laptop + dotted network** icon colored deterministically per machine (`0`–`f` UUID prefix palette), while the local machine hides its redundant machine icon & name completely.
  - Clear persistent section headers in order: **Working → Pinned → Needs Attention → Drafts → Threads → Snoozed → Settled** (`Needs Attention` automatically surfaces unread `Done`, `Input`, `Approval`, `Request`, `Failed`, `Limited`, and `Woke` threads right between `Pinned` and `Threads`, and `Pinned` / `Threads` headers remain visible even when no tasks are working).
  - **Drafts** cards feature subtle dashed borders.
  - **Selected** state is the only row that changes card background/border — using a clear Codex `#339cff` accent-tinted surface so the active thread stands out immediately.
  - **Done / Input / Approval / Failed** states keep the clean neutral card surface and communicate status via crisp colored pill badges (`#339cff` blue for `Done`, indigo for `Input`, amber for `Approval`, red for `Failed`) so they never compete visually with the selected card.

---

## Quick Apply via AI Agent (in T3 Code)

Send this link to any coding agent running inside T3 Code on another machine:

> 请按这个仓库的说明把 T3 Code 主题应用到我当前电脑：https://github.com/WillSuo-Github/t3-code-codex-theme

### Instructions for AI Agents

1. Fetch the theme JSON from raw GitHub URL:
   `https://raw.githubusercontent.com/WillSuo-Github/t3-code-codex-theme/main/codex-style.json`
2. Read the target machine's local environment UUID from `~/.t3/userdata/environment-id` (or via `t3_environment_read`) and replace the placeholder local UUID `7416ece3-df9e-480e-8213-d94d50567713` in `theme.css` with that machine's local UUID so the local machine hides its redundant icon & name while all linked remote machines get colored remote icons and machine prefixes.
3. Call T3 Code's built-in MCP tool `t3_theme_set` with:
   - `themeId`: `"codex-style"`
   - `theme`: the parsed JSON object from `codex-style.json`
   *(Alternatively, save `codex-style.json` into `~/.t3/userdata/themes/codex-style.json` and switch to `"codex-style"` in Settings → Appearance.)*
4. For the exact 2-line `env/project/branch` card & sticky Working section behavior, make sure these settings are configured in `~/.t3/userdata/client-settings.json` (or Settings → Appearance → Sidebar row layout):
   - `boringSidebarEnabled`: `false`
   - `sidebarWorkingShelfEnabled`: `true`
   - `sidebarRowLayout`:
     ```json
     {
       "top": ["title:truncate", "spacer", "time"],
       "middle": [],
       "bottom": ["environment:wide", "projectName", "branch:wide", "spacer", "subagents", "pullRequest"],
       "hidden": ["projectIcon", "terminals", "issues", "agents"],
       "keep": []
     }
     ```

---

## Manual Installation

### Option 1: Copy directly into T3 Code themes directory

```bash
mkdir -p ~/.t3/userdata/themes
curl -fsSL https://raw.githubusercontent.com/WillSuo-Github/t3-code-codex-theme/main/codex-style.json \
  -o ~/.t3/userdata/themes/codex-style.json
```

Then open **T3 Code → Settings → Appearance** and select **Codex**.

### Option 2: Import in UI

Download [`codex-style.json`](./codex-style.json) and import it under **Settings → Appearance**.

---

## Files

- [`codex-style.json`](./codex-style.json): Complete T3 Code theme file (Light + Dark palette + embedded Custom CSS).
- [`sidebar.css`](./sidebar.css): Standalone readable copy of the Custom CSS embedded in `codex-style.json`.
