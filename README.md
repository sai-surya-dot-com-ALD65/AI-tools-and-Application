# AI-tools-and-Application
AI Tools and Applications: Detailed steps for creating a GitHub account, opening a new repository, and using Copilot in a Codespace.

# GitHub, Codespaces, and Copilot Free: Step-by-Step

This guide takes you from a new GitHub account to editing a project in a browser-based Codespace with GitHub Copilot Free. The steps use GitHub.com and the browser version of Visual Studio Code. Button labels can change slightly as GitHub updates its interface.

## Before you start

You need:

- A web browser and an email address you can open to verify your account.
- A personal GitHub account. A GitHub Free personal account is enough for the steps here.
- Internet access. You do not need to install Git or Visual Studio Code on your computer for this browser workflow.

A few useful terms:

- **Repository (repo):** a project folder hosted on GitHub. It can hold code, documents, and project history.
- **Codespace:** a development computer in the cloud that opens in a browser editor based on Visual Studio Code.
- **Copilot:** GitHub's AI coding assistant. Copilot Free is a separate free plan from GitHub Free, and its usage is limited each month.
- **Commit:** a saved checkpoint of your changes in the repository.

## Part 1: Create your GitHub account

1. Open [github.com/signup](https://github.com/signup).
2. Enter an email address you can access. You may instead choose **Continue with Google** or **Continue with Apple** if those buttons are offered and you prefer that sign-in method.
3. Create a strong, unique password if the form asks you to make one. A password manager can generate and store it.
4. Choose a username. It becomes part of your profile address and repository URLs. If GitHub says the name is unavailable, try another variation.
5. Complete any verification or signup prompts shown on screen.
6. Open the verification email from GitHub and follow its verification link or enter its code on GitHub. Check your spam folder if it does not appear.
7. Finish the remaining onboarding questions. You can choose the free personal option; you do not need to start a paid plan for this walkthrough.
8. Once you reach your GitHub dashboard, confirm that you are signed in by checking your avatar or profile menu in the top-right corner.

**Account security:** GitHub recommends enabling two-factor authentication (2FA). After setup, open your avatar menu → **Settings** → **Password and authentication** (or the similarly named security section) and follow the two-factor authentication setup. Save any recovery codes somewhere secure.

## Part 2: Sign in later

1. Go to [github.com/login](https://github.com/login).
2. Enter your GitHub username or verified email address and password, then choose **Sign in**. If you created the account with Google or Apple, select that sign-in option when shown.
3. If prompted, complete 2FA using your authenticator app, security key, or another method you configured.
4. Check the profile menu in the top-right corner to confirm you are in the correct account.
5. On a shared or public computer, sign out from the profile menu when finished. Avoid saving your password in a shared browser.

## Part 3: Create a new repository

1. While signed in, go to your dashboard or click the **+** button in the top-right corner.
2. Choose **New repository**. You can also open [github.com/new](https://github.com/new).
3. Under **Owner**, select your personal username unless you intentionally want the repository under an organization.
4. In **Repository name**, enter a short name, such as `my-first-project`. Use letters, numbers, hyphens, underscores, or periods; avoid spaces for simplicity.
5. Optionally add a short description, such as “A small practice project for learning GitHub.”
6. Choose visibility:
   - **Public** means anyone can view the repository. Use this for practice material you are comfortable sharing.
   - **Private** means only you and people you explicitly grant access can view it.
7. For a beginner-friendly first repository, tick **Add a README file**. A README gives the repository an initial file and makes its default branch ready for Codespaces.
8. You may choose a `.gitignore` template if you already know the language or framework. Otherwise, leave it unselected; you can add one later.
9. You may choose a license if you intend to share and reuse code. If you are unsure, leave it blank for now.
10. Review the owner, name, and visibility, then click **Create repository**.
11. On the new repository page, confirm that the README is visible and that the repository name appears near the top. Copy or bookmark the page address if useful.

**Privacy check:** Do not put passwords, API keys, private data, or personal information in a public repository. Treat anything committed to a public repository as visible to everyone.

## Part 4: Open a Codespace for the repository

1. Open the repository page you just created.
2. Make sure its default branch is selected. For a new repository, this is usually `main`; the branch selector sits above the file list.
3. Click the green **Code** button.
4. In the menu, select the **Codespaces** tab.
5. Check the billing note in the dialog so you know which account will pay for the Codespace. For a repository under your personal account, usage normally draws from your personal Codespaces allowance.
6. Click **Create codespace on main** (or the button naming your selected branch). If you see **New with options**, the defaults are fine for a first project; select a basic machine if machine choices are presented.
7. Wait while GitHub provisions the cloud environment. The first launch may take a few minutes. GitHub will open a browser editor when it is ready.
8. If a welcome or trust prompt appears, review it. For your own new repository, proceed with the normal setup.
9. Confirm that the editor has opened your repository. The left Explorer panel should show files such as `README.md`; an editor area opens in the center.

If the page does not open automatically, visit [github.com/codespaces](https://github.com/codespaces), find the new Codespace in the list, and choose **Open in browser**. If creation is unavailable, confirm you selected a repository and branch you can access, and review the billing note and remaining included usage.

## Part 5: Turn on GitHub Copilot Free

Copilot Free must be activated on your GitHub account, then its editor extension must be available in the Codespace.

1. Open [github.com/features/copilot/plans](https://github.com/features/copilot/plans) or find **Copilot** under your GitHub account settings.
2. Choose **Copilot Free** / **Get started for free** if it is offered. Follow the prompts to activate the free plan. Review the plan and any billing screen; do not choose a paid upgrade if you only want the free tier.
3. Return to your Codespace browser tab and wait for the editor to finish loading.
4. In the Codespace editor, open the **Extensions** view by clicking the four-square Extensions icon in the left activity bar. If you do not see it, open the menu or use `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac).
5. Search the Extensions Marketplace for **GitHub Copilot**. Choose the official extension published by GitHub and select **Install** if it is not already installed.
6. If prompted, sign in or authorize the extension with the same GitHub account that has Copilot Free. Follow the browser authorization prompt, then return to the Codespace.
7. If the editor asks to reload or reconnect, do so. Look for the Copilot icon or status in the editor. Open Copilot Chat from its icon or the chat/speech-bubble control.
8. If the chat panel offers a model or plan choice, use the available default/automatic selection for Copilot Free. Free-plan features and available models can change over time.
9. If Copilot is already installed but inactive, open the Accounts/profile icon in the editor and check that the connected GitHub account is the one with Copilot Free enabled.

You can also enable Settings Sync in VS Code if you want extensions and editor preferences to follow you between Codespaces. That is optional; installing Copilot in this Codespace is enough to begin.

## Part 6: Try Copilot on a small task

Start with a clear, limited request. For example, in Copilot Chat type:

> Explain what the files in this repository do. Please do not change any files yet.

Then try a code task after adding a file:

1. In the Explorer panel, click **New File** and name it `hello.py` (or choose a language you want to try).
2. Open the file and enter a comment such as `# Print a friendly greeting`.
3. On the next line, begin typing `print(` or open Copilot Chat and ask: “Show me a short Python example that prints Hello, GitHub. Explain each line.”
4. Review the suggestion before accepting it. Copilot may show an inline completion in gray text; press `Tab` to accept when you want it, or keep typing to ignore it.
5. In Chat, ask follow-up questions like “Explain this in beginner terms” or “What is one simple improvement?”
6. Treat Copilot's output as a draft. Read the code, run it, and ask for an explanation if something is unclear. Do not paste secrets or sensitive information into prompts.

To run a Python example, open **Terminal → New Terminal** from the menu and enter `python hello.py`. If that command is not available, the Codespace may not include Python in its current environment; you can still use Copilot to understand the code or choose a repository template that includes Python.

## Part 7: Save your work to GitHub

A file in the Codespace is not yet a saved repository checkpoint. Commit and push it to GitHub:

1. Save the file with `Ctrl+S` (Windows/Linux) or `Cmd+S` (Mac).
2. Click the **Source Control** icon on the left (the branching-lines icon). Your new or changed file should appear under **Changes**.
3. If asked to configure Git identity, follow the prompt. GitHub Codespaces may configure it from your account automatically.
4. Type a short commit message in the message box, such as `Add greeting example`.
5. Click **Commit** (checkmark) and confirm if prompted to stage the changes.
6. If the editor offers **Sync Changes** or **Push**, choose it to send the commit to GitHub. Confirm any first-time authorization prompt.
7. Refresh the repository page on GitHub and check that the new file and commit appear.

## Part 8: Stop and reopen the Codespace

1. When you are done, save and commit/push any work you want to keep.
2. Go to [github.com/codespaces](https://github.com/codespaces) or use the Codespaces menu in GitHub.
3. Use the Codespace menu to **Stop** it when you are finished. Closing the browser tab may not immediately stop the cloud computer.
4. Later, return to the Codespaces page and choose **Open in browser** next to the existing Codespace. Your uncommitted files may still be on its disk, but committing and pushing creates a durable copy in the repository.
5. Delete Codespaces you no longer need from that page if you want to reclaim storage. Deletion is permanent for unpushed/uncommitted work in that Codespace, so check your repository first.

## Free usage and avoiding surprise charges

Free plans have separate limits:

- **GitHub Free personal account:** GitHub currently lists 120 Codespaces core hours and 15 GB-month of Codespaces storage each month. Core hours depend on machine size: a two-core machine running for one hour uses two core hours. Storage is counted over time while Codespaces exist.
- **Copilot Free:** GitHub currently lists 2,000 code completions per month; Copilot Free also has limited chat/agent usage. The exact chat allowance and feature availability can change, so check the live plan page and usage settings.
- These Copilot limits are separate from Codespaces compute and storage limits. Using Copilot does not make the Codespace itself free beyond its included allowance.
- To keep Codespaces usage down, stop the Codespace when you finish, use a smaller machine when available, and review usage at [github.com/settings/billing](https://github.com/settings/billing).
- Do not add a payment method or set a spending budget unless you understand that it can allow usage beyond the included quota to be billed. Without a valid payment method, GitHub says usage is restricted when the free Codespaces quota is exhausted.

## Quick troubleshooting

- **I cannot sign in:** confirm the username/email, password, and 2FA method. Use GitHub's account recovery flow if needed; never share a verification code with another person.
- **The verification email did not arrive:** check spam and verify that you entered the right email. Try GitHub's resend option.
- **The Codespaces tab or create button is missing:** confirm that you are on the repository page, signed in, and on a non-empty branch. Check whether your included Codespaces usage is exhausted or repository policy restricts Codespaces.
- **Codespace is taking a long time:** allow provisioning to finish, then check [github.com/codespaces](https://github.com/codespaces) for its status. GitHub documents occasional temporary provisioning failures.
- **Copilot asks you to upgrade:** check that Copilot Free was activated on the same account signed into the editor. Check your monthly usage; free limits may have been reached.
- **Copilot extension cannot be found:** search the Extensions Marketplace for the official GitHub-published extension, verify network access, and reload the Codespace.
- **I do not see my file on GitHub:** save it, commit it in Source Control, and push/sync the commit. A Codespace edit alone does not publish a commit.

## Official references

- [Create a GitHub account](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github)
- [Create a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
- [Create a Codespace for a repository](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository)
- [Use GitHub Copilot in Codespaces](https://docs.github.com/en/codespaces/reference/using-github-copilot-in-github-codespaces)
- [Copilot billing and usage](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing)
- [Codespaces included usage](https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-included-usage)
- [GitHub product usage allowances](https://docs.github.com/en/billing/reference/product-usage-included)
