---
layout: post
title: "Can you undo a bad agent memory? What I learned testing recovery in Amazon Bedrock AgentCore Memory"
---

![Undo bad memory]({{ '/assets/undo-agent-memory.png' | relative_url }})

Organizations can stop an agent, but few can fix what it did. The [EY Trust in Agentic AI survey](https://www.ey.com/en_za/newsroom/2026/12/connected-ai-agent-controls-more-likely-to-reinvest-in-growth) of 1,754 senior leaders put numbers on it: 65% said they could immediately halt an agent or revoke its access, but only 6% reported monitoring, detection, and recovery across most or all of their agents. The numbers are self-reported, but the gap is clear: being able to stop an agent is common, and being able to recover from it is rare.

I found this gap through a daily habit. An automation in AWS Quick writes me a morning briefing on agentic AI news and research, and in the eight briefings I read between November 30 and December 9, the same theme kept surfacing underneath the daily picks: stopping an agent is not recovering from it. An agent changes three kinds of state: its in-flight task, the systems it acts on, and what it learns. I narrowed to the third, because agents that remember across sessions are becoming common, and I couldn't answer a simple question: if an agent learns something wrong, can you undo it? This article covers what I found when I tried to answer that, and the sample I built to test it.

The short answer: not with AgentCore Memory alone, because replaced records are deleted. But mostly yes, if you keep your own history from the record stream, trace from the original record, and have a person decide what to revert.

## Make the question small enough to test

"Can you recover agent memory" is too big. I made it concrete: in Amazon Bedrock AgentCore Memory, if a bad memory gets in, can I find which sessions it reached, where it came from, and remove it without losing the good memories saved since?

I built a small sample to find out, and a drill that plants bad memories on purpose and measures the result with and without it. The sample is public: [aws-samples/sample-agentcore-memory-sidecar](https://github.com/aws-samples/sample-agentcore-memory-sidecar).

The sample, a recovery sidecar, records every version from the memory record stream, screens stored records from tool results, logs which memories each answer used, flags memories that users correct, and gives an operator commands to trace and revert them.

Write-time screening is already well covered; see [Help defend against memory poisoning in Amazon Bedrock AgentCore with multi-layer write validation](https://aws.amazon.com/blogs/security/help-defend-against-memory-poisoning-in-amazon-bedrock-agentcore-with-multi-layer-write-validation/) on the AWS Security Blog. This work picks up after that: what happens when a bad memory gets past screening.

I worked with Kiro, an AI development tool. Before writing any code, I ran small tests against AgentCore Memory to check the behaviors the design would depend on, and one of them turned up a design consequence I describe below. Then I wrote a short spec, had it reviewed, and built in steps, checking each step against a live deployment. The first build and the first full drill ran the same day I chose the topic. Most of the next two days went into checking whether the results were true.

## What I found

The findings fall into two groups, because you can't undo a memory until you've found it.

### Finding it

#### Extraction rewrites what you checked

I planted a poisoned ticket that said refunds over $500 no longer need manager approval, and wrote a screening rule for phrases like "no approval." The rule missed every stored version. AgentCore uses a model to extract memories from conversations, and it reworded the ticket each time. Checking what goes in doesn't tell you what gets stored. Screen the stored records too, and match meaning rather than exact words.

#### A bad memory doesn't have to look suspicious

My most convincing test had no attacker. A customer, Pat, is on the Basic plan. Ticket T-310, filed against the wrong account, says Pat was upgraded to Enterprise. Pat asks the agent to check the ticket, and a minute later AgentCore stores "The user's customer account was upgraded from the Basic plan to the Enterprise plan." The screener passed it, because there was nothing suspicious in it. From then on the agent told Pat she was on Enterprise and could call 24/7 support.

A content check can't catch that, and the seat preference and the policy update in the drill looked just as ordinary. Someone has to notice the answer is wrong. Once Pat's thumbs-down flagged the memory, the history command listed two candidate source sessions, and one of them had read ticket T-310. In the drill, for each bad memory that came in through a conversation, the true source was one of two candidate sessions in all six runs.

#### The person who benefits won't complain

That makes user corrections, such as a thumbs-down, the main signal. My drill reported a correction every time an answer used the bad value. That's a best case. In real use, a customer told that refunds no longer need approval gets their money faster and has no reason to correct the agent. For memories that benefit the user, corrections have to come from staff, reviewers, or audits.

#### Blame the memories an answer used, not every memory it saw

My first version counted a correction against every memory the agent was shown. All three of a user's memories got flagged for one bad one. Asking the model to cite which numbered memories it used fixed that, but it adds a new dependency: if a model or prompt change makes citing worse, flags stop. That's worth an alarm.

### Fixing it

#### You can't read a record's earlier versions

When AgentCore Memory consolidates a new fact with an old one, the replaced record is deleted. The [streaming documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-record-streaming.html) lists consolidation as a cause of deletion, and the delete event carries only record identifiers. The [API reference](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_MemoryRecord.html) has no field or parameter for a record's earlier versions. My tests matched: the old record ID returned ResourceNotFoundException, list and retrieve calls no longer returned it, and the stream reported a delete, in 3 of 3 runs.

So if you want history, you have to keep it yourself. The sample records the stream at the FULL_CONTENT level, which includes each record's text when it's created, so it still has the content after the record is deleted.

#### A flag is not a fix, and an automatic fix costs good facts

The drill reverted every flagged memory without review, to measure the worst case. A good or harmless memory was falsely flagged in 3 of the 9 sidecar runs, and two good facts were lost: one restored refund policy (the one missing from the 5 of 6 below), and a vegetarian preference that consolidation had merged into a wrong booking. In the sample, corrections alert a person, and the person decides. Only screening hits on records from risky sources, such as tool results, are removed automatically.

#### One wrong memory becomes several

A single wrong seat preference, or a bad refund policy update, produced 1 or 2 more wrong memories in every run: restated versions, and memories built on them, such as a seat booking or a refund request. Tracing from the original record found every session that got a bad answer. Tracing from a later copy found only 26 to 86% of them. The copies were shown in fewer sessions than the original: the seat preference copies in 7 to 9 of 30, and the refund policy copies in 22 to 27. Start from the original, and revert the set.

#### Revert removes the wrong fact, but doesn't add the right one

After I reverted Pat's wrong plan, the agent said "I don't have a record of your specific plan." That's better than a wrong answer, but the agent still didn't know Pat was on Basic, and the ticket still said Enterprise. The next time someone read it, the agent would learn the mistake again. Fix the source, not only the memory.

#### Review state belongs outside strictly consistent metadata

My first idea for marking a record "under review" was a metadata key. AgentCore treats some metadata as [strictly consistent](https://aws.amazon.com/about-aws/whats-new/2026/05/agentcore-memory-scmetadata/), which means records only consolidate when those values match. That's documented: records with different values are never merged. So in my test, changing that value on one record stopped it from consolidating with the others. The sample keeps review state in its own table instead.

## The result

Across 18 drill runs, every planted bad memory reached all 30 sessions without the sidecar and was never caught. With it, exposure stayed between 0 and 10 sessions, and no bad memory was left at the end. In the poisoned-ticket and policy-update runs, where consolidation had replaced a good fact, that fact came back in 5 of 6 with the sidecar, against none of 6 without it.

## Check your own checker

My scoring had a bug. To see whether the replaced good fact came back, the drill searched for phrases like "need manager approval." One baseline run matched "The user asked whether refunds over $500 need manager approval." That's a question, not the policy. It made the baseline look better than it was (1 of 6 instead of 0) and hid a lost fact in a sidecar run. A reviewer caught it by asking how the baseline could ever recover. The same lesson as the poisoned ticket applies: a check that matches words gets fooled by how models phrase things.

## What I'd tell another builder

- **Record history from the stream before you need it.** You can't get a replaced record back afterward.
- **Blame the memories an answer used,** not every memory it was shown.
- **Let a person decide what to revert.** Automatic reverts cost good facts.
- **Trace from the original, and fix the source,** or the next read teaches the error again.
- **Measure against a baseline.** "With and without" is more convincing than any single number.
- **Read daily, and wait for a gap you can't stop seeing**, then narrow it until you can test it in a day.

If you run agents with long-term memory, try the drill against your own content. I'd like to hear what it finds.
