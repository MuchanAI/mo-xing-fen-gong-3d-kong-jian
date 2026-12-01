# Stop Juggling AI Tools: 5 Seats, One Captain, and One Page of 3 Decisions a Day

> In one sentence: this is a 3D command cabin page where 5 AI models each do what they are best at, and you are the captain; assigning work, collecting it, and checking it follow one closed loop; no matter how much information comes in, you read one page a day with only 3 things that could change your decisions.
>
> Repo names: `mo-xing-fen-gong-3d-kong-jian` (English version) / `mo-xing-fen-gong-3d-kong-jian-zh` (Chinese version)

## What This Is

Imagine you have 5 AI helpers, each good at something different: one writes well, one reads long articles, one writes code, one makes pictures, and one is in charge of the whole crew. But then the questions start: who do I give this job to? How do I know the work I get back is right? I get six or seven briefings a day — which lines actually matter?

This page is the answer: a 3D command cabin with 4 tabs at the bottom. Tap one to switch:

1. **Seats & Jobs**: 5 AI models sit in their own seats, and each seat says in one sentence what it can do and what it cannot do. You are the captain, sitting in the middle.
2. **Assign-and-Check Loop**: assigning work is not one sentence, it is 5 steps: set the goal → assign → collect → check → hand back or send back for fixes. The page has a dispatch note you fill in and follow.
3. **Prediction Market**: see how likely people think something is to happen, so you can judge the odds instead of guessing.
4. **Subtraction Team**: after reading all your briefings for the day, it hands you one page with only 3 things that could change your decisions. The rest you skip.

**Who it is for**: anyone using two or three AI tools at once, drowning in information, and wanting each AI to do what it is best at. You do not need to know how to code. Just follow the steps below.

**First, an honest note (the full version is at the end)**: this page is a static page. The assign-and-check loop is a practice dispatch-note tool — it does not really call any AI model. Real assigning happens in your chat with the AI. The prediction market shows one static snapshot sample with a date on it, marked as expired when it is old. It is not live data. The subtraction team shows a first-issue sample, not an automatic feed. This README teaches you the method, not a ready-made automatic system.

## What It Can Do for You (5 Things)

1. **Stop wondering who to give a job to**: drafts go to DeepSeek, long reads go to Gemini, code goes to Codex, pictures go to Canva, and anything you are unsure about goes to Muse, the captain. Every seat says its job in one sentence.
2. **Work you send out comes back**: the 5-step loop only ends when the work is checked. If it is not good enough, it goes back for fixes. Nothing disappears into thin air.
3. **Risky actions never happen behind your back**: the loop has a hard rule — spending money, sending things out, deleting things, logging in, and paying are all written as "please do this yourself." The AI only prepares; it never does them.
4. **Stop guessing about the future**: before you bet on something, write down how likely you think it is, then look at the market's number, and score yourself when the answer comes out. Over time you learn how accurate you really are.
5. **Read one page a day**: no matter how many briefings arrive, the subtraction team hands you 3 things that could change your decisions. If nothing on that page changes a decision for a whole month in a row, you can stop that briefing.

## How We Built It (5 Building Blocks)

Building this page took 5 steps. Each step is one block. Stack them and you get the cabin:

**Step 1: Decide who lives here — 5 seats.**
Do not start with features. Start with people. Write down 5 seats: the captain (Muse), the writer (DeepSeek), the long reader (Gemini), the coder (Codex), and the designer (Canva). One sentence per seat: what it is best at. Once the seats are set, the shape of the page is set.

**Step 2: Build one small room — 4 tabs.**
First make a page that opens: 4 tabs at the bottom — Seats & Jobs, Assign-and-Check Loop, Prediction Market, Subtraction Team. Tapping a tab switches the view. That is the smallest working loop: open → see the seats → tap a tab. Get that working before adding anything else.

**Step 3: Copy one dispatch note for the loop.**
A dispatch note is a small slip of paper with 5 lines: who does it, what to do, when it is due, what counts as good enough, and who checks it. The loop on the page is the electronic version of that slip. Fill it in, copy it into your chat, and send it to the AI. Remember: this slip is for practice. It does not really call any model.

**Step 4: Put one sample in the prediction market and one in the subtraction team.**
The prediction market starts with one static snapshot: one event, one probability, one date, marked in red when it is expired. The subtraction team starts with one sample page: 3 things, each with one sentence on why it could change your decisions. Get the samples working first. Real automatic updates come later.

**Step 5: One screenshot a day, one fix at a time.**
Open the page, take a screenshot, and say one sentence: "this text is too small" or "this tab does not open." After it is fixed, open it and check. Then say the next sentence. Fix one thing at a time — if something breaks, you know which fix broke it.

> Where this method comes from: these 5 steps follow "the human-AI building method" — a screenshot is the shortest spec, say it in plain words not jargon, fix one thing at a time and check it, be honest (if there is no data, say there is no data, do not make one up), and cutting is harder than adding. The originals are in `docs/10-methodology.md` and `docs/13-reproduce.md`.

## Get Ready First (Prepare These 3 Things Before You Start)

**Why prepare first**: both routes below (the Muse route and the Codex route) need these things. Get them ready now so you do not get stuck halfway.

**1. An AI helper: Muse.**
Muse is Meta's AI helper. You use it by chatting — no coding needed.
- Mac: open your browser, go to https://ai.meta.com/muse/download/ , click download, install it, and open it. If you see a chat box, you did it right.
- Windows: there is no Windows app yet. Just open https://muse.ai in your browser and log in to chat.
- Phone: search the app store for "Muse from Meta", install it, and log in to chat.
- If a link does not open: search for the words "Muse from Meta", pick the official Meta result, and do not click ads.

**2. A second AI helper (only needed for the Codex route): Codex.**
Codex is OpenAI's coding helper. You use it in the terminal (the command line). Read these two things before installing, so you are not confused after:
- **It is not free.** The Codex command line does not work on the Free plan or the Go plan. You need Plus, Pro, Team, Edu, or Enterprise — or an API key that charges by use. If you are on a free account right now, it will get stuck at this step. That is normal, not your mistake. Upgrade first, or use the Muse route above and come back to the Codex route when you have a paid account.
- **Your computer needs Node.js 18 or newer.** Node.js is a program that lets your computer run web code. Open https://nodejs.org , click the big green "LTS" button (LTS means long-term support — the most stable version), and install it. To check it worked: open the terminal (on Mac, press Command + Space, type `Terminal`, press Enter; on Windows, press Win + R, type `cmd`, press Enter), type `node --version`, and press Enter. If you see a number starting with `v18` or bigger (for example `v24.22.1`), you did it right. If it says `node: command not found`, it did not install — install it again.

**3. Your own content: one job you want to hand out.**
You do not need anything else. Just think of one job you want an AI to do soon, for example "write the words for a reading club poster." Both routes below use this job as the example.

**One ordering rule (important)**: on the Codex route, the order is always — **log in first → then make the folder → then start building**. Do not start building before logging in. And never type `cd` inside the Codex chat box (`cd` is a terminal command, not something you say to the AI — it does nothing there).

---

## Muse Route, Step by Step (5 Steps, No Coding)

> How to read each step below: every step starts with "why," then says "where to click, what to type," and ends with "what you should see if it worked." Just follow along.

### Step A0: Open Muse and log in

**Why**: all the work happens in a Muse chat. You do not need any other software.
**Where to click**: open the Muse app or the website https://muse.ai . If you are not logged in, log in first (just follow what the page says).
**What you should see if it worked**: an empty chat box on the screen, with an input line at the bottom that says something like "Ask anything..."

### Step A1: Copy the text below, paste it into the chat box, and hit send

**Why**: this text is the "ask." It tells Muse what kind of command cabin you want. The more specific it is, the closer the result is to what you want.
**Where to click**: click the chat box, paste the whole text below, and hit send (usually the Enter key or the little arrow button next to it).

```
Please build me a "model dispatch command cabin" page. Write all content in English, in a minimal Apple style: white background, lots of empty space, thin type, restrained colors, nothing flashy.

The page is a 3D command cabin with 4 tabs at the bottom. Tapping a tab switches the content. Do not use expanding cards:
1. "Seats & Jobs": 5 seats in a row, each with a name and a one-sentence job. Muse is the captain, in charge of judgment, decisions, and final checks; DeepSeek does first drafts, deep thinking, English writing, and code; Gemini reads long articles, looks at pictures, and makes first drafts; Codex writes code; Canva does all design work. Use each company's real brand icon on the seats, not hand-drawn look-alikes. At the top of the page write: "You are the captain. 5 AIs, each in its seat."
2. "Assign-and-Check Loop": build a dispatch-note tool with 5 steps: set the goal → assign → collect → check → hand back or send back for fixes. The dispatch note has 5 lines to fill in: who does it, what to do, when it is due, what counts as good enough, and who checks it. After filling it in, one click makes a piece of text I can copy into a chat. Below it, write this red warning in plain words: "This tool is for practice only. It does not really call any AI model. Real assigning happens in chat. Spending money, sending things out, deleting things, logging in, and paying are always written as 'please do this yourself.' The AI only prepares — it never does them."
3. "Prediction Market": put in one static snapshot sample: one event (for example "Can Alex's reading club get 20 people next month?", labeled mock data), one probability (for example 62%, labeled mock data), one date (labeled mock data), and a red "expired" label in the style of "Data as of some date — expired." Do not present it as live data.
4. "Subtraction Team": put in one sample page titled "3 things today that could change your decisions," with 3 items below it, each with one sentence on why it could change a decision (use mock data, labeled mock data). Below that, add one small line: "How to check it works: count how many decisions change each week because of this page. If the count is 0 for a whole month in a row, stop that briefing."
5. On a phone held upright, the whole page should fit on one screen, with text big enough and buttons big enough to tap easily.
6. Write everything in plain words an 8-year-old can understand. The first time a technical word appears, explain it in plain words right there — for example, a "prompt" is "the message you send to the AI."

When you are done, tell me what you made. I will open it and look before I say the next sentence.
```

**What you should see if it worked**: Muse replies saying the page is ready, and gives you a link or a preview you can open. Open it. You should see 4 tabs at the bottom, and tapping one switches the view.

### Step A2: Open the page and tap all 4 tabs, one by one

**Why**: built does not mean built right. You only know by tapping it yourself.
**Where to click**: open the page Muse gave you. First tap "Seats & Jobs" and check all 5 seats are there. Then tap "Assign-and-Check Loop," fill in one dispatch note, hit generate, and check the copied text looks right. Then tap "Prediction Market" and check the snapshot has a date and a red expired label. Last, tap "Subtraction Team" and check there are exactly 3 things.
**What you should see if it worked**: all 4 tabs open, everything matches, no blank areas, no broken text.

### Step A3: Fix it in 3 rounds, one thing at a time

**Why**: the first version always has something that looks off. Three rounds of fixes make it smooth. But fix one thing at a time — if something breaks, you know which fix broke it.
**How**: each time, take a screenshot, send it to Muse, and say one sentence, for example "the text on the dispatch note is too small" or "the date on the prediction snapshot is hard to read." Wait for the fix, open it and check, then say the next sentence. Stop after 3 rounds. Do not keep fixing forever.
**What you should see if it worked**: open it after the fix — the one thing you mentioned looks better, and nothing else got worse.

### Step A4: Check it against this list

**Why**: this is the final check, so nothing gets missed.
**How**: open the page and go through it line by line:
- [ ] All 4 tabs are at the bottom, and tapping one switches the view
- [ ] All 5 seats are there, each job is clear in one sentence, and the icons are the real brand icons
- [ ] The dispatch note can be filled in, generated, and copied, and the red warning is there
- [ ] The prediction snapshot has an event, a probability, a date, and a red expired label, all labeled mock data
- [ ] The subtraction team has exactly 3 things, with the how-to-check line below
- [ ] On a phone held upright, the page fits on one screen and the text is big enough
- [ ] All mock data is labeled "mock data" — no real names, no real amounts, no real dates
**What you should see if it worked**: all 7 boxes ticked, and you are done. If one box fails, take a screenshot, send it to Muse, say clearly which box it is, and check again after the fix.

---

## Codex Route, Step by Step (5 Steps, in the Terminal)

> How to read each step below: every step starts with "why," then says "what to type, where to click," and ends with "what you should see if it worked."
>
> Important reminder: `cd`, `mkdir`, and other commands go in the **terminal**, not in the Codex chat box. Typing `cd` in the Codex chat box does nothing — it just treats it as words you said. The order is always: **log in first → then make the folder → then start Codex → then paste the ask**.

### Step B0: Install Codex and log in

**Why**: Codex is a coding helper that runs in the terminal. It only works after it is installed and you are logged in.
**Check this first**: if you are on the Codex Free plan or the Go plan, the command line will not work. You need Plus, Pro, Team, Edu, or Enterprise — or an API key that charges by use. If you are on a free account, it will get stuck here. That is normal, not your mistake. Upgrade first, or use the Muse route above and come back later.
**What to type**: open the terminal (on Mac, press Command + Space, type `Terminal`, press Enter; on Windows, press Win + R, type `cmd`, press Enter). Type one line at a time, pressing Enter after each:

```
npm install -g @openai/codex
```

This tells npm (the "shop command" that installs tools) to install Codex on your computer. When it finishes, type:

```
codex --version
```

**What you should see if it worked**: a version number on the screen, for example `codex-cli 0.164.0-alpha.9`. If it says `codex: command not found`, it did not install. Check that Node.js is version 18 or newer (type `node --version` — it must start with `v18` or bigger), then install it again.

Then log in. Type:

```
codex login
```

**Where to click**: after you press Enter, the browser opens a login page by itself. Log in with your ChatGPT account, then go back to the terminal.
**What you should see if it worked**: the terminal says you are logged in (it usually writes `Logged in` or just opens the Codex chat box). If the browser did not open by itself, look for a link in the terminal, copy it, and open it in your browser.

Finally, give it a health check. Type:

```
codex doctor
```

**What you should see if it worked**: it checks each item one by one and tells you if anything is wrong. All green ticks means healthy. If something has a red cross, follow the hint it gives you.

### Step B1: Make a folder, then go into it

**Why**: the code has to live in a folder. Make the folder first, then go into it, so Codex knows where to put things.
**On a Mac, type these two lines** (press Enter after each):

```
mkdir ~/Desktop/mo-xing-fen-gong
cd ~/Desktop/mo-xing-fen-gong
```

The first line makes a folder called `mo-xing-fen-gong` on your Desktop. The second line walks into it. `~` means "my home folder" — Mac understands it.

**On Windows, type these two lines**:

```
mkdir %USERPROFILE%\Desktop\mo-xing-fen-gong
cd %USERPROFILE%\Desktop\mo-xing-fen-gong
```

Same idea. Note: Windows does not understand `~`, so use `%USERPROFILE%` instead (it means "my home folder").

**What you should see if it worked**: after the second line, the text at the start of the terminal line changes to this folder's name or path — that means you are inside it. Type `pwd` (Mac) or `cd` with nothing after it (Windows) and press Enter: you should see the folder's full path, with `mo-xing-fen-gong` in it.

### Step B2: Start Codex

**Why**: the folder is ready. Now invite Codex in to do the work.
**What to type**: first make sure you are still inside that folder (look for `mo-xing-fen-gong` in the terminal line). Then type:

```
codex --skip-git-repo-check
```

**Why add `--skip-git-repo-check`**: it means "skip checking whether this is a code repo." This folder is brand new and is not a code repo yet, so without this Codex refuses to start. With it, everything is fine.
**What you should see if it worked**: the Codex chat box appears on the screen, with an input line at the bottom waiting for you to type. That means Codex is waiting for you to speak.

### Step B3: Copy the text below, paste it into the Codex chat box, and press Enter

**Why**: this text is the "ask." It tells Codex what kind of command cabin you want. The text below is the full version — you do not need to look at the Muse version. Each version stands on its own and works by itself.

```
Please build me a "model dispatch command cabin" page. Write all content in English, in a minimal Apple style: white background, lots of empty space, thin type, restrained colors, nothing flashy. Make only one file, index.html, with all the code in that one file, so double-clicking it in the browser opens it.

The page is a 3D command cabin with 4 tabs at the bottom. Tapping a tab switches the content. Do not use expanding cards:
1. "Seats & Jobs": 5 seats in a row, each with a name and a one-sentence job. Muse is the captain, in charge of judgment, decisions, and final checks; DeepSeek does first drafts, deep thinking, English writing, and code; Gemini reads long articles, looks at pictures, and makes first drafts; Codex writes code; Canva does all design work. Use each company's real brand icon on the seats, not hand-drawn look-alikes. At the top of the page write: "You are the captain. 5 AIs, each in its seat."
2. "Assign-and-Check Loop": build a dispatch-note tool with 5 steps: set the goal → assign → collect → check → hand back or send back for fixes. The dispatch note has 5 lines to fill in: who does it, what to do, when it is due, what counts as good enough, and who checks it. After filling it in, one click makes a piece of text I can copy into a chat. Below it, write this red warning in plain words: "This tool is for practice only. It does not really call any AI model. Real assigning happens in chat. Spending money, sending things out, deleting things, logging in, and paying are always written as 'please do this yourself.' The AI only prepares — it never does them."
3. "Prediction Market": put in one static snapshot sample: one event (for example "Can Alex's reading club get 20 people next month?", labeled mock data), one probability (for example 62%, labeled mock data), one date (labeled mock data), and a red "expired" label in the style of "Data as of some date — expired." Do not present it as live data.
4. "Subtraction Team": put in one sample page titled "3 things today that could change your decisions," with 3 items below it, each with one sentence on why it could change a decision (use mock data, labeled mock data). Below that, add one small line: "How to check it works: count how many decisions change each week because of this page. If the count is 0 for a whole month in a row, stop that briefing."
5. On a phone held upright, the whole page should fit on one screen, with text big enough and buttons big enough to tap easily.
6. Write everything in plain words an 8-year-old can understand. The first time a technical word appears, explain it in plain words right there — for example, a "prompt" is "the message you send to the AI."

When you are done, tell me where the file is. I will open it and look before I say the next sentence.
```

**Where to click**: click the input line in the Codex chat box, paste the whole text, and press Enter. Wait for Codex to finish. It will tell you the file is ready.
**What you should see if it worked**: Codex says it is done, and there is a new file called `index.html` in the folder. Type `ls` (Mac) or `dir` (Windows) and press Enter — you should see the words `index.html`. That means it worked.

### Step B4: Open the page and check it against the list

**Why**: built does not mean built right. Open it and look.
**Where to click**: open the folder (on Mac, open the `mo-xing-fen-gong` folder on your Desktop in Finder; on Windows, open it in File Explorer), find `index.html`, and double-click it. The browser opens the page.
**How**: go through the same checklist as the Muse route:
- [ ] All 4 tabs are at the bottom, and tapping one switches the view
- [ ] All 5 seats are there, each job is clear in one sentence, and the icons are the real brand icons
- [ ] The dispatch note can be filled in, generated, and copied, and the red warning is there
- [ ] The prediction snapshot has an event, a probability, a date, and a red expired label, all labeled mock data
- [ ] The subtraction team has exactly 3 things, with the how-to-check line below
- [ ] On a phone held upright, the page fits on one screen and the text is big enough
- [ ] All mock data is labeled "mock data" — no real names, no real amounts, no real dates
**What you should see if it worked**: all 7 boxes ticked, and you are done. If one box fails, go back to the Codex chat box, send it a screenshot, say clearly which box it is, and check again after the fix. Fix one thing at a time, and stop after 3 rounds.

---

## Make It Your Own

**Why change it**: the people, events, and numbers in the samples are mock data (fake, just for the example). Your own page should use your own things. But one hard rule comes first:

**Hard rule: only use mock data for examples. Never send your real homework, real projects, or real personal information to an AI.** No company names, no real names, no salaries, no real amounts, no real dates, no real health numbers. If you want an example, make one up and label it "mock data," like the ones below.

**How to change each of the 4 tabs**:

1. **Seats & Jobs**: swap the 5 seats for the tools you actually use. If you do not use Canva, replace that seat with the tool you use for pictures. If you use one more tool for reading papers, add a seat. Each seat still gets one sentence: what it is best at.
2. **Assign-and-Check Loop**: you do not need to change the format. Just fill in your own job. For example: "Who: DeepSeek. What: write the words for a reading club poster. Due: this Friday. Good enough: under 200 words, with the time and place. Checked by: me." Note: do not put real company names or real names in a dispatch note.
3. **Prediction Market**: change the event to something you care about. Write down your own guess first, then look up the market's number. Remember: bet first, look second, score yourself when the answer comes out. Do not just copy the market's number.
4. **Subtraction Team**: list the briefings you read every day, and keep only 3 things that could change your decisions. Use the same check: count each week how many decisions changed because of this page. If the count is 0 for a whole month in a row, stop that briefing.

**How to clean real things into fake examples** (this is called "removing personal details"): change a real name to "Alex" (labeled mock data), change a real amount to "100 dollars" (labeled mock data), change a real date to "some date" (labeled mock data). Clean it first, then send it to the AI.

## Publish to GitHub (Do This Once)

**Why do this step**: up to now, your page only lives on your own computer. Put it on GitHub and anyone can open the link and see it, and it stays there. You only do this once.

> One GitHub limit first: Muse's GitHub connection cannot create a new repo by itself — it will say you do not have permission. So step 1 below must be done by you on the website: make an empty repo first, then add it to the permission list, and Muse can push to it.

### Step 1: Make an empty repo on the website

**Where to click**: open your browser, go to https://github.com , and log in. Click the `+` at the top right, then click `New repository`.
**What to type**: in the repo name box, type `mo-xing-fen-gong-3d-kong-jian` (if you built the Chinese version, type `mo-xing-fen-gong-3d-kong-jian-zh`). Below that, choose `Public` (it means other people can see it). **Do not tick "Add a README"** — you want a completely empty repo.
**Where to click**: click the green `Create repository` button at the bottom.
**What you should see if it worked**: the page jumps to your new repo, showing `Quick setup` at the top and a list of git commands below it. That means the empty repo is ready.

### Step 2: Add this repo to Muse's GitHub permission list

**Why**: Muse's GitHub connection can only push to repos you have already allowed. A new repo has to be added to the allowed list first.
**Where to click**: open Muse's GitHub app install page (find the GitHub connection in Muse's settings, or open GitHub's app permission page directly), find the `mo-xing-fen-gong-3d-kong-jian` repo you just made in the list, tick it, and save.
**What you should see if it worked**: this repo now shows up in the allowed list.

### Step 3: Pack your files on your own computer

**Why**: your files have to be "packed" into a version before they can be pushed.
**What to type**: open the terminal and go into your folder (the one you made in step B1). Type one line at a time, pressing Enter after each:

```
git init
git add .
git commit -m "first version"
```

The first line means "start a code repo here." The second means "put every file in this folder on the packing list." The third means "pack them into a version called first version."
**What you should see if it worked**: after the third line, a few lines appear saying some files were created, with no errors.

### Step 4: Push the package to GitHub

**What to type**: still in the same terminal, one line at a time:

```
git remote add origin https://github.com/your-username/mo-xing-fen-gong-3d-kong-jian.git
git branch -M main
git push -u origin main
```

The first line means "connect this folder to the empty repo on the website." Replace `your-username` with your own GitHub username (the name you log in with). The second line means "call the main branch `main`." The third means "push it up."
**What you should see if it worked**: after the last line, the screen ends with something like `Branch 'main' set up to track...` and no errors. Refresh your repo page in the browser — if you can see a file called `README.md`, it worked.

### Step 5: Turn on GitHub Pages, wait a minute or two, and open the link to check

**Why**: pushing only stores the files. Turning on Pages (GitHub's free web space) turns them into a web link other people can open.
**Where to click**: on your repo page, click `Settings`, then find `Pages` on the left and click it. Where it says `Branch`, choose `main`, and click `Save`.
**What you should see if it worked**: wait a minute or two, then open `https://your-username.github.io/mo-xing-fen-gong-3d-kong-jian/` (again, replace `your-username` with your own name). If you can see the README content, it worked. If it says 404 (page not found), wait two more minutes and refresh — Pages takes a little while the first time.

## When You Get Stuck

**1. `node --version` says `command not found`.**
That means Node.js is not on the computer, or the install did not take effect. Go to https://nodejs.org , click the green LTS button, and install it again. Then close the terminal, open it again, and try once more.

**2. `npm install -g @openai/codex` says `EACCES`, not enough permission.**
That means npm is not allowed to write into the system folder. Do not force it with `sudo` — that can mess up permissions. Fix it by installing the LTS version from the Node.js website again (it repairs permissions), or search "how to fix npm EACCES" and follow the official docs.

**3. `codex --version` says `command not found`.**
That means Codex did not install. First type `node --version` to check Node.js is version 18 or newer, then run `npm install -g @openai/codex` again.

**4. After `codex login`, the browser did not open, or nothing happens after logging in.**
Look for a link in the terminal, copy it, and open it in your browser to log in. Then go back to the terminal and press Enter. If it still does nothing, close the terminal, open it again, and run `codex login` once more.

**5. Typing `cd some-folder` in the Codex chat box does nothing or gives an error.**
That is normal: `cd` is a terminal command, not something you say to the AI. The chat box only understands plain words. The right way: close Codex (press Ctrl + C twice), use `cd` in the terminal to go into the folder, then start Codex again with `codex --skip-git-repo-check`.

**6. The GitHub Pages link says 404.**
Wait two minutes and refresh — Pages takes a while the first time. If it is still 404, check two things: did you choose `main` for the Branch in Pages? And did the `git push` step really work — can you see the `README.md` file on your repo page?

**7. The page Muse gave you does not open, or a tab does nothing when tapped.**
Take a screenshot, send it to Muse, and say clearly which tab it is. Let it fix that one thing, then open it and check. One thing at a time.

## Honest Statement

- This README shares the **method**: the way of working, the steps, the prompt templates, and the notes on what went wrong. It is not one-click deployable code. You have to follow the steps one by one — and if you follow them, you can build it.
- The assign-and-check loop on the page is a **practice dispatch-note tool**. It does not really call any AI model. Real assigning happens in your chat with the AI.
- The prediction market shows a **static snapshot sample with a date on it**, marked as expired when it is old. It is not live data. For live numbers, connect your own data source.
- The subtraction team shows a **first-issue sample**, not an automatic feed. That one page a day has to be written by you (or your AI helper) after reading the briefings.
- Every example uses clearly labeled **mock data** (for example "Alex," "62%," "some date"). No real names, no real amounts, no real dates, no real health numbers appear anywhere.
- This project is open source under the MIT license. You are free to use it and change it.

## Glossary (Every New Word, Explained Where You First Meet It)

- **Repo (repository)**: a folder on the internet for one project. Every project on GitHub is a repo.
- **Branch**: a version line inside a repo. We only use the main branch, called `main` — that just means "the current version."
- **GitHub Pages**: free web space from GitHub. Things you push there become a link anyone can open.
- **Node.js**: a program that lets your computer run web code. Install it before Codex. Version 18 or newer.
- **npm**: the "shop command" that comes with Node.js. `npm install -g @openai/codex` means "go to the shop and install Codex on this computer."
- **Prompt**: the message you send to the AI. The more specific it is, the better the result.
- **Terminal**: a small window on your computer (on Mac it is white with black text by default) where you type commands and press Enter to make the computer do things.
- **Dispatch note**: a small slip of paper that says "who does it, what to do, when it is due, what counts as good enough, who checks it." Assigning work runs on this slip.
