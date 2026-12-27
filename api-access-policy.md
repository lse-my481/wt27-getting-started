# MY481 API access policy

Winter Term 2027

Version: 26 December 2026

> [!IMPORTANT]
> This policy is a draft until Week 1 of Winter Term, and may be edited before then. All students who join the course must abide by it, including any edits made after they agreed to it.

In MY481, you will be given access to cloud language models via an OpenRouter API key. Read this policy before you receive your key. You must agree to it to receive a key (section 8). Every decision under this policy, including on spending limits and increases, is at the teaching team's discretion. The teaching team may update this policy at any time, as needed. The current version always applies, and you are bound by it.

## 1. What you are given

MY481 gives each enrolled student one **API key** for [OpenRouter](https://openrouter.ai/), a service that passes requests to models from many providers.

An API key is a long secret code. A program sends it with each request to a language model, so that the service knows whose account the request belongs to and whom to charge. Models are priced by the **token**, a small piece of text, often part of a word: you pay for the tokens you send and the tokens the model writes back. The course teaches you how to use the key and how to work out what a request costs.

- The course pays for the use of your key.
- Your key has a **spending limit**. When the limit is reached, requests made with the key are refused.
- Your key is labelled with your LSE username. The teaching team can see how much each key has spent, and, day by day, which models it used, how many requests it made and how many tokens they used.
- The teaching team compares each key's use with the use of other keys on the course, students' and instructors'. Use that is unusual by that comparison will be looked into, and you may be asked to explain it.
- You will receive your key by email, as a 1Password link that opens once and only for your LSE email address, before the Week 2 seminar, once you have agreed to this policy.

Models that run on your own laptop through Ollama, a program the course teaches you to use, need no key and cost nothing. This policy does not apply to them.

The course container also includes Claude Code and Codex, coding agents made by Anthropic and OpenAI. They are included for convenience, so that you can practise using a coding agent safely inside a container if you want to. You do not need to use them, and whether you use them does not affect your marks. To use them, sign in with a personal subscription of your own, if you have one: the course does not pay for them. Do not use your course key with them.

## 2. What the key is for

- Use your key only for MY481: lectures, seminars, the weekly exercises, the assessed project, and studying for the final exam.
- Do not use it for other courses, for your dissertation, for paid work or for personal projects.
- You may use any model on OpenRouter. The course materials will tell you which models you should use.

> **You are responsible for managing your budget.** Some models cost far more than others, and a few requests to an expensive model can use up a large part of your limit. Check a model's price before you use it.

## 3. Keeping your key safe

Anyone who has your key can spend your budget. You are responsible for your key from the moment you receive it.

You must:

- Follow good practice for storing secrets: keep the key in a password manager that is unlocked with your fingerprint or face, such as 1Password or your computer's own password manager. A password manager is an app that stores passwords and other secrets in encrypted form.
- Follow the course's instructions for using the key with the course software. They are given later in the course.
- Tell the teaching team **at once** if your key may have been seen by anyone else or copied anywhere it should not be (section 6).

**You must not:**

- Share your key with anyone, including other students on the course.
- Write the key into any file, such as a script, a notebook, a Quarto document or a note. You will be provided with instructions for how the key may be stored.
- Put the key in a Git repository (a folder whose saved versions Git keeps, and which you copy to GitHub), or anywhere on GitHub.
- Send the key through any messaging system, such as email, Teams, WhatsApp or a forum, or paste it into a prompt to a language model.
- Display the key on a screen that others can see, or in a screenshot or recording.
- Use another person's key.

## 4. Your budget, and keeping track of it

- You will be provided a spending limit, which will be released to you in phases during the term.
- Your key has one limit. Everything you use the key for, at any time, is spent from it.
- The limit is set so that a student who follows the course materials can complete every seminar, every weekly exercise and the assessed project within it.

**You must keep track of what your key has spent.** The course teaches three habits, and this policy requires them:

1. **Estimate before you run.** Before a job that makes many requests, work out roughly what it will cost: tokens per request, times the number of requests, times the price of the model.
2. **Test on a few cases first.** Run the job on a handful of inputs and read the token counts in the responses before running it on everything.
3. **Check what you have spent**, at least once a week and before and after any large job. A request with your key to `https://openrouter.ai/api/v1/key` returns what the key has spent and what remains of its limit. The course materials show how to send it.

**You must push your work to your course repositories on GitHub.** Pushing copies the saved versions of your work from your computer to GitHub; the course shows you how. The teaching team checks what a key has spent against the work in its owner's repositories, whenever it needs to. Work that was never pushed cannot account for spending. Push at the end of every working session in which you used your key.

The price of a model is part of choosing it. A task that a small, cheap model does well enough should not be sent to an expensive one.

Running out of budget because you did not estimate, test or check is your responsibility, and may be a reason to refuse an increase.

## 5. If you need more

To ask for a higher limit, email Ryan Hübert (r.hubert@lse.ac.uk) and Jon Cardoso-Silva (j.cardoso-silva@lse.ac.uk) from your LSE address. Your email must include a written request with all of the following, in enough detail for each item to be checked:

1. **What you have spent, and on what.** For each job you ran with the key: the date, the model, the number of requests, the tokens and the cost, and the task it was for. The figures must match your key's activity on OpenRouter.
2. **Where the work is.** The course repositories, and the commits (the saved versions of your work) that contain the work each job was for.
3. **What remains.** Each task you still have to do with the key, the model you will use and why, and an estimate of its cost with the calculation shown (tokens per request, times the number of requests, times the model's price), based on a test run on a few cases.
4. **The amount you are asking for.**

A request without this detail will not be considered. The teaching team aims to decide within five working days. Whether to grant an increase, and how much, is at its discretion.

Apply **before** you run out, and not on the day a piece of work is due. A key that has reached its limit stops working until a decision is made.

## 6. If your key is exposed, lost or misused

- Tell Ryan Hübert (r.hubert@lse.ac.uk) and Jon Cardoso-Silva (j.cardoso-silva@lse.ac.uk) at once, by email from your LSE address.
- The key will be cancelled and you will be given a new one.
- Spending by the key up to the moment you report the exposure counts against your budget. The new key's limit is what remained at that moment.
- The teaching team may cancel a key without notice if it appears to have been exposed, or to have been used in breach of this policy.

## 7. When your access ends

- Every key is cancelled on the day of the course's final exam, in the spring term.
- If you leave the course, your key is cancelled.
- Unspent budget has no value: it cannot be carried forward, transferred or paid out.

## 8. Your agreement

You agree to this policy by answering the question about it in the MY481 onboarding survey. By agreeing, you confirm that:

1. You have read this policy.
2. You will use your key only for MY481.
3. You will keep your key safe as section 3 describes, and report any exposure at once.
4. You will keep track of what your key spends, and push your work to your course repositories, as section 4 describes.
5. You understand that your key has a spending limit, that the teaching team can see what it has spent and compares it with other keys' use, and that it will be cancelled on the day of the final exam.
6. You understand that the teaching team may update this policy at any time, and that you are bound by the current version.
