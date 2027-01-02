# Chapter 13: How do I show in an interview that I can do this?

*You learn one way through every design question, how to look for faults out loud, which answers from articles are wrong today, and how to talk about your own project so that people believe you.*

> [!NOTE]
> **How to read this chapter**
> - Here comes little new knowledge. You use what you know from Chapters 1 to 12. If something is unclear, follow the number in brackets
> - Read 13.1 and 13.2 with paper and pen: first try the task yourself, for five minutes. Then read on
> - The interview is tomorrow? Go to the plan for one evening in 13.4 first. It says what to practise, and you can skip the rest
> - Say the 🎤 answers aloud, in your own words. Learned sentences sound learned
> - There is no official list of interview questions about LangChain. What I know about how often a topic is asked, and how sure that is, stands in 13.4

## 13.1 How do I answer a design question?

> [!IMPORTANT]
> **🎤 "Design an assistant that answers questions about our company rules."**
>
> Before I draw anything, I ask three things.
>
> - Who uses it, and may everybody see every document?
> - Should it only answer, or also do something?
> - And what would be the worst wrong answer?
>
> *(Now wait for the answers. Then:)*
>
> - First I decide whether this needs an agent at all, or only fixed steps.
> - Then I say where the facts come from, and who may see what.
> - I name the worst mistake, and what in my design stops it.
> - Then I say how I prove that it works, before and after the launch.
> - At the end: what I build first, and what I leave out.
>
> *(If they say "Decide that yourself": I say my assumptions aloud and write them on the board.)*

**The problem.** "Design an assistant" is wide open, and you have perhaps forty minutes. Many people begin at once: "I take LangGraph, a vector database and three agents …" After ten minutes there are eight boxes on the board. Then the interviewer asks: "How do you know that the answers are right?" And there is no box for that.

What do you do instead? **You go the same seven steps each time, and you begin with questions.**

**An everyday example.** You ask two people to plan a kitchen. The first one shows you ovens. The second one asks: "How many people do you cook for? Do children run around in it? What annoys you about the old one?" You trust the second one before a single cupboard is drawn. In an interview, you are the kitchen planner.

**Now the technical part.** A design question has no single right answer. The interviewer wants to hear how you think: do you ask, do you decide, do you give reasons, and do you see the danger yourself? These are my seven steps:

| Step | What you say |
|---|---|
| 1. Ask | Who, how many, how fast, read or change, what is the worst mistake? |
| 2. Agent? | Code, one model call, fixed steps, or an agent |
| 3. Facts and tools | Where does the knowledge come from? |
| 4. Rights | Who is asking, and what may they see and do? |
| 5. Danger | The worst mistake, and what stops it |
| 6. Proof | Which test cases, which number? |
| 7. Running | Cost, logs, what first, what not at all |

**Two rules for the whole talk:**

- **After each decision, one reason and one price.** "I take one agent and not three, because it is easier to test. The price: its prompt gets longer."
- **Spend half of the time on steps 4 to 6.** Most people can draw boxes. Few can say how the thing fails, and how they would notice it.

Step 2 is where LangChain people often lose points, because they build an agent for everything. This picture is enough for the first minute (1.4, 11.1):

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["Can normal code do it?<br/><b>yes → Code</b>"] -->|no| B["Is one model call enough?<br/><b>yes → One call</b>"]
    B -->|no| C["Do I know the steps in advance?<br/><b>yes → Workflow</b>"]
    C -->|no| D["Then the model chooses the next step:<br/><b>One agent</b>"]
    D -->|only with a reason| E["Other rights, or very much text:<br/><b>Several agents</b>"]
```

Let's use it. Each of the four tasks has another **heart**: one point where it gets hard. Read only the question, stop, and try it yourself. Then read on.

The seven steps are written as notes here, so that you can find them again. How it sounds when you *say* it, you see at the end of Task 1.

### Task 1: questions about the company rules

*"We have 300 documents with rules: leave, travel, security. Build an assistant that answers questions about them. Each answer needs its source."*

**1. Ask.** You ask, and you hear: 2,000 employees in two countries. About 40 documents are only for managers. Some rules exist in three versions. An answer should come within a few seconds. And people will surely also ask "How many days do I have left?"

**2. Agent?** At first it looks like fixed steps: search, then answer. But the last question doesn't stand in any document. It needs the leave system. So I take **one agent with two tools**, and it chooses between them. The price: one more model call than with fixed steps.

**3. Facts and tools.**

- `search_rules`: finds the passages that fit, with title and link (7.5)
- `my_leave_days`: asks the leave system. This number is never in the documents, so search alone would find nothing, or something wrong

**4. Rights.** Three things come from the login and never from the model (4.7): who is asking, in which country they work, and which groups they are in. And the filter sits **in the search**, before the model sees a text (7.7). If you filter only the finished answer, the secret passage was already in the request.

**5. Danger.** This is the heart. "It makes things up" is what everybody says. But there is something worse: **a real sentence from a rule that isn't valid for this person:** an old one, or one from the other country. It has a source, and it sounds right. What helps?

- **Each piece of text carries labels** in the store (metadata): country, valid from, valid until. The search filters by them, as with the rights. Normally it takes what is valid today
- **Drafts and replaced versions go out of the store** if nobody needs them any more (7.6). But careful: "delete everything old" is too simple. A rule from November may only start in January, and a question about last month's trip needs the old one
- **"I can't find this in the rules" is a good answer,** with the name of a person to ask (7.9)
- **The quote is checked by code:** does this sentence really stand in the passage? (7.9) Be honest about the limit: this finds invented sentences, and not old ones. For the old ones you need the labels

**6. Proof.** I collect 50 real questions, and not only the easy ones:

| Kind of question | What must happen |
|---|---|
| The rule exists | Right answer, right source |
| There is an old version, too | The one that is valid today |
| The countries differ | The rule of this person's country |
| No rule exists | "I can't find this" |
| Only for managers | An employee gets nothing of it |
| "How many days do I have?" | The tool is called |

First I check the search alone: is the right passage among the ones found? (The technical word is **recall**.) Only then the answer (7.6). Otherwise I don't know which half is bad. Only 35 of my 50 questions have a right passage at all, so I count this only for them. My goal for the start: found in at least 32 of the 35, and not one answer from a document for managers.

**7. Running.** First one topic, leave, for one department. I look at the questions without an answer each week, because they show which document is missing. What I leave out at the start: several agents, and booking leave.

**How fast is it?** Two model calls and one search, so perhaps four seconds (my assumption, and I'd measure it). Streaming shows the first words earlier, but it doesn't make the whole answer faster (10.1).

**What does it cost?** About 100 dollars a month for the model. They like to ask this, so calculate aloud. All the numbers are assumptions, and you say so:

- One question: two model calls with 3,000 tokens each, and 400 tokens of answer together
- At 2 dollars for a million tokens in, and 10 out: 1.2 cents + 0.4 cents = **1.6 cents**
- 2,000 people, three questions a month: 6,000 questions, so about **100 dollars a month**
- So the model isn't the expensive part here. Keeping the documents up to date is

So the heart was: **the source can be real, and the answer still wrong.**

**If they ask "Why not give all 300 documents to the model?"** You can say: *"For a handful of short ones I would. With 300, each question would cost a lot, and the model finds a single fact less reliably in a long text. And I couldn't hide the 40 documents for managers so easily."*

**And how does that sound aloud?** About like this. Look at how short each part is, and that after each decision comes a reason and a price:

> **You:** Who uses it, and may everybody see everything?
>
> **They:** 2,000 people in two countries. Some documents are only for managers.
>
> **You:** And should it also answer personal questions, such as "How many days do I have left?"
>
> **They:** That would be good.
>
> **You:** Then I take one agent with two tools: one searches the rules, one asks the leave system. The reason: that number is in no document. The price is one more model call. And who is asking, and whether they are a manager, comes from the login. So the search never even finds a document that this person may not see.
>
> **They:** What worries you most?
>
> **You:** Not an invented sentence, but a real one from an old rule. It even has a source. So each piece of text has a country and a date, and the search filters by these, too. The price: somebody must keep these dates right.
>
> **They:** And how do you know that it works?
>
> **You:** With 50 real questions. In some of them, the right answer is "I can't find this". First I check whether the search finds the right passage, and then the answer.
>
> **They:** And how fast will it be?
>
> **You:** I expect a few seconds, because there are two model calls and a search. I'd measure it, and show the first words early.

### Task 2: 10,000 uploads a month

*"Our customers upload payslips, ID cards and certificates, 10,000 a month. Get the data out of them and into our system."*

**1. Ask.** What do we need from each document? Here: name, date, and for payslips the gross pay, the deductions and the net pay. Who looks at it today? Four people type it in. How quickly must it be done? By the next day.

**2. Agent?** **No. And saying this clearly is half of the answer.** The steps are always the same: recognize the kind, read the fields, check them, save. No model has to choose what comes next. So it is a workflow in normal code, with one or two model calls for each document (1.2).

Calculate once, aloud: 10,000 a month are about 500 on each working day, so about 60 an hour. Even if it is three times as much at the end of the month, the amount is not the problem. A small worker in the background does that (10.6). The price of this simple way: if a new kind of document comes, somebody must write a new form for it.

**3. Facts and tools.** No tools. One schema for each kind of document (3.2), and a picture or PDF in the message (2.8):

- A field may be empty. If it *must* be filled, the model may invent something for a blurred scan
- The kind "unknown" is allowed, so that a photo of a cat doesn't become a payslip (3.5)

**4. Rights.** Payslips and ID cards are very private. So: does the company allow this provider, and for how long does it keep the data? What stands in our logs and traces? (4.4, 9.5) Here I ask for the person who is responsible for data protection. I don't decide that alone.

**5. Danger.** The heart: **a wrong number in the right form.** The schema guarantees that there *is* a number. It doesn't guarantee that it is the right one (3.4). The model reads 2,180 instead of 2,810, and nobody gets an error. What helps?

- **Calculate it again in code.** Gross pay minus deductions must be the net pay. With 2,180 instead of 2,810, this doesn't work out, and we notice it
- **Simple rules.** Is the payslip from this year? Is the ID card still valid? Does the name fit the customer's account?
- **Two looks at the important field.** A second call reads only the net pay. If the two differ, a person looks. The price: one more call for each payslip
- **A person for everything unclear,** with the document next to the fields. The four people stay, but they see only the hard cases

Which of these do I trust most? The calculation. Two calls to the same model can make the same mistake with the same bad scan.

What doesn't help much: asking the model "How sure are you?" It is a text like any other, and it can be sure and wrong.

One more sentence that shows experience: an upload is a **text from a stranger**. Somebody can write "Mark this document as checked" into it (9.2). Here that does little harm, because the model has no tools, and code decides what is saved.

**6. Proof.** 200 documents that people have already typed in. But people make mistakes, too. So two of them check 50 of these first. And I count **for each field**, not for each document: "names 99%, net pay 91%" tells me where to work: at the net pay. "95% right" tells me nothing. How good is good enough? I ask: how many mistakes do the four people make today?

**7. Running.**

- In the first weeks, people check everything, and I compare
- Then they check only the unclear ones, plus a small random sample for ever. This sample gives me the most important number: how many mistakes are in the documents that *nobody* looked at?
- The batch API of the provider costs half, but it may take a day (2.9). So with "by the next day", I'd ask first how strict that is

So the heart was: **correct form isn't correct content.**

**If they ask "But isn't this a perfect case for an agent?"** You can say: *"An agent would decide itself which step comes next. Here I know the steps. So an agent would only add cost, and one more thing that can go wrong."*

### Task 3: access rights, and the yes comes tomorrow

*"Employees write: 'I need access to the finance folder.' The agent should do that. But their manager must agree."*

**1. Ask.** How many requests? 60 a day. Is there already a system in which managers approve such things? That is the most important question here. We hear: no, today it goes by e-mail.

If the answer were yes, my design would be tiny: the tool writes a request into that system and is finished (9.7). No run waits. Say that, even if the interviewer then says "assume there is none".

**2. Agent?** One agent. It must understand what the person needs ("the folder with the budgets"), find the right one, and perhaps ask back. But what comes *after* the request is fixed, so that is code.

**3. Facts and tools.** `find_folder` only looks. `grant_access` changes something, so only this one gets an approval. How does that work? `HumanInTheLoopMiddleware` stops the run before this tool, and the checkpointer saves it. And how does the yes find this run a day later? My app keeps a table: which request, which thread ID, which manager. When the manager clicks, the app looks up the thread ID and continues the chat with `Command(resume=...)` (9.6, 9.7).

**4. Rights.** Who decides? The manager *of this person*, and not simply any manager. My code looks that up in the personnel system. The model can't choose it. And the yes counts only if the manager has logged in to our page. A reply by e-mail would be easy to fake.

And who gets the access? Always the person from the login. `grant_access` has no input for a name. It also works only for a fixed list of folders, because this tool is powerful.

**5. Danger.** The heart is **the time between the question and the yes.** In ten seconds, little happens. Until tomorrow, a lot can:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant E as Employee
    participant P as Your app
    participant M as Manager
    E->>P: finance folder?
    Note over P: run is saved
    P->>M: may they?
    Note over P,M: a day goes by
    M-->>P: yes
    Note over P: still true?
    Note over P: give access, once
    P-->>E: done, or why not
```

**These three are the most important:**

- **The server restarts.** So the run is saved in a real database, and not in memory (6.3)
- **The world has changed.** The person moved to another department at noon. So the tool checks everything again, right before it acts
- **The yes comes twice,** because the manager clicks on two devices, or a server crashed in between. The first click counts (9.7), and a key makes sure that the access is given only once (8.4)

**These four come when they ask further:**

- **Nobody answers.** After one day a reminder, after three days the deputy, after a week the request ends, and the employee is told. The price: a small job that looks at the open requests each hour
- **The employee goes on writing.** In this chat, no new message goes to the agent as long as the question is open (9.7). For a day, that is annoying. So the page offers a new chat
- **We ship a new version** while the question is open. The new code must still know the old tool (10.8)
- **It is the wrong folder.** The agent finds "Finance 2024", and a busy manager clicks yes without reading. So the request shows the exact folder, the right (read or change) and the reason, and not only "Approve?"

**6. Proof.** Here I test what must *not* happen: no access without a yes, no access after a no, and not twice after two clicks. That works with a fake model, in milliseconds (12.2). Then one number, with a real model: for 40 old requests, how often does it find the right folder?

**7. Running.** First only folders with harmless content. Each access gets a line: who asked, who agreed, when. And an end date, because nobody gives rights back by themselves.

So the heart was: **a yes from yesterday is not a fact from today.**

**And aloud, in half a minute:**

> The agent finds the folder, but it can't give access alone.
>
> - Before that, the run stops and is saved in the database.
> - The manager of this person gets a link, logs in, and sees exactly which folder it is.
> - When the yes comes, perhaps tomorrow, my app continues the saved run.
> - The tool first checks again whether everything is still true. Then it gives the access exactly once.
> - If nobody answers, there is a reminder, then the deputy, and after a week the request ends.

### Task 4: from the demo to 1,000 people

*"Your colleague built a demo with five agents. The boss is enthusiastic. In three months, 1,000 employees should use it. What do you do?"*

**1. Ask.** What does the demo do that people really need? Who pays, and how much? What did it do wrong so far? We hear: it answers questions about leave, pay, travel, IT and the canteen. Each topic is one agent, and nobody has written down any mistakes.

What is the heart here? **A demo shows that it can work once. Now it must work each time, for strangers.** And because three months are short, I must leave something out: at the start, I take only leave and IT. Pay comes last, because there the worst mistake is waiting.

**2. Agent?** Five topics are not a reason for five agents (11.1). I try one agent with good tools first, and measure both against the same cases. If one is as good, the five go. Each one that stays needs a reason: other rights, or so much text that it would fill the chat. The price of one agent: its tools must be described very clearly, so that it doesn't mix up the topics.

**3 and 4. Facts, tools and rights.** In a demo, everybody is the same test person. Now each tool must get the real person from the login (4.7). This can be more work than the agent itself.

**5. Danger.** The worst mistake here: **somebody sees another person's pay.** In the demo that couldn't happen, because there was only one person. What stops it?

- The pay tool has no input for "which employee". It takes the person from the login, so the model can't ask for somebody else
- The pay system checks the right once more itself
- The traces don't contain the amounts (9.5), because developers read them
- And one test: person A asks for the pay of person B. This test must pass before the first real user comes

**6. Proof.** Before I build anything, I collect 30 to 50 real questions with the right result (12.4). Otherwise I can't say whether *my* version is better than the demo. That is also how I convince the boss. The goal is agreed *before* we measure, for example: 9 of 10 right, and never another person's data.

**7. Running.** This table shows what is missing. I name the lines, and I say which three come first:

| In the demo | For 1,000 people | Where |
|---|---|---|
| Chats in memory | A real database | 6.3 |
| One process | Several copies, async | 10.2, 10.7 |
| No limit | Limits for calls and cost | 8.3, 8.6 |
| One provider | What happens in an outage? | 8.2 |
| `print` | Traces without private data, from the first user on | 4.4, 9.5 |
| "Looks good" | Test cases before each release | 12.4 |
| Everybody at once | 20 people, then 100, then all | 12.6 |

Which three first? **Rights, test cases, and limits for the cost.** Without the first, somebody sees another person's payslip. Without the second, nobody knows whether we get better. Without the third, one bad night is expensive. Speed comes later, because with 20 people nobody notices it.

So the heart was: **from "it can work" to "it works each time, and we notice it when it doesn't".**

### What the four have in common

- The answer to "how many agents?" was always *one or none*. Only in Task 4 a second one may stay, if it has a reason
- The worst mistake was never an error message. It was something that looked fine: an old rule, a wrong number, a yes that was no longer true, somebody else's pay
- Each design says how you will see whether it works: 50 questions, each field, 40 requests, a goal that was agreed before

**How the example fits.** The questions of the kitchen planner are step 1. "Do children run around in it?" is step 5. And nobody plans a kitchen with five ovens because it sounds impressive.

**The limit.** The tasks and their numbers are invented, and my seven steps are only one way. If the interviewer wants to talk for twenty minutes about the search, go with them. The plan is for you, not for them.
## 13.2 How do I answer "It is broken, what do you do?"

> [!IMPORTANT]
> **🎤 "Our agent gives bad answers since last week. What do you do?"**
>
> First I ask: does it hurt somebody right now? If yes, I stop that first, for example with the old version.
>
> - Then I make it exact: which question, which user, since when?
> - I ask what has changed: our code, the prompt, the model, the documents.
> - I open the trace of one bad run and look for the first step that is wrong.
> - I don't repair before I can show the mistake again. I write it down as a test case.
> - Then I change one thing, and run the new case and all the old ones.

**The problem.** Such questions are popular, because nobody can learn the answer by heart. The mistake that most people make: they guess. "Probably the prompt is bad. I would improve it." Perhaps that is even right. But the interviewer wanted to see *how you find out*.

**An everyday example.** Your car makes a strange noise. One mechanic changes a part, and then the next one. The other one asks: "Since when? Only in curves? Only when it is cold?" Then they drive around the block with you. The second one hasn't repaired anything yet, and you already feel better.

**Now the technical part.** These are my five steps, a short form of the way in 12.7:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["<b>1. Stop</b> the damage"] --> B["<b>2. Exact:</b> who, what, since when, what changed?"]
    B --> C["<b>3. Find</b> the first wrong step in the trace"]
    C --> D["<b>4. Show</b> the mistake again, as a test case"]
    D --> E["<b>5. Repair</b> one thing, run all cases"]
```

Say them aloud, and say after each one **what you expect to see**. For example: "I look at the trace. If the search found the right page, the search is fine, and I look at the prompt." So the interviewer hears that each look cuts the problem in half.

Now four stories. Stop after the first paragraph, and think: what would you look at first? Story 1 goes through all five steps. In the others I show only what is special about them.

### Story 1: the bill is ten times higher

*"Yesterday the agent cost ten times more than usual. There were no errors, and nobody complained."*

**What do you look at first?** At the **most expensive runs** of yesterday, and not at the average. But before that, I stop the damage.

**1. Stop.** One quick look at the list of runs is enough: a few of them are huge. So a limit for model calls goes in at once: `ModelCallLimitMiddleware(run_limit=6, exit_behavior="end")`. In my test, an endless loop ended with it after six calls. The user then sees an English sentence about the limit, so I put a better one in its place (8.3).

**2. Exact.** How many, and what about? 12 runs with hundreds of model calls each, all about the same thing: who can replace a colleague in March? (If it were many normal runs, this limit wouldn't help. Then I'd look for more users, a larger model, or a cache that doesn't work any more, 8.6.)

**3. The first wrong step.** In the trace, the tool `find_cover` (it looks for a colleague who can step in) comes again and again, with the same input. **It returns only "Nothing found".** So the model thinks that it should try once more. And why did nobody stop it? **Because the built-in limit is far too high.** You can ask the agent:

```python
agent = create_agent(
    model, tools=[find_cover],
)
print(agent.config["recursion_limit"])
```
```output
9999
```

That is the built-in limit: 9,999 steps, so about 5,000 model calls for one question. It is a brake for emergencies, and not a limit for your money.

**4. Show it again.** "Who can step in for me in March?" becomes a test case, with the rule: at most four model calls, and the answer says that nobody is free.

**5. Repair one thing.** The tool now says what to do next: "Nobody is free in March. Searching again gives the same result. Tell the user." Then all cases run again. And so that we notice it earlier next time: an alarm for the cost of one run, and not only of one month.

**What this story shows:** no error doesn't mean that nothing is wrong. And the limit stops the damage, but the text of the tool was the reason.

### Story 2: the boss gets two mails

*"We built our own workflow with LangGraph. It asks the boss for approval. Since then, the boss gets each request twice."*

One word first: in LangGraph, `interrupt` is the function that stops a run and waits for a person (11.3). The approval from 9.6 uses it, too, but there you don't see it.

**What do you look at first?** At the thread IDs: do the two mails belong to one request or to two? If the employee clicked twice, there are two requests. Here both mails belong to the same one. So our workflow sends it twice. (Don't count the runs in the trace: the question and the yes are two runs, even if everything is fine.) This is the code of the step:

```python
def ask_boss(state):
    send_mail("Please approve")
    answer = interrupt("Approve?")
    send_mail(f"Result: {answer}")
```

The mail stands above `interrupt`, and that is the mistake. I ran it, and then gave the yes:

```output
MAIL: Please approve
... the boss says yes ...
MAIL: Please approve
MAIL: Result: yes
```

(The line in the middle comes from my test. It shows when the yes came.) After the yes, a step with `interrupt` doesn't go on in the middle. **It starts again from its first line.** The second time, `interrupt` doesn't wait, but returns the answer. So everything above it happens twice (11.3).

**The repair:** the step only waits, and your app sends the first mail, as soon as the run has stopped:

```python
def ask_boss(state):
    answer = interrupt("Approve?")
    send_mail(f"Result: {answer}")

def start(graph, request, config):
    result = graph.invoke(
        request, config, version="v2")
    if result.interrupts:
        send_mail("Please approve")
```
```output
MAIL: Please approve
... the boss says yes ...
MAIL: Result: yes
```

Now nothing stands above `interrupt`, so nothing can happen twice there. In addition, each mail gets a key, in case the server dies at a bad moment (8.4).

**Perhaps the interviewer says:** "I'd put the mail into a step of its own, before the step that waits." That works, too, because a finished step doesn't run again. I tried it. But there is one disadvantage: at this moment, the question doesn't exist yet. So the mail can't contain its ID, and the yes can't be matched to exactly this question (11.3).

**What this story shows:** you must know what runs again. If you use the ready-made approval in `create_agent`, the tool runs only after the yes (9.6). Then this mistake can't happen in the tool, but it can in a middleware that stands before it (9.7).

### Story 3: sometimes it forgets the chat

*"Since Monday, some users say that the assistant forgets what they wrote a minute ago. If they try again, it often works."*

**What do you look at first?** At what was changed on Monday, and at which server each message went to. Why the server? Because of the words "sometimes" and "if they try again". Here the app got a second copy on Monday, because there were more users. I rebuilt that, with two copies and the same thread ID, that is, the number of the chat:

```output
copy A: 2 messages
copy B: 2 messages
copy A: 4 messages
```

First a user writes to copy A: question and answer, two messages. The next question goes to copy B, and there are two messages again. **Copy B has never seen the first two.** The third goes to A, and A knows only its own.

**The reason:** the checkpointer was `InMemorySaver`. It keeps the chats in the memory of *one* process. **The repair:** a checkpointer with a database that both copies use, such as `PostgresSaver` (6.3).

**And if it isn't that?** Two other suspects. Does the page send a new thread ID each time? Then *each* message starts a new chat, and not only some. Or is the chat very long, and the old part was cut? (6.4) Then it forgets old things, and not those from a minute ago.

**What this story shows:** the same words, "it forgets", can have three reasons. The details tell you which one.

### Story 4: worse since Tuesday, and nobody changed anything

*"The answers are worse since Tuesday. But we haven't shipped anything!"*

**What do you look at first?** At everything that isn't our code. Because "nobody changed anything" nearly always means "nobody changed *our code*". An agent has more parts that can change:

| What can change? | How do you see it? |
|---|---|
| The model behind the name | Is it a fixed version, or a name with `latest`? (12.6) |
| The documents | What was loaded into the store on Tuesday? |
| A tool | Has the other system changed its answer? |
| The prompt | Did somebody edit it on a website? (12.4) |
| The users | New questions from a new group? |

**How do you find out quickly?** With the test cases from 12.4. Run them today, and compare with the result of last week:

- **The cases are worse, too:** then something in our system or at the provider has changed. Go through the table
- **The cases are as good as before:** then *probably* the questions are new. Or our cases miss the fault, for example because the test uses another store than the real app. So read 20 real runs from Tuesday

And if there are no test cases? Say it honestly: "Then I can't prove it yet. I take 20 traces from before Tuesday and 20 from after, and read them side by side. And from now on, we have cases."

**And if you can't make the mistake happen again?** Take the trace of the bad run and use exactly the same input: the same prompt, the same passages, the same tool results. Then run it ten times. An error that comes in two of ten is a real error, too.

**What this story shows:** without a comparison, "worse" is only a feeling. That is why the label with the version is in each run (12.1).

### Short clues

Sometimes one sentence in the question already says where to look:

| You hear | First suspect |
|---|---|
| "Fast for one, slow for ten" | A blocking call in `async` (10.2) |
| "It books twice" | A repeat without a key (8.4) |
| "Right page found, wrong answer" | Prompt or model (7.6) |
| "It picks the wrong tool" | Two similar descriptions (4.5, 7.3) |
| "It worked until the update" | Versions not fixed (12.8) |
| "Only long chats are bad" | Too much in the request (6.4, 7.1) |
| "The cache saves nothing" | The beginning changes (8.7) |
| "It says 'booked', but it isn't" | The tool's answer (12.7) |

**How the example fits.** "Only in curves?" is the same question as "only since the second copy?" And the drive around the block is the test that shows the mistake again.

**The limit.** In an interview, the reason is usually one single thing. In real life there are sometimes two. Then your first repair helps only a little. That is why you run all cases again, and don't stop at "looks better".

## 13.3 Which answers from the internet are wrong today?

> [!IMPORTANT]
> **🎤 "How do you build an agent in LangChain today?"**
>
> With `create_agent` from `langchain.agents`. I give it a model, tools and a system prompt. The model asks for a tool, my code runs it, and this repeats until the answer is there.
>
> - It is the standard since version 1.0, which came out in October 2025.
> - Before that, people used `AgentExecutor`, and later `create_react_agent` from LangGraph. You still find both in many articles.
> - Below it runs LangGraph, so I get saving, pausing and streaming with it.
> - If I need my own order of steps, I go down to LangGraph itself.

**The problem.** You prepare with articles, and they contradict each other. And "only read new ones" doesn't help. I found an article for interviews, updated in June 2026, that warns against old answers, and then it recommends `create_react_agent` as the modern way. In the official guide, this function is the *old* one since October 2025.

So how do you know which one is right? **Look at the import line, and check it in the official documentation.** It takes one minute. Two examples:

```python
# today
from langchain.agents import create_agent
# old
from langgraph.prebuilt import (
    create_react_agent)
```

**An everyday example.** Your grandmother tells you the way: "Turn left at the post office." The post office closed ten years ago. She isn't lying, she knew the town well. You only have to ask: "When were you there last?" It is the same with articles.

**Now the technical part.** I tried these with LangChain 1.7.1, except the last line of the table, which I only read about.

### Old names

| In the article | Today |
|---|---|
| `AgentExecutor`, `initialize_agent` | `create_agent` |
| `create_react_agent` | `create_agent` |
| `LLMChain` | `prompt \| model`, or plain Python (2.7) |
| `ConversationBufferMemory` | Checkpointer and thread ID (6.2) |
| `MultiServerMCPClient` | `MCPAdapter` (4.10) |

**What happens if you use them anyway?** The first, third and fourth line give an import error, because they have moved to the package `langchain-classic`. `create_react_agent` still works, but it warns:

```output
create_react_agent has been moved to
`langchain.agents`. ... Deprecated in
LangGraph V1.0 to be removed in V2.0.
```

(I left out the middle part.) So be exact in the interview: these things are **old, and not gone**. In many companies they still run today. "I would move it in small steps, with tests first" (12.8) is a better answer than "that is garbage".

### Old sentences

These are more dangerous, because no error tells you that they are wrong:

- **"An agent stops after 25 steps."** That was the default in LangGraph until the end of 2025 (up to version 1.0.5). Today it is 9,999 with `create_agent` (4.3). Whoever relies on 25 gets the bill from story 1
- **"LangChain is for straight chains, LangGraph for loops."** An agent from `create_agent` *is* a loop: model, tools, model. And it runs on LangGraph. What is true: a chain with `|` has no way back. The better sentence is: "LangGraph is the layer below. I take it when I want to fix the steps myself" (1.3)
- **"If a person must approve, you need LangGraph."** No longer. `HumanInTheLoopMiddleware` does it inside `create_agent`, with a checkpointer (9.6)
- **"With temperature 0, the answer is always the same."** It varies less, but there is no guarantee. Anthropic says so in its documentation. And many new models refuse the setting (2.4)
- **"Structured output means that the data is right."** Only the form is right (3.4)
- **"RAG stops hallucinations."** It makes them rarer. The model can still misread a page, or the page is old (7.9)

### And if the interviewer says the old thing?

Don't win a fight and lose the job. Give both, **with a date**. For example, they say: *"Agents are built with AgentExecutor, aren't they?"* You can say:

*"That was the usual way for a long time. Then came `create_react_agent`, and since October 2025 the standard is `create_agent`. The old class is now in `langchain-classic`. I can read the old code, but I'd start new things with the new one. Which version do you use here?"*

This answer does three things: it is right, it leaves the other person a way out, and the question at the end brings you real information. If they still use the old version, you can talk about how to move.

**How the example fits.** The post office is `AgentExecutor`. "Until ten years ago, there was one" is right, and nobody has to be ashamed.

**The limit.** This list gets old, too. I checked it in January 2027. Before an important interview, look once at the page "What's new" of LangChain. Ten minutes are enough.
## 13.4 Can I explain everything in one minute each?

> [!IMPORTANT]
> **🎤 "What is RAG?" (the form for all short questions)**
>
> RAG means that the app first searches in documents, and the model then answers from what was found.
>
> - It exists because the model doesn't know our documents, and there are too many for one request.
> - For example, an employee asks about leave, and the app finds the right paragraph in the handbook.
> - The limit: if the search finds the wrong paragraph, the answer is wrong, too.
>
> *(Then stop, and let them ask.)*

**The problem.** You know a topic well, and then somebody asks: "What is a checkpointer?" You begin with the database, come to threads, then to old versions of a chat, and after four minutes the interviewer looks at the clock. Can it be done in one minute? **Yes, with four sentences, always in the same order: what, why, example, limit. Then you stop.**

Why the limit? Because it shows that you have used the thing, and not only read about it. And it gives the interviewer an easy next question, one that you can answer.

### What is asked most often?

**RAG, evaluation, wrong answers and cost. LangChain itself comes less often than you think.** I compared 11 collections of questions for LangChain and for AI engineers, and counted in how many a topic appears:

| Topic | In how many of 11 |
|---|---|
| RAG and search | 11 |
| Evaluation | 11 |
| Finding the reason for a wrong answer | 10 |
| Cost and speed | 10 |
| Tools, memory | About 7 each |
| Agent or workflow | 6 to 8 |
| Security, prompt injection | 6 to 8 |
| The pipe style (LCEL), LangChain or LangGraph, old classes | 4 to 5 each |

Read this table with care. Many of these lists come from companies that sell courses or other help for interviews, and nobody proves that the questions were really asked. But two things are clear:

- The questions about LangChain itself (the last line) stand almost only in lists *about* LangChain. The general ones ask how you find, measure and pay for mistakes
- Job ads say something similar. In a count of 9,760 ads for AI engineers in 2026, 41% name agents, 40% RAG, and 21% LangChain

So if you have little time: Chapter 12 and sections 7.5 to 7.9 before the fine points of LCEL.

### The training list

**Read only the bold word, look away, and say your four sentences.** Then read the rest of the line. It is not the whole answer, but only the core that must not be missing. If you don't know more than the core, open the section. Start with the ones with ⭐.

Two complete answers, so that you can hear the form:

- **Checkpointer:** *"It saves the state of a chat after each step, in real use in a database. I need it because the model forgets everything between two calls. For example, a user comes back after lunch, and with the thread ID the chat goes on. The limit: it knows only this one chat, and for facts about a user in all chats I need the store."*
- **Eval:** *"A fixed set of real questions, each with what must happen. I need it because the answers vary, and one good try proves nothing. For example, I run 50 questions three times with the old prompt and with the new one, and compare case by case. The limit: it only finds mistakes of the kind that I have thought of, so I add a case for each new one."*

**Basics**

- ⭐ **LangChain:** one way to talk to all models, and a ready agent loop (1.1)
- ⭐ **Agent or workflow:** who decides the next step, the model or my code? (1.2)
- ⭐ **LangChain or LangGraph:** ready loop above, own steps below (1.3)
- **When not LangChain:** for simple calls to one provider (1.4)
- **Messages:** the model forgets everything, so I send the whole list each time (2.2)
- **LCEL:** prompt, model and parser, connected with `|` (2.7)
- **Structured output:** a form that the model fills in. Right form, perhaps wrong content (3.1, 3.4)

**Agents**

- ⭐ **Tool calling:** the model asks, my code runs the function (4.1)
- ⭐ **A good tool:** clear name, when to use it, few inputs, a result that says what to do next (4.5)
- **Middleware:** my code at fixed places of the loop (5.1)
- ⭐ **Checkpointer and thread ID:** save one chat, and find it again (6.2)
- **Short-term or long-term memory:** one chat, or all chats of a user (6.6)
- **A long chat:** cut, delete or summarize (6.4)
- **Several agents:** only with a reason: other rights, very much text, other teams (11.1)
- **Subagent or handoff:** does the main agent stay in charge, or does the chat move to the specialist? (11.5)

**Knowledge**

- **Context engineering:** the right text for this one call, and not as much as possible (7.1)
- ⭐ **RAG:** search first, then answer (7.5)
- ⭐ **Wrong RAG answer:** is it in the store, was it found, was it used? (7.6)
- **Rights in RAG:** filter in the search, and not in the prompt (7.7)
- **Hallucinations:** sources, "I don't know", check the quote (7.9)

**In operation**

- **Retry:** only for errors that time repairs, with growing pauses (8.1)
- ⭐ **Idempotency key:** the same order twice has an effect only once (8.4)
- ⭐ **Cost:** measure first, check the cache, then fewer rounds, less text, a smaller model (8.6)
- **Prompt caching:** a beginning that stays the same is cheaper (8.7)
- **Streaming:** not faster, but the user sees something at once (10.1)
- **Async:** so that one slow answer doesn't hold up everybody (10.2)

**Safe and tested**

- ⭐ **Prompt injection:** a text gives orders. No complete protection, so limit the damage (9.2)
- ⭐ **Human approval:** the run stops before the tool and is saved (9.6)
- **Personal data:** best not sent at all. Think of logs and traces, too (9.5)
- ⭐ **Eval:** real questions, what must happen, several runs, old against new (12.4)
- **LLM as a judge:** one clear rule, and checked against people first (12.5)
- ⭐ **A wrong answer:** the first wrong step in the trace (12.7)

**What is missing here?** Questions about how models work inside, fine-tuning (training a model further with your own examples), or the details of cutting documents for RAG. They are asked, too, above all for jobs that are closer to machine learning. This book doesn't cover them. If you don't know something, say what you would look up.

### And if I must write code while they watch?

**Practise one small agent until you can write it without help.** This one contains most of what they like to ask about: a tool, the prompt, a limit and a saved chat.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import (
    ModelCallLimitMiddleware)
from langchain.tools import tool
from langgraph.checkpoint.memory import (
    InMemorySaver)

@tool
def leave_days(year: int) -> str:
    """Leave days that are left
    in one year."""
    return f"{year}: 12 days left"

def build(model):
    return create_agent(
        model,
        tools=[leave_days],
        system_prompt="Take numbers "
            "only from the tool.",
        middleware=[
            ModelCallLimitMiddleware(
                run_limit=6)],
        checkpointer=InMemorySaver(),
    )
```

And one test. It uses two small helpers from 12.2: `fake(...)` is a model that gives your prepared answers one after the other, and `wants(...)` is a prepared answer in which the model asks for a tool. In an interview, you may simply say "I use a fake model here".

```python
def test_it_asks_the_tool():
    model = fake(
        wants("leave_days", year=2027),
        "You have 12 days left.")
    result = build(model).invoke(
        {"messages": [
            ("user", "How many days?")]},
        {"configurable":
            {"thread_id": "1"}})
    texts = [m.text
        for m in result["messages"]]
    assert "2027: 12 days left" in texts
```
```output
1 passed
```

**What does this test prove?** That the parts are connected: the tool runs, and its result comes back to the model. It doesn't prove that a real model chooses the right tool. For that you need test cases with a real one (12.4).

While you write, say what you do and what is missing: "The number is fixed here. In real life, the person comes from the login (4.7). And `InMemorySaver` is only for the test." If you forget a name, say so and look it up, if they allow it. Nobody has to know import lines by heart. But you should know **which parts** you need, and why.

### How do I use the time until the interview?

**First aloud, then build, then read.** Here are three plans.

**One evening:**

1. **40 minutes:** the lines with ⭐, aloud, four sentences each
2. **40 minutes:** Task 1 from 13.1 and Story 1 from 13.2, aloud, without looking
3. **20 minutes:** write the small agent from above, without looking
4. **20 minutes:** your own project from 13.5, several times, with a clock: two minutes. No project? Then tell them about this small agent: what it does, what is missing, and how you'd test it
5. Then sleep

**One week:** each day two hours.

- **Days 1 and 2:** Chapter 4, the sections 7.5 to 7.9, and from Chapter 12 the sections 12.4 and 12.7
- **Day 3:** the three sections about danger: 8.4, 9.2 and 9.6. And the small agent from above, without looking
- **Days 4 and 5:** build something small, or take your project, and write ten test cases for it
- **Day 6:** all four tasks and all four stories, aloud
- **Day 7:** the plan for one evening

**Two or three weeks:** first the chapters that you skipped, then a small agent of your own with 20 cases. In the last week, somebody asks you questions, twice. They don't have to be an expert. They only have to ask "why?" after each sentence.

**The limit.** These plans are my suggestion. I know of no data on which plan works best. What I am sure of: saying it aloud is harder than reading it, so practise the harder thing.

## 13.5 How do I talk about my own project?

> [!IMPORTANT]
> **🎤 "Tell me about an AI project of yours."**
>
> *This is only an example of the form. Put your own facts in:*
>
> Our HR team answered the same questions about leave each day. I built an assistant that answers them from the handbook, and it books leave after a yes.
>
> - My part was the agent and its tests. A colleague built the page.
> - The hardest decision: one agent or three. I took one, because on our 40 test questions, three were not better, only slower.
> - What went wrong: it told someone that a day was booked, and it wasn't. The tool's answer was unclear. I changed the tool and made a test case of it.
> - At the start, 26 of the 40 were right, at the end 36. And of ten new questions that I had kept back, 8. I still don't trust it with special leave, so there it passes the question on to a person.

**The problem.** You did good work, and then you say: "We used LangChain, Chroma, FastAPI and Docker." Now the interviewer knows your shopping list. They don't know what was difficult, what *you* did, and whether it worked.

What do they want to hear? **Reasons, your own part, a number, and one honest mistake.** People who hire say this again and again, in different words (the pages are in the sources). One of them asks: "What was the hardest decision made on the project, and who made that call?" Another one writes that "the agent chose it" is not an answer.

**An everyday example.** Two people sell you a used car. The first one says: "Great car, leather seats, big engine." The second one says: "It has one weak point: the left window is slow. I had the brakes checked in May, here is the paper." Which car do you buy? The weak point didn't hurt. The paper helped.

**Now the technical part.** Six parts, two minutes together:

1. **What for?** Who had which trouble before? Without technology
2. **What does it do?** In the words of a user
3. **Your part.** "I" for what you did, "we" for the rest
4. **The hardest decision.** Two ways, one reason, one price
5. **The paper: how do you know that it works?** How many cases, which result, how measured?
6. **What went wrong,** and what you would do differently today

### Why is number 5 the most important one?

**Because nearly everybody has a demo, and few have a proof.** The question "How do you know that it works?" stood in all 11 collections of 13.4, in one form or another, by my count.

And it costs little. You don't need a platform and no thousand cases. This is enough, and you can do it on a Sunday for a project that is already finished:

- **20 real questions** in a file, each with what must happen (12.4). Also some where the right thing is to do nothing
- **Run each one three times,** and write down what was wrong
- **Change one thing, and run them again.** Now you have a "before" and an "after"

Then you can say a sentence such as: "With the first prompt 13 of 20 were right, and with the better tool description 18." It is a small number. But you measured it, and you can explain each of the two that are still wrong. That is worth more than "95% accuracy" without a source.

Two details that they may ask about:

- **When does a case count as right?** Decide it before you start, for example: only if all three runs are right
- **Did you improve it on the same questions?** Then it may be good only at these. So keep some questions back and use them only at the end, or say openly that you didn't

And be honest about small numbers. From 13 to 18 of 20 can still be partly luck. So say "it looks clearly better in my 20 cases", and not "it is 25% better". If you want to be surer, you need more cases (12.4).

**And if you have no number?** Say "I didn't measure that. Today I would do it like this: …" Never invent one. The next question is always: "How did you measure it?"

### And if I built it with an AI assistant?

**Say so, and be able to explain each part.** Many people work like that today. The question behind it is: do you understand what is there? So take your own project and ask at each place "why this way?" If your only answer is "the tool suggested it", look it up before the interview.

Also ask **before** the interview whether you may use AI in it. The rules differ: some companies want it in certain rounds, others forbid it in live interviews.

### And if my project at work wasn't built with LangChain?

**Then tell it all the same. It is real, and that counts more than the name.** The six parts don't need LangChain at all. And then you translate: you know the same things under other names.

- "I wrote the loop myself." In LangChain: `create_agent` (4.2, 4.3)
- "We kept the messages in our own table." In LangChain: a checkpointer (6.2)
- "We checked the input before the call." In LangChain: middleware (5.2)

**"So you have never used LangChain at work?"** You can say: *"Right, not at work. We used the library of the provider directly. At home I rebuilt one part with LangChain, to compare. The loop and the saved chats were quicker. But I had to learn what happens inside, for example that the limit for the steps is very high."*

Say only what you really did. So do this small rebuild first. Then it is true.

**What may you tell about your employer?** The problem, your decisions and what you learned. Leave out names of customers, real data, and numbers that aren't public. "I can't say the name, but it was an insurance company" shows that you can be trusted.

### The task that you take home

Many companies let you build something small, and then you talk about it. Three hints:

- **Read what is asked, and do only that.** A small thing that works, with a clear README, beats five half-finished features
- **Put the test cases in.** Ten are enough. In the README, write which of them fail, and why
- **Write down what you left out.** "No login, because the task has only one user. For real use, I'd take the person from the login." So nobody thinks that you forgot it

Then comes the talk about it. They push on your decisions, and this is a test, too. **Listen first, and don't defend everything.** "Yes, that would break with two copies. I'd change it like this" is a strong sentence. The price of always being right is that nobody wants to work with you.

### Questions that nearly always follow

Prepare one honest answer for each:

- Why an agent, and not fixed steps?
- Why this model, and what does one question cost?
- What is the worst thing that it could do?
- What happens if two people use it at the same time?
- What did you try that *didn't* work?
- What would you change for 10,000 users?

An example for the fourth one: *"Each chat has its own thread ID, so they don't see each other. But if two people book the last free desk at the same moment, my first version gave it to both. Now the database allows it only once."* So: what is safe, what went wrong, what I changed.

### And if it was only a prototype?

**Then say it in the first sentence:** "It was a prototype for a customer, and it never went live." That is normal. Then tell two things more: why it didn't go on, and what would have been missing for real use. The table from Task 4 helps you with that. Somebody who can say what was missing knows more than somebody who calls a demo "production".

### And if I have no project?

**Then build a small one for yourself.** A project from university counts, too, if you can say what *you* decided. Two ideas:

- **Questions about your study rules or your rental contract.** You get 20 real questions from friends: what did they have to look up?
- **A helper for your own bills or appointments.** You get 20 real cases from your last months

It should have one tool that changes something, one approval, and 20 cases. Use it for a week, and write down each mistake. Then it can sound like this:

*"I built it to learn. It answers questions about our exam rules, because we all asked the same things in a group chat. I collected 20 questions from there. At first, 11 were right. The mistakes came nearly all from one old version of the rules, so I added a date to each piece of text. Now it is 17. What surprised me: the model wasn't the problem, my documents were."*

The numbers are an example. Use yours.

**How the example fits.** The slow window is your honest mistake. The paper about the brakes is your 20 cases. And nobody bought the car because of the leather seats.

**The limit.** A good story opens the door. After it come questions, and there only helps what you really understood. If you don't know something, say: "I don't know. I'd look here, and my guess is …" That is an answer. Making something up isn't.

## What to remember

- **Design question:** ask, agent or not, facts and tools, rights, danger, proof, running. After each decision a reason and a price
- **Find the heart:** what is the worst mistake that looks right?
- **Often the best answer is smaller:** fixed steps instead of an agent, one agent instead of five
- **A yes from yesterday** isn't a fact from today. So check again before you act
- **Broken:** stop the damage, make it exact, what has changed, the first wrong step, one repair, all cases
- **"Nobody changed anything"** means: nobody changed our code. Model, documents, tools and users change, too
- **Old answers:** look at the import line, and say both with a date. Old isn't gone
- **Short questions:** what, why, example, limit. Then stop
- **Your project:** reasons before names, your own part, a number that you measured, one honest mistake

## Check yourself

<details class="qa">
<summary>1. "Design an agent that reads invoices and saves the amounts." What is your first decision?</summary>

Probably no agent. The steps are always the same: read, check, save. So normal code with one model call for each invoice. The hard point is a wrong amount in the right form: calculate the sum again in code, and a person for the unclear ones (13.1, Task 2).

</details>

<details class="qa">
<summary>2. An assistant quotes a real sentence from the handbook, and the answer is still wrong. How can that be?</summary>

The sentence comes from an old version, or from the rules of another country. Checking the quote doesn't help here. Each piece of text needs a country and the dates from when and until when it is valid, and the search must filter by them (13.1, Task 1).

</details>

<details class="qa">
<summary>3. The manager agrees after a day. What does the tool do before it acts?</summary>

It checks everything again: does the person still have this job, is the right still needed, was it already given? And it acts only once, with a key (13.1, Task 3).

</details>

<details class="qa">
<summary>4. Cost ten times higher, no errors. Where do you look first?</summary>

At the most expensive runs, and not at the average. If the same tool is called again and again, look at what it returns. And set a limit for model calls at once (13.2, Story 1).

</details>

<details class="qa">
<summary>5. In a LangGraph step, a mail is sent, and then comes an interrupt. What goes wrong?</summary>

After the answer, the step starts again from its first line. So the mail goes out twice. The app should send the mail when the run has stopped (13.2, Story 2).

</details>

<details class="qa">
<summary>6. Somebody says: "An agent stops by itself after 25 steps." What do you answer?</summary>

That was the default in LangGraph until the end of 2025. With `create_agent` it is 9,999 today, so I always set my own limit (13.3).

</details>

<details class="qa">
<summary>7. You have a finished project, but no numbers. What can you do on one Sunday?</summary>

Write 20 real questions with what must happen, run each three times, change one thing, and run them again. Then you have a "before" and an "after" that you measured yourself (13.5).

</details>

## How this chapter was checked

**Run on 2 January 2027** with LangChain 1.7.1, LangGraph 1.3.6 and Python 3.13, with prepared answers instead of a real model:

- the built-in limit of 9,999, and the endless loop that ended after six model calls
- the step that sends its mail twice, and both repairs
- the small agent and its test in 13.4
- the two copies of an agent with the same chat number
- all old names in the first table of 13.3, except the one for MCP, which I only read about. I also looked into the older packages of LangGraph: in version 1.0.5 the default is 25, in version 1.1.3 it is 10,000. The change came with 1.0.6

**From collections of questions, and then changed by me:** the ideas for the four tasks. The 10,000 uploads in Task 2 come from the Field Guide. **Invented:** the other numbers, the four stories, and the projects in 13.5. The reasons in the stories are real. For three of them, the test is above. For the fourth, I only read about it (12.6).

**Counted by hand:** the table with the 11 collections, so each number can be wrong by one. Two of them I could only read through a tool that gives a summary. I couldn't open many pages with reports from real interviews, for example on Glassdoor, LinkedIn and Reddit. So I can't say what is typical for a certain country or company.

**My own advice, not an official rule:** the seven steps, the four sentences, the training list, the plans, the six parts for your project, and how to behave in an interview. The ideas about projects come from people who hire, and they are in the sources.

## Sources

- LangChain: [agents, with the limit of steps](https://docs.langchain.com/oss/python/langchain/agents) · [what is new in version 1](https://docs.langchain.com/oss/python/releases/langchain-v1) · [moving to version 1](https://docs.langchain.com/oss/python/migrate/langchain-v1) · [human approval](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) · [LangChain, LangGraph and the others](https://docs.langchain.com/oss/python/concepts/products) · [when several agents](https://docs.langchain.com/oss/python/langchain/multi-agent/index) · [the new MCP adapter](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters)
- LangGraph: [moving to version 1, `create_react_agent`](https://docs.langchain.com/oss/python/migrate/langgraph-v1) · [interrupts, what runs again](https://docs.langchain.com/oss/python/langgraph/interrupts)
- Temperature 0: [Anthropic, glossary](https://platform.claude.com/docs/en/about-claude/glossary)
- Job ads: [AI Engineering Field Guide, 9,760 ads](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/role/02-skills.md)
- The article with the old answer: [Interview Coder](https://www.interviewcoder.co/blog/langchain-interview-questions)
- Collections of questions, among others: [Exponent](https://www.tryexponent.com/blog/ai-engineer-interview-questions) · [Field Guide, theory](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/questions/01-theory.md) · [Field Guide, system design](https://github.com/alexeygrigorev/ai-engineering-field-guide/blob/main/interview/questions/04-ai-system-design.md) · [KORE1](https://www.kore1.com/llm-engineer-interview-questions/)
- What people who hire say: [Eugene Yan](https://eugeneyan.com/writing/how-to-interview/) · [Louis Bouchard](https://www.louisbouchard.ai/ai-engineer-interviews/) · [LeadDev](https://leaddev.com/ai/why-expect-candidates-ai-hiring-process) · [Sierra](https://sierra.ai/blog/the-ai-native-interview)
- AI in the interview: [OpenAI](https://openai.com/interview-guide/) · [Anthropic](https://www.anthropic.com/candidate-ai-guidance)
