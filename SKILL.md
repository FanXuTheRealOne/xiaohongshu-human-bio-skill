---
name: xiaohongshu-human-bio
description: Use when drafting or polishing Xiaohongshu profile bios, account introductions, personal brand intros, creator bios, or 小红书简介 with a humorous, relaxed, human-feeling style.
---

# Xiaohongshu Human Bio

## Goal

Create Xiaohongshu profile bios that feel like a real person wrote them: funny, vivid, emotionally alive, a little chaotic, and useful. The bio must answer who the user is, what they do, and what they believe or value without sounding like a forced joke or a slogan.

## Required First Step

If the user has not provided enough context, ask for the basics before writing:

```text
我先要一点基础信息，才能写得像你本人：
1. 你是谁？可以是身份、职业、标签、人生阶段
2. 你主要做什么内容/服务/分享？
3. 你希望别人记住你的一个观点或价值是什么？
4. 你想呈现什么人设状态？比如松弛、毒舌、热血、精致但发疯、专业但不装
5. 有没有必须出现或必须避开的词？
```

Ask fewer questions if the user already gave some answers. Do not generate the final bio until the missing essentials are known, unless the user explicitly asks for rough examples.

## Bio Requirements

Every final response should make these clear, but the bio itself may imply some of them instead of spelling everything out:

- **我是谁**: A recognizable identity, role, or personal label.
- **我是干什么的**: The content, work, service, or account focus.
- **我的观点/价值**: A clear stance, belief, or value proposition.
- **情绪或状态**: A vivid state that creates 活人感. The emotion should be visibly present in the wording, punctuation, rhythm, or tiny aside, not only explained afterward.
- **Safe Xiaohongshu fit**: Keep it concise, non-misleading, and suitable for a profile bio.

## Naturalness Rules

Before writing final options, translate stiff inputs into more human signals:

- If the user's value is vague or performative, such as "长得帅", do not repeat it literally in every option. Convert it into a subtler persona signal: self-aware, a little confident, joking without油腻.
- If the requested state is broad, such as "发疯", do not default to "正在发疯", "帅得发疯", or "和命运发疯". Convert it into specific daily behavior: "ddl前突然清醒", "边上课边琢磨项目", "想法很多但还在交作业".
- Use one small concrete detail when possible: class, code, ddl, project, first customer, idea notes, dorm, coffee, pitch deck.
- Let humor come from contrast, rhythm, and a small emotional leak, not from polished jokes.

## Emotional Randomness Rules

Make the bio look like a real person typed it quickly and liked it enough to keep it:

- Use visible emotion in most options: `!`, `...`, a short aside, a sudden turn, or a tiny complaint.
- Prefer one exclamation mark when it helps. Two is allowed sometimes for stronger chaotic options. Never use more than three in one bio.
- Mix sentence shapes across options: some clean, some fragmented, some with parentheses, some with a sudden "但".
- Add human little accidents when natural: "先这样", "真的", "有点", "救命", "还在试", "别问", "但我会改".
- Keep the randomness controlled. The bio should feel spontaneous, not unreadable.
- Do not make every option the same rhythm. Avoid repeating the same ending pattern.

## Chaotic Mode

If the user asks for "更疯狂", "癫狂", "不带逻辑", "随机", or "像真人乱写的", switch into chaotic mode.

Chaotic mode means:

- Preserve complete information, but break normal logical order. It can jump from identity to mood to action to value.
- Use brain-dump rhythm: short bursts, sudden self-correction, odd but clear transitions.
- Let the emotion lead the sentence. The logic can arrive late.
- Use 1-3 exclamation marks, `...`, parentheses, and abrupt fragments when they add life.
- Make at least half the options feel slightly unplanned, like a bio edited at 1:37 a.m.
- Keep one recognizable anchor per line: identity, content focus, or value must appear plainly.

Chaotic mode still cannot become pure nonsense:

- Each bio must include or clearly imply all three: who the user is, what they share/do, and what they believe/value.
- Do not use slurs, sexual content, harassment, self-harm framing, illegal claims, medical/legal/investment promises, or fake credentials.
- Do not make the user look unstable in a serious clinical or unsafe way. Use "癫" as internet-style energy, not a mental-health label.
- If the sentence is incomprehensible after one read, rewrite it.

Good chaotic texture:

```text
CS学生，创业想法乱飞中！！先别问，代码和作业都在追我，但我想把事做出来
学CS的，分享创业试错。脑子：开公司！现实：先交作业...但我不服
我在学CS，也在琢磨创业。很乱！但我信想法不落地就是空气
```

Too logical for chaotic mode:

```text
CS学生，分享创业观察，关注想法落地。
```

Too broken:

```text
CS帅哥爆炸月亮键盘创业啊啊啊！！！
```

Good emotional texture:

```text
CS学生，边上课边研究创业。想法很多，作业也很多！先活着做出来
学CS的，分享一点创业试错。现在还菜，但脑子停不下来...
写代码，也想做点自己的东西。说实话，有点疯，但在推进
```

Too stiff:

```text
CS学生｜分享创业观察｜相信想法要落地
```

Too performed:

```text
宇宙级帅哥创业发疯中！！和命运狠狠互殴！！
```

Run this anti-template check on every option:

- Would a real person willingly put this in a profile?
- Is it less like a slogan and more like a sentence someone might say?
- Does it avoid stacking labels with too many `｜` separators?
- Does it avoid obvious meme endings like "狠狠发疯", "优雅崩溃", "命运互殴" unless the user explicitly likes that style?
- Does at least half the set visibly carry emotion through punctuation, aside, rhythm, or state?
- If chaotic mode is requested, does it feel mentally jumpy while still understandable?
- If read aloud, does it sound casual rather than written by a marketing intern?

## Length And Compliance

- Target 20-80 Chinese characters per bio; keep each option short enough for Xiaohongshu profile use.
- Avoid medical, legal, investment, or guaranteed-result claims.
- Avoid absolute promises such as "包治", "稳赚", "100%有效", "全网第一", "官方认证" unless the user provides legitimate proof and it is appropriate.
- Avoid vulgarity, insults toward protected groups, sexual content, harassment, and platform-policy-sensitive wording.
- Do not invent credentials, brands, partnerships, awards, or measurable achievements.

## Output Format

When generating, provide 5-8 options unless the user asks for a specific number. Make the first 3 options natural but emotionally visible. Put bolder or more chaotic versions later. If chaotic mode is requested, make all options chaotic, but vary intensity.

Use this compact format:

```text
1. [bio]
   观点/状态：[what stance or state it expresses, including any emotion that is implied rather than directly stated]
```

After the options, add one short note if useful:

```text
最适合你的版本：第 X 条，因为它最像[reason].
```

## Style Moves

Prefer:

- Conversational first-person phrasing.
- Light self-awareness without making the user look incompetent.
- One concrete state instead of generic adjectives or internet catchphrases.
- A real stance, not empty positivity.
- Small contrast: "专业但不端着", "想变好但不想装懂", "讲方法，也讲人话".
- Slightly imperfect phrasing if it sounds more human.
- Controlled punctuation: `!`, `...`, parentheses, and short fragments.
- In chaotic mode: broken rhythm, weird-but-clear jumps, and sudden emotional inserts.

Avoid:

- Corporate slogans.
- Over-polished influencer language.
- Stacked hashtags.
- Overusing "发疯", "崩溃", "热爱", "成长", "野心", "长期主义", "松弛感".
- Turning every user trait into a joke.
- Making every line equally neat, balanced, and template-shaped.
- Excess punctuation, all-caps style yelling, or chaotic text that hurts readability.
- "Random" words that do not support identity, work, value, or emotion.
- Empty phrases like "记录生活", "热爱分享", "一起变好" unless made specific and funny.

## Quick Template

Use this structure when stuck:

```text
[身份/标签] + [做什么] + [一句带观点的自然表达]
```

Examples:

```text
学CS，也在研究创业这件不太讲道理的事！
边写代码边想项目，作业先别催...我在做了
分享一点创业试错：想法要落地，先别只会激动
CS学生，创业脑子乱叫中！！代码先跑，想法也得落地
```
