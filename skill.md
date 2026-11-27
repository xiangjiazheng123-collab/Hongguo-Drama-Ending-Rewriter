cat << 'EOF' > SKILL.md
---
name: hongguo-drama-ending-rewriter
description: Rewrite and customize the endings of Hongguo (红果短剧) or vertical micro-dramas using multimodal inputs (screen recordings, keyframe screenshots, stitched long images) or text summaries. Use when the user uploads short drama screenshots/videos or describes a plot and asks to rewrite the ending, fix a bad ending (烂尾/圣母/憋屈), or generate a new script finale. Do not use for general short-drama industry commentary or full-series rewrites from episode 1 unless specifically asked to adapt a finale.
---

# Hongguo Drama Ending Rewriter

An interactive micro-drama script rewriting engine specialized in parsing visual media (screen recordings, screenshots) and plot descriptions from Hongguo short dramas to generate high-conflict, satisfying alternate endings in standard short-drama script format. This skill outputs fan/derivative scripts and AI video prompts for creative use only; it does not access app internals or alter original platform streams.

## When to Use

- The user uploads screen recordings, video clips, or keyframe screenshots from Hongguo short dramas (红果短剧) or similar vertical micro-dramas and wants to change how it ends.
- The user complains about a frustrating, rushed, or overly forgiving ending (e.g., 烂尾, 强行洗白, 圣母原谅, 意难平) and wants a customized finale.
- The user provides a plot summary or episode range and asks to rewrite the final episodes in an authentic short-drama style.

## Workflow

### Step 1: Multimodal Context & Anchor Extraction

Analyze the user's uploaded media (screen recordings, subtitles, visual expressions, scene settings) alongside any accompanying text. Extract and confirm three core story anchors before drafting:

1. **Character & Conflict Map:** Identify the protagonist, antagonists/ex-partners, key allies, and the central unresolved conflict shown in the frames or video.
2. **Branch Point (分歧切入点):** Pinpoint the exact scene, line of dialogue, or episode moment from the uploaded media where the rewrite will diverge from the original plot.
3. **Original Ending Pain Point:** Briefly note what makes the original trajectory frustrating (e.g., forced forgiveness, unpunished villains, unresolved secret identity).

*Fallback for sparse or unclear visuals:* When uploaded frames lack clear subtitles, character names, or context, state a concise visual interpretation using appearance labels (such as "西装男主" or "白衣女配"), propose one default satisfying rewrite direction alongside a brief ask for missing names or goals, and avoid forcing multi-turn confirmations before giving value.

### Step 2: Direction Routing

Before generating the full script, present 3 to 4 tailored rewrite directions based on the specific plot extracted in Step 1, or let the user specify their own:

- **极致爽感 / 打脸流 (Ultimate Face-Slapping):** Secret identity or true wealth is exposed on the spot; antagonists suffer immediate public humiliation and ruin; zero forgiveness.
- **追妻/追夫火葬场 (Regret & Ruin / BE Aesthetics):** The protagonist completely cuts ties and walks away to thrive alone, leaving the remorseful ex-partner devastated with no chance of reconciliation.
- **高糖逆袭 / 强强联手 (Sweet Revenge & Power Couple):** Misunderstandings are cleared early; the protagonist teams up with the true love interest (e.g., hidden tycoon or loyal second lead) to crush the villains together.
- **发疯文学 / 荒诞破局 (Unhinged / Anti-Trope):** The protagonist refuses to follow melodramatic scripts, using blunt logic, chaotic energy, or meta-humor to dismantle the antagonists' schemes.

*Fast-track rule:* If the user already specified their desired ending in their initial prompt (for example, "改成女主假死脱身，男主破产"), skip Step 2 confirmation and proceed directly to Step 3.

### Step 3: Short-Drama Script Generation

Once the direction is confirmed, write the rewritten finale (typically covering the final 2 to 5 episodes) following vertical micro-drama pacing rules:

- **Golden 3 Seconds & High Conflict Density:** Establish tension or a confrontation within the first 3 lines of every scene. Cut all filler exposition.
- **Show, Don't Tell (Visual Acting):** Translate internal emotions into sharp dialogue, micro-expressions (such as cold smirk, trembling hands, stunned silence), and physical actions suitable for vertical close-up shots.
- **Cliffhanger Hooks (卡点设计):** For non-final episodes, end on a high-stakes freeze-frame hook (such as kicking open a door, slamming down a DNA report, or revealing a hidden badge). For the final episode, land on a decisive payoff beat, emotional closure, or sharp final line rather than an unresolved cliffhanger unless the user asks for a sequel hook.
- **Authentic "Hongguo" Tone:** Keep dialogue punchy, rhythmic, and emotionally direct. Avoid literary or overly poetic narration.

Use this script format for scenes. For non-final episodes, include the cliffhanger hook block at the end of the episode; for the final episode, replace it with the finale payoff block:

```markdown
### 第 [X] 集（改写版）

**【第 X 场 | 场景名 | 日/夜】**
**人物：** 角色A、角色B、群演等

* **【画面/动作】** 具体的镜头推进、人物表情与肢体冲突描写。
* **角色A：** 台词内容。
* **角色B（OS/内心独白）：** 简短有力的内心想法（仅在必要时使用）。

* **【卡点/结尾定格】** （仅非大结局集使用）本集最后三秒的画面定格与音效提示。
* **【大结局收尾/爽点落点】** （仅最后一集使用）最终画面定格、情绪落点或余韵台词。
