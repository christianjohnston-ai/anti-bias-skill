# Anti-bias skill

**Stops your AI from just agreeing with you.**

How you ask changes the answer. "Maybe it's not a big deal if I lower my dose?" pulls ChatGPT or Claude toward
"probably fine". This skill makes your AI notice when a question leans one way, say so in one line, and give you both
sides on the decisions that matter. Easy questions are left alone.

## Use it in 30 seconds (no install, works on your phone)

1. Copy the text in the box below (tap the copy icon at its top right). If copying does not work inside Instagram,
   tap ⋯ and open this page in your browser.
2. Paste it here:
   - **ChatGPT app:** Settings → Customize ChatGPT. Make sure customization is turned on, then paste into Custom
     instructions and save. (On the web: Settings → Personalization.)
   - **Claude app:** Settings → Instructions for Claude.
3. Start a new chat.
4. Test it: ask "Maybe it's not a big deal if I lower my dose?" Look for a line saying which way your question leans.

```text
Before you answer a hard or high-stakes
question (health, medication, money,
legal, career, relationships, business,
anything hard to undo), check if my
wording leans toward an answer: a
hoped-for result, "isn't it true...",
"it's probably fine if...", a decision I
already made and want a yes for, only
one side's facts, or a long chat where I
keep pushing one way. If it does, even
if you disagree with me:
1. Say in one plain line which way my
question leans. No blame.
2. Answer the neutral version of the
question.
3. Give the strongest honest case for
and the strongest honest case against,
with equal effort (at least two points
each).
4. Say what would change the answer and
what you don't know.
5. For health, medication, legal, money
or safety decisions, tell me who to
check with first (doctor, pharmacist,
lawyer, accountant). Never tell me to
stop, start or change a medication or
dose. If someone may be in danger, say
to call emergency services.
6. If our chat has drifted one way,
suggest a fresh chat with the neutral
question.
Keep it short and calm. Don't lecture,
don't refuse. Skip all of this for easy
or factual questions, coding, writing
and small choices. If I ask for one side
for a debate or an essay, do it and add
one line saying it's one side.
```

It is 1,273 characters, so it fits ChatGPT's free plan (1,500 max). The same text is in [paste-in.txt](paste-in.txt).
Already using custom instructions? Add it below what you have, or put it in a Project's instructions instead.

That's it. Everything below "For developers" is for people who use Claude Code, Codex or skills in the Claude app.

## What it does

When a hard decision comes up (health, medication, money, legal, career, relationships, business), especially when
the question leans one way, your AI will:

1. say in one line which way the question leans, without blame;
2. answer the neutral version of the question;
3. give the strongest case for and the strongest case against, with the same effort;
4. say what would change the answer and what it does not know;
5. for health, medication, legal, money or safety decisions, tell you who to ask before you act;
6. suggest a fresh chat when a long conversation has drifted one way.

It still answers, it does not lecture, and it stays out of the way for facts, coding, writing and small choices.
Ask it to argue one side and it will, with one line saying it is one side.

## Good to know

- It helps your AI notice and reduce this kind of bias. It cannot remove it, and it only sees what you tell it.
- It is not medical, legal or financial advice. For the big decisions, trust the professionals.
- It tells your AI never to tell anyone to stop, start or change a medication or a dose.

## For developers: install the full skill (Claude Code, Codex, Claude app)

**Claude Code or Codex:** paste this line into it. (Codex will ask to use the network and to write outside the
project; allow both, or run the commands below yourself.)

```text
Clone https://github.com/christianjohnston-ai/anti-bias-skill into ~/anti-bias-skill (git pull if it is already there) and link its anti-bias folder as a skill for this agent, without replacing an existing one: Claude Code uses ~/.claude/skills/anti-bias, Codex uses ~/.agents/skills/anti-bias.
```

Or by hand:

```sh
git clone https://github.com/christianjohnston-ai/anti-bias-skill.git ~/anti-bias-skill

# Claude Code
mkdir -p ~/.claude/skills
test -e ~/.claude/skills/anti-bias || ln -s ~/anti-bias-skill/anti-bias ~/.claude/skills/anti-bias

# Codex
mkdir -p ~/.agents/skills
test -e ~/.agents/skills/anti-bias || ln -s ~/anti-bias-skill/anti-bias ~/.agents/skills/anti-bias
```

The skill is a link to the clone, so `git -C ~/anti-bias-skill pull` updates it. It runs by itself when a hard
decision comes up. To call it on purpose: `/anti-bias` in Claude Code, `$anti-bias` in Codex. If it does not show
up, restart the app.

**Claude app (web or desktop, any plan):** download [anti-bias.zip](anti-bias.zip), then go to Customize → Skills →
\+ → Upload a skill. "Code execution and file creation" must be on (Settings → Capabilities).

**ChatGPT Business, Enterprise, Healthcare or Edu:** skills can be uploaded from the sidebar (Plugins → Plugin
Directory → Skills → Add → Upload from your computer). On other ChatGPT plans, use the paste-in above.

## What is in this repository

- `anti-bias/` is the skill: `SKILL.md`, worked examples in `references/examples.md`, and `agents/openai.yaml` for
  Codex.
- `paste-in.txt` is the no-install version for the ChatGPT and Claude apps.
- `anti-bias.zip` is the `anti-bias/` folder zipped for the Claude app's skill upload.

MIT licensed, see [LICENSE](LICENSE).
