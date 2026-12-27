# Getting started with MY481

Welcome to MY481! We use the course GitHub organisation for materials and announcements.

**Complete all steps below before Week 1**. General course information is available on the [course website](https://lse-my481.github.io/).

> [!WARNING]
> **Use your five-digit LSE candidate number—not your nine-digit student ID.**
>
> You will need your candidate number throughout the course. You can find it in the Student LfY portal.

## 1. Create your course GitHub account

Create an **anonymised GitHub account** with a username in this exact format: `LSE-XXXXX-2627`. Replace `XXXXX` with your **five-digit candidate number**. Do not use your nine-digit student ID. The final four digits, `2627`, identify the 2026–27 academic year.

Then:

- Add your LSE email address to the account.
- Turn on two-factor authentication (2FA). You cannot join the course organisation without it.

You have completed this step when you have a GitHub account with: (1) a username in the correct format, (2) your LSE email connected to the account, and (3) 2FA enabled.

> [!TIP]
> We recommend applying for [GitHub Education](https://github.com/education) with your course GitHub account in order to access useful student benefits, like a free Pro account.

## 2. Complete the onboarding survey

Complete the [MY481 (WT2027) onboarding survey](https://forms.cloud.microsoft/e/6nnQxnzCWU).

When you complete the survey, fill in your course GitHub username carefully. The teaching team will use it to invite you to the course organisation.

The survey asks you to agree to two policies. Read them first: the [API access policy](api-access-policy.md) and the [responsible use policy](responsible-use-policy.md).

You have completed this step when you have submitted the survey.

## 3. Accept your invitation

The teaching team will review your survey response and send an invitation to your course GitHub account. This will not happen immediately.

When the invitation arrives, **accept it within 7 days**. You cannot access the course materials until you accept it.

You have completed this step when you can access private resources in the course GitHub organisation, such as <https://github.com/lse-my481/wt27-announcements>.

## 4. Enable notifications

After joining the organisation, open the `wt27-announcements` repository, available at <https://github.com/lse-my481/wt27-announcements>.

Select **Watch → All Activity**. This is how you will receive important course announcements and updates.

You have completed this step when the repository’s watch setting shows **All Activity**.

## 5. Install the course software

Follow the [setup guide](setup.md), which is written for macOS and Windows. It will guide you through installing:

- VS Code, the editor used in this course, with its Dev Containers extension
- Docker Desktop, which runs the course container
- Git
- Ollama, for running language models on your laptop

Python, the course packages, Quarto, OpenCode, Claude Code and Codex are all in the course container, which VS Code downloads for you. The guide includes a test, [`setup-test.qmd`](setup-test.qmd), that you run inside the container.

You have completed this step when the test ends with **`ALL CHECKS PASSED`** and you have worked through the self-study primer, [`my481-computational-foundations.qmd`](my481-computational-foundations.qmd), which is the last step of the guide.

Then follow [Set up your GitHub account and key](github-ssh.md), so that your laptop can download the course's private repositories. Its last check works only once you have accepted your invitation (step 3).

## How you will access language models

You will use language models in two ways in this course.

- **On your laptop, through Ollama.** You install Ollama in step 5. It runs small open-weight models on your own machine, at no cost.
- **In the cloud, through [OpenRouter](https://openrouter.ai/).** OpenRouter is a single service that gives access to models from many providers, including Anthropic and OpenAI. **We will give each of you an OpenRouter API key**, paid for by the course, with a limit on how much it can spend. You do not need to install anything or create an OpenRouter account. You will receive your key by email, as a one-time 1Password link, before the Week 2 seminar, once you have agreed to the API access policy in the onboarding survey.

Managing your spending is part of what you will learn. If you reach your limit and need more, follow the process in the API access policy.

Our main tool for working with models is **[OpenCode](https://opencode.ai/)**, an open-source "harness" that connects a model to your files and tools. It is already installed in the course container. We will show you how to connect it to your OpenRouter key in the seminars.

> [!WARNING]
> **Handle your API key with care.** Anyone who has your key can spend your budget. Treat it like a password: store it only where the seminars show you, never paste it into code, notebooks or chats, and never commit it to GitHub. We will cover this in Week 2.

## Get help

If you have not received your organisation invitation:

1. Check that you submitted the correct GitHub username.
2. Check that 2FA is enabled on your GitHub account.
3. Contact the teaching team if both are correct, or if your invitation has expired.