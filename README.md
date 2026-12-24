# Teach from Scratch

**English** · [简体中文](./README.zh-CN.md)

An AI teaching skill for the moment a textbook says “it follows” and you wonder how.

Teach from Scratch starts with what you can already do and focuses on the step you’re missing. By default, it gives a complete explanation. If you want to work it out yourself, ask for one hint at a time.

**[Try the English prompt](./prompts/en.txt)** · [中文提示词](./prompts/zh-CN.txt) · [Get the skill](./skills/teach-from-scratch/)

## One question, two ways to learn

> Two classes averaged 90 and 70 on the same test. Why can’t I just average those numbers and say the students averaged 80?

**“Walk me through it.”**

You can if the classes are the same size. Now suppose 10 students averaged 90 and 30 students averaged 70. Taking the midpoint gives each class half the weight, even though the second class has three times as many students.

To count each student equally, recover the total points for each class, then divide by the total number of students.

```text
Total points     10 × 90 + 30 × 70 = 3,000
Total students   10 + 30 = 40
Overall average  3,000 ÷ 40 = 75
```

That’s a **weighted average**. The weights are the class sizes because we want each student to count once. The result is closer to 70 because three quarters of the students are in that class.

**“Give me one hint and wait.”**

> Imagine one student scored 90 and the other 99 students averaged 70. Would you expect the overall average to be 80, or much closer to 70?

The tutor stops here and waits for your answer.

## Quick start

Choose either the copy-and-paste prompt or the installable skill. Both use plain text.

### In a chat

1. Open the [English](./prompts/en.txt) or [Chinese](./prompts/zh-CN.txt) prompt and copy the full text.
2. Paste it into a chat, then add your question. If your app supports custom instructions, you can save it there for future conversations.

Try this after the example above.

```text
I understand why class size matters now. A store sold 8 notebooks at $3 each
and 2 at $5 each. How would I find the average price paid per notebook?
Give me one hint at a time. Let me choose the weights.
```

### In an agent that supports skills

- **Import from GitHub.** If your agent accepts a repository and a skill path, choose this repository and enter `skills/teach-from-scratch`.
- **Install manually.** Download and extract the repository. Copy the entire [teach-from-scratch](./skills/teach-from-scratch/) folder into your agent’s skills directory. Keep `SKILL.md` directly inside that folder.

Select `teach-from-scratch` in your agent. In a client that supports `$skill-name` mentions, try this request.

```text
$teach-from-scratch I know how to calculate a mean. Explain when averaging
two group means gives the wrong answer. Use a small example and finish
the explanation in one reply.
```

The [skill instructions](./skills/teach-from-scratch/SKILL.md) are written in Chinese and direct the tutor to follow your language preference. The [Codex interface metadata](./skills/teach-from-scratch/agents/openai.yaml) is optional for other clients. If your client struggles with Chinese instructions, use the [standalone English prompt](./prompts/en.txt).

## Steer the explanation

| What you need | What you can say |
| --- | --- |
| Fill in a missing step | “I can multiply matrices. If `xᵀAy = xᵀy` for all real vectors `x` and `y`, why must `A = I`? Show just that step.” |
| Correct a misconception | “I thought a final *s* meant plural. In *She likes apples*, why do both *likes* and *apples* end in *s*?” |
| Understand a design choice | “Does the definition force this construction, or is it one way to meet the requirements?” |
| Try it independently | “Give me a new problem with the same underlying idea. Don’t tell me which technique to use.” |

## How the tutor decides what to explain

- **Start with evidence.** A previous mention of a concept doesn’t show that the learner can use it. Their last successful step is a better starting point.
- **Make the key move visible.** Change one condition in a familiar example, explain what changes, and connect each new symbol to something concrete.
- **Show the limits.** Separate definitions, assumptions, proofs and choices. An example can suggest a pattern. A general claim needs an argument.
- **Return to the original task.** After explaining a prerequisite, revisit the exact line of code, sentence or equation that prompted the question.
- **Adapt to feedback.** If an explanation misses the mark, preserve what the learner got right and try a different example at the first point of confusion.

One way to check your understanding is to change the question. In the class example, what if the school wanted each **class** to count equally? Which average would you report, and why?
