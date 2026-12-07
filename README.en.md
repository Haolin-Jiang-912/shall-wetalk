# Shall We Talk

**The thing I most wish I could take back was something I thought was pretty funny when I said it.**

It’s the line before the joke that I keep coming back to. Someone trusted me enough to tell me something that was hard to say. I was already thinking of a funny reply, and it didn’t occur to me to ask myself why they’d chosen to tell me. Looking back, all I had to do was listen a little longer. I didn’t even give them that.

Sometimes I think I should just say less next time. But if I keep “I shouldn’t have said that” to myself, the last thing they heard is still the joke. I’ve gone over that moment in my head more times than I can count. They haven’t heard a word of it.

There’s a bowl of soup in Eason Chan’s “Shall We Talk.” As a child, you don’t want it. Years later, you’re grown up and busy with work. The soup is still there in the song, and the time to sit together and talk has been slipping away. When I hear Lin Xi’s line about the weight of silence and the need to face it, I think about the words I brushed aside with a joke, and the things I’ve let go unspoken ever since. [Eason Chan’s “Shall We Talk”](https://music-tw.line.me/track/2530014001)

Next time I think of a joke, I want to hear the other person out first. When I’m angry, I can wait until I can explain what’s actually bothering me. Once I’ve thought it through, I can apologize if I owe an apology, and ask if there’s something I want to understand. I don’t want a moment’s amusement to hurt someone who’s been sincere with me. And if I’ve already said too much, I don’t want guilt to swallow the words I still need to say.

I made **Shall We Talk** to help me in those moments. Before I send the message, I can pause. After I’ve said something I regret, I can think about how to open the conversation again.

**Let’s talk.**

[简体中文](README.md) · [Download v1.0.2](https://github.com/Haolin-Jiang-912/shall-wetalk/releases/tag/v1.0.2)

## What it does

Shall We Talk is an Agent Skill for everyday conversations across languages. Give it a chat excerpt, a screenshot, or a meme you’re thinking of sending. It uses the messages and context you’ve provided to help you read the tone and decide what to say next. Its examples currently focus on Chinese conversations.

- **Check before you share.** See how the joke might land, whether someone shared something in confidence, or whether you should ask before forwarding it.
- **Read the tone in context.** Look at what a short reply, a sarcastic comment, or an emoji is responding to. The skill points to the words that support its reading.
- **Find a reply you’d actually send.** Get a line in your own voice when you need to decline, set a boundary, respond to something personal, or apologize for a joke that landed badly.
- **Practice when you want to.** Work through 12 fictional scenarios in six pairs and see how one change in context can change your answer.

## Install

1. Download and extract [shall-we-talk-v1.0.2.zip](https://github.com/Haolin-Jiang-912/shall-wetalk/releases/download/v1.0.2/shall-we-talk-v1.0.2.zip).
2. Move the entire `shall-we-talk` folder into your client’s skills directory. Keep `SKILL.md` and `references/` together. For Codex, use `.agents/skills/` in your home directory or in the project where you want to use it. [Codex Skills documentation](https://learn.chatgpt.com/docs/build-skills)
3. In Codex, invoke `$shall-we-talk` and attach or paste the messages you want help with.

In a regular chat, you can attach `SKILL.md` and ask the assistant to follow it. Include `references/paired-scenarios.md` if you want to work through the paired exercises.

## Try it

- “My friend sent this after I made a joke. Are they teasing back, or asking me to stop? Give me one natural reply.”
- “Can I forward this screenshot to our group? My teammate sent it to me privately.”
- “I think that came out harsher than I meant. Help me write a short apology.”
- “Give me a practice scenario and let me answer first.”

## Requirements

This is an instruction-only skill with no scripts to run. It uses messages and attachments you provide. Screenshots require a client that can read images. Its practice examples currently focus on Chinese conversations.
