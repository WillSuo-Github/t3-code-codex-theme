# T3 Code — Codex Theme & Custom Sidebar CSS

A persistent official theme + Custom CSS for **T3 Code** (survives app updates in `~/.t3/userdata/themes/`), combining:

- **Fresh Milk-White & Codex Dark palette**:
  - Light mode: seamless unified fresh milk-white (`#fcfbf9`) across both sidebar and main canvas separated only by a whisper-thin hairline (`#eeece6`), silky warm-stone selected pill (`#f1efe9`), pure porcelain raised controls/composer (`#ffffff`), soft warm code blocks (`#f5f4f0`), and warm charcoal typography (`#1f1d1a`).
  - Dark mode: pure Codex neutral dark (`#181818` canvas / `#121212` sidebar) with `#339cff` accent blue.
- **Unified SF Pro Rounded + Resource Han Rounded CN typography**: Uses `"SF Pro Rounded"` (`ui-rounded`) for all non-CJK text across UI, sidebar, chat, metrics, and inline `code` pills, paired with `"Resource Han Rounded CN"` (proportional rounded Simplified Chinese, normal 1:1 spacing; falls back to `"PingFang SC"`), while preserving monospace only for multi-line code blocks and terminals.
- **Soft blush-pink user message bubble**:
  - Light mode: `#fceaf2` background, `#3d1f2b` text, `#e7d7de` inline code pill.
  - Dark mode: `#341e29` background, `#fceaf2` text, `#4a2c3b` inline code pill.
- **Codex-style single-line sidebar**:
  - Ultra-clean `8px` rounded compact single-line rows (`30px` pill, `~31px` row-to-row pitch): flush-left `title` on the left, quiet `remote machine icon (remote only)` + `subagents (when active)` + `status/time` on the right. Local machine rows hide the redundant machine icon completely for a razor-straight left scanline.
  - **Working** section pinned & sticky at the top with a 3×3 neural compute matrix loader placed after the `Working` status text (replaces the static dashed circle, stays visible while scrolling, stacks up to 8 active cards cleanly, no top-edge clipping).
  - **Waiting** status (e.g., background subagent running) is automatically surfaced into the top sticky **Working** section alongside active tasks, with a matching 3×3 standby matrix (dim neutral frame + warm amber middle-row pulse) placed after the `Waiting` text.
  - **Remote machine icons** replace the default machine icon on all non-local threads with a Codex-style **remote laptop + dotted network** icon colored deterministically per machine (`0`–`f` UUID prefix palette), while the local machine hides its redundant machine icon & name completely.
  - Clear persistent section headers in order: **Working → Pinned → Needs Attention → Drafts → Threads → Snoozed → Settled** (`Needs Attention` automatically surfaces unread `Done`, `Input`, `Approval`, `Request`, `Failed`, `Limited`, and `Woke` threads right between `Pinned` and `Threads`, and `Pinned` / `Threads` headers remain visible even when no tasks are working).
  - **Tactile Apple Sequoia / Linear hierarchy**: Unselected **Pinned**, **Needs Attention**, and **Threads** rows sit borderless on the clean `#f9f9f9` / `#121212` sidebar with whisper-light hover; sticky **Working** / **Waiting** rows appear as subtle frosted cards above a whisper-thin hairline; the **Selected** row lifts cleanly off the surface as a crisp porcelain white tile (`#ffffff` with clean 1px edge & soft shadow in light; elevated `#222224` in dark — plus a delicate `#339cff` halo ring when a Working row is selected).
  - **Refined typography & Gestalt rhythm**: Tight-tracked `13px` titles, quiet `11px` timestamps, softened Line 2 metadata, and generous top breathing room between sections.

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
   - `sidebarRowLayout`:
     ```json
     {
       "top": ["title:truncate", "spacer", "environment:compact", "subagents", "time"],
       "middle": [],
       "bottom": [],
       "hidden": ["projectIcon", "projectName", "branch:wide", "pullRequest", "terminals", "issues", "agents"],
       "keep": []
     }
     ```
   *(Alternatively, save `codex-style.json` into `~/.t3/userdata/themes/codex-style.json` and switch to `"codex-style"` in Settings → Appearance.)*
4. Make sure `boringSidebarEnabled` is `false` and `sidebarWorkingShelfEnabled` is `true` in Settings → General / Labs for the sticky Working section behavior.
5. *(Recommended on macOS for exact rounded CJK + coding typography)* Install **Resource Han Rounded CN** (proportional rounded Chinese, normal 1:1 spacing) and **Maple Mono NF CN** (multi-line code blocks) into `~/Library/Fonts/`:
   - `Resource Han Rounded CN`: download `RHR-CN-0.990.7z` from `https://github.com/CyanoHao/Resource-Han-Rounded/releases/latest`, extract `ResourceHanRoundedCN-*.ttf` via `tar -xf`, and copy to `~/Library/Fonts/`.
   - `Maple Mono NF CN` *(optional, for code blocks)*: `brew install --cask font-maple-mono-nf-cn`.
   *(SF Pro Rounded works automatically on macOS via `ui-rounded` even without installing Apple's SF Pro font pack.)*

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
