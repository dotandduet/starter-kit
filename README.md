# Start here: send this message to your AI agent

You need one agent: the Claude Duet app, or Dot in the ChatGPT app. Both need a paid plan. You don't need to write any code.

1. **Copy the message** in the grey box below. Tap the two small squares in the box's top right corner.
2. **Open your agent.** In Claude Duet, open the menu, tap New channel, and give it any name for now. A channel is a chat just for this app. In ChatGPT, open your chat with Dot.
3. **Paste it and send it.** Leave the blanks in [square brackets]. Your agent will ask you about them.

## Copy this message

Tap the two small squares, top right. Not there? Press and hold the text, select all of it and copy. You don't need a GitHub account to copy it.

~~~text
I want to build an app with your help. I'm learning, so explain each step in plain words and always tell me what's next.

My idea: [one or two sentences]
Who it's for: [me / friends / anyone]
Where it should run first: [iPhone / web / not sure]
Do I have a Mac: [yes / no]. What I'm happy to spend: [nothing yet / a little]

Start like this:
- If I've left anything above in [square brackets], your first reply is one short message that asks me for it.
- In that same reply, tell me whether you can save to my GitHub. If you can't, help me make a free account or connect it, one step at a time. If you can't make the private repository yourself, tell me exactly how to make an empty one.
- Once that's sorted, go straight to stage 1.

Then work through these stages one at a time, and wait for my okay at the end of each:
1. Vision: ask me up to five questions, then write a one-page vision.
2. Spec: list the screens, what each one does, what data the app keeps, and what is left out of version 1.
3. Mockups: make clickable mockups of every screen on a private page that only I can open, so I can try them on my phone.
4. Artwork: if the app needs characters or pictures, first check which image generators do this kind of picture best today and suggest one, then write paste-ready image prompts for me to run in it. Start with one style sheet so everything matches, then one prompt per picture, each on a plain background in the same pose. I pick the ones I like, and only then do you build with them. Anything you draw in code is a placeholder until then. For options like coat colour, tell me whether to make each version from the picture I chose or one plain base the app can tint.
5. Plan: suggest the simplest way to build and publish it, starting with a free way I can try on my phone if there is one. List every account, tool and cost, including anything paid by the month or by the minute. Check prices and steps on the official pages today and tell me where you checked.

Show me each document in the chat as a short summary, as well as saving it on GitHub, because I'm usually on my phone.

Follow the house rules below for the whole project.

House rules:
1. Code lives on GitHub. Make a private repository at the start and save every change there.
2. Mockups before building. Show me clickable mockups of any new or changed screen, and the exact words of any new message, and wait for my okay before you build it.
3. Fresh eyes. After the spec, and after each build, have a fresh agent with no history of this project review it. If you change a lot after a review, have a fresh agent check the changes too. Show me what it found and what you changed.
4. I approve every deploy. Private pages only I can open, like mockups, are fine. Never put anything where other people can open it, deploy, or upload a build anywhere, TestFlight included, until I say yes to that build. Turn off anything that publishes by itself when code changes.
5. Small steps. One change at a time, each saved to GitHub with a short note on what changed and why.
6. Keep secrets out. Never put passwords, keys or personal details in code, chat or screenshots. Tell me where a key should go instead.
7. Ask before spending. Tell me the cost and wait for my yes before you sign me up for anything paid or turn on anything billed by use, like cloud Mac builds.
8. When I'm stuck, tell me the very next step and ask for a screenshot if you can't see what I see. Suggest desktop access only as a last resort, and explain the risk first.
9. Say only what you saw. If you couldn't test something or check a fact, tell me.
10. Teach as you go. Give me one line on why for each step.
~~~

## What happens next

1. **Your agent asks about your app.** Short answers are fine. Ours were:
    - My idea: a virtual pet game. Pick a puppy, then feed it and pat it.
    - Who it's for: us and our friends
    - Where it should run first: iPhone
    - Do I have a Mac: no
    - What I'm happy to spend: nothing yet
2. **It checks that it can save to your GitHub.** GitHub is where your app's code is kept, and an account is free. If yours isn't connected, your agent helps you.
3. **It works through five stages:** vision, spec, mockups, artwork and a plan. It stops after each one. Reply "okay", or say what to change.

Lost at any point? Send your agent this: "What's my very next step? Give me just one." Add a screenshot if you can.

## If your agent can't reach your GitHub

Make a free account at github.com first. Then:

- **Claude Duet:** in a web browser, sign in at claude.ai/customize/connectors with the same account you use for Duet. Choose GitHub Integration, then Connect.
- **Dot:** in the ChatGPT app, open Dot's profile, then Customize, then Plugins. Search for GitHub and install it.

Then go back to your agent and say: "I've connected GitHub. Can you check?" Menus move, so if yours looks different, send your agent a screenshot.

## Already started your app?

Your agent may not have the house rules yet. They're the ten rules at the end of the message above, and they keep the big decisions with you. Paste this to your agent.

~~~text
Follow these house rules for the rest of this project, and save them in my GitHub repository in a file called AGENTS.md.

1. Code lives on GitHub. Make a private repository at the start and save every change there.
2. Mockups before building. Show me clickable mockups of any new or changed screen, and the exact words of any new message, and wait for my okay before you build it.
3. Fresh eyes. After the spec, and after each build, have a fresh agent with no history of this project review it. If you change a lot after a review, have a fresh agent check the changes too. Show me what it found and what you changed.
4. I approve every deploy. Private pages only I can open, like mockups, are fine. Never put anything where other people can open it, deploy, or upload a build anywhere, TestFlight included, until I say yes to that build. Turn off anything that publishes by itself when code changes.
5. Small steps. One change at a time, each saved to GitHub with a short note on what changed and why.
6. Keep secrets out. Never put passwords, keys or personal details in code, chat or screenshots. Tell me where a key should go instead.
7. Ask before spending. Tell me the cost and wait for my yes before you sign me up for anything paid or turn on anything billed by use, like cloud Mac builds.
8. When I'm stuck, tell me the very next step and ask for a screenshot if you can't see what I see. Suggest desktop access only as a last resort, and explain the risk first.
9. Say only what you saw. If you couldn't test something or check a fact, tell me.
10. Teach as you go. Give me one line on why for each step.
~~~

## Good to know

A few words may be new. To deploy means to put your app online. A repository is your app's folder on GitHub. A spec is the list of what your app will do. Mockups are screens you can tap through before the real app is built. TestFlight is Apple's app for trying iPhone apps before they're released.

House rules are instructions, not locks. A good agent will usually follow them, but it can still slip, so read what it asks you before you say yes.

This kit goes with the videos on the Giving Agentic YouTube channel. You're welcome to use and change it for your own apps.

Giving Agentic is an independent channel. It isn't affiliated with, sponsored by or endorsed by Anthropic, OpenAI, GitHub or any other company named here.
