# Shall WeTalk

> I feel guilty. I don’t want to feel this way again, and I don’t want someone else to feel it either.

Sometimes a joke feels like exactly the right thing to say. When I read the chat again later, I see the line I skipped over. It might have taken someone a long time to tell me what they were going through. I was so intent on making them laugh that I nearly forgot why they told me in the first place. They trusted me. The joke passes quickly. Next time, they might think twice about telling me what’s on their mind.

I named this project **Shall WeTalk** after Eason Chan’s “Shall We Talk.” I hear a familiar kind of regret in that song. You care about someone, and when you finally speak, you say something in anger. The anger subsides. A question you meant to ask, or an apology you owe, keeps getting put off. Then both people fall quiet, each thinking the other has nothing left to say. [Eason Chan’s “Shall We Talk”](https://www.youtube.com/watch?v=1XwxUJB6DJ0)

I made this skill to give myself a little time. Before I send a joke, I can read the message above it once more. If I’m still angry, I can say, “I need a minute. Can we talk about this after I’ve cooled down?” And when I’m ready, I can go back and say what I’ve been putting off. If I hurt someone, I can tell them which words I wish I’d chosen differently, then hear what they have to say.

I don’t want a moment’s amusement to hurt someone who treated me with sincerity. I’ve spent enough time thinking, *If only I’d said something then.* Next time, while there’s still something to say, I’d like to ask:

**Can we talk?**

[简体中文](README.md) · [Download v1.0.0](https://github.com/Haolin-Jiang-912/shall-wetalk/releases/tag/v1.0.0)

## What it does

Shall WeTalk is an Agent Skill designed for real conversations in Chinese. Give it a chat excerpt, a screenshot, or a meme you’re thinking of sending. It uses the messages and the context you’ve already provided to help you decide what to say next.

- **Check before you share.** See how the joke might land, whether someone shared something in confidence, or whether you should ask before forwarding it.
- **Read the tone in context.** Look at what a short reply, a sarcastic comment, or an emoji is responding to. The skill points to the words that support its reading.
- **Find a reply you’d actually send.** Get a line in your own voice when you need to decline, set a boundary, respond to something personal, or apologize for a joke that landed badly.
- **Practice when you want to.** Work through 12 fictional scenarios in six pairs and see how one change in context can change your answer.

## Install

1. Download and extract [shall-wetalk-v1.0.0.zip](https://github.com/Haolin-Jiang-912/shall-wetalk/releases/download/v1.0.0/shall-wetalk-v1.0.0.zip).
2. Move the entire `social-calibration` folder into your client’s skills directory. Keep `SKILL.md` and `references/` together. For Codex, use `.agents/skills/` in your home directory or in the project where you want to use it. [Codex Skills documentation](https://learn.chatgpt.com/docs/build-skills)
3. In Codex, invoke `$social-calibration` and attach or paste the messages you want help with.

In a regular chat, you can attach `SKILL.md` and ask the assistant to follow it. Include `references/paired-scenarios.md` if you want to work through the paired exercises.

## Try it

- “My friend sent this after I made a joke. Are they teasing back, or asking me to stop? Give me one natural reply in Chinese.”
- “Can I forward this screenshot to our group? My teammate sent it to me privately.”
- “I think that came out harsher than I meant. Help me write a short apology.”
- “Give me a practice scenario and let me answer first.”

## Requirements

This is an instruction-only skill with no scripts to run. It uses messages and attachments you provide. Screenshots require a client that can read images. The skill instructions and practice examples are in Chinese.
