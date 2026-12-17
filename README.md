# Arios plugin

Connect Claude, ChatGPT or Codex to Arios. The assistant registers your company from its registry
extract and prepares its KYC application. Once Arios approves the company, it reads your accounts
and bills, brings new invoices in, shows current bill advice with a link for you to review payment
terms, and prepares payments to your saved recipients for you to submit.

**The plugin never moves money.** It has no tool that submits a payment and no tool that approves
one. You submit every payment yourself in Arios, with the supplier and the amount in front of you.

## What it does

| Skill              | What happens                                                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `connect-arios`    | Reports the connection: the companies it was approved for, and what it can do in each one                             |
| `onboard-company`  | Registers a company after you confirm its details, prepares its application and answers compliance follow-up requests |
| `collect-bills`    | Stages supplied invoice sources and explicitly submits them for processing                                            |
| `spend-summary`    | Answers a spend question from your transaction feed                                                                   |
| `pay-bill`         | Reads current bill advice and payment state, then gives you the returned bill link                                    |
| `prepare-payment`  | Prepares a payment to a saved recipient for you to review, submit and approve in Arios                                |
| `invite-teammates` | Asks Arios to invite the people you name as members. You confirm the invitations in Arios                             |

The assistant picks the right skill from what you ask. In Claude Code you can also start one by its
name, for example `/arios:collect-bills`.

In Claude Code and Cowork, the `reader` agent answers questions about accounts, balances,
transactions and bills. It only reads.

## Install

| Client                                | Steps                                                                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Claude Code                           | Run `claude plugin install arios --marketplace arios-co/plugins`, then restart Claude Code                                     |
| claude.ai, Claude desktop app, Cowork | Open **Customize, Plugins**. Select **Add, Add marketplace** and enter `arios-co/plugins`. Install Arios                       |
| Codex CLI                             | Run `codex plugin marketplace add arios-co/plugins`, then `codex plugin add arios@arios`                                       |
| ChatGPT desktop app                   | Run `codex plugin marketplace add arios-co/plugins` and restart the app. Open **Plugins**, select the Arios source and install |
| ChatGPT on the web                    | A workspace admin imports `arios-co/plugins` under **Admin, Plugins**                                                          |

## Connect

1. Connect the Arios server. Your browser opens the Arios page.
   - Claude Code: run `/mcp`, select the `arios` server and authenticate.
   - claude.ai, Claude desktop app, Cowork: open the Arios plugin, then connect Arios on its
     **Connectors** tab.
   - Codex CLI: run `codex mcp login arios`.
   - ChatGPT: open the Arios plugin under **Plugins** and connect it.
2. Sign in to Arios, or sign up and verify your email. In production a new sign-up first waits for
   Arios to approve it. With no company role, approve registration access with no passkey. If you
   already belong to a company, approve the connection with your passkey. The page shows the
   companies and permissions you share.
3. Ask "What can you do in Arios?" to see what the connection can do.

You approve the connection again every 7 days. The assistant tells you when it needs the approval.

The connection never holds more than you hold. You can see it, rename it and revoke it in Arios,
under **Settings, Connected apps**.

The plugin holds no token and no password. Your Arios access lives in your client, from the browser
approval above.

## Open an Arios account

Ask "Open an Arios account for my company" and provide the registry extract. The assistant uploads
it, shows the extracted details and waits for you to confirm before registering. The extracted
registration number and country cannot be replaced here. If either is wrong, register in Arios.

After registration, approve access to the new company and its application. That approval needs a
passkey. Your first passkey added after registration can be used at once. The assistant then drafts
answers from your documents and asks you to confirm business activity and owners. You verify your
identity in Arios. The assistant waits for the result, so you do not have to tell it when you
finished. You then review and submit the application in Arios. The assistant answers later
compliance requests, and you submit each round yourself.

Registration is separate from verification, submission and approval. Financial tools wait until
Arios approves the company. In a client with no shell, the assistant gives you the Arios link so you
can add documents there. The same workflow can register a second company.

## Updates

| Client                                | How to update                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Claude Code                           | Run `claude plugin update arios@arios`, or turn on auto-update for the marketplace in `/plugin` |
| claude.ai, Claude desktop app, Cowork | Select **Check for updates** on the Arios marketplace, or turn on **Sync automatically**        |
| Codex CLI, ChatGPT desktop app        | Run `codex plugin marketplace upgrade`                                                          |

## What the assistant cannot do here

- Send, submit or approve a payment
- Submit or approve a KYC application, or verify your identity for you
- Save a supplier or choose the bank details a bill is paid to. A person chooses them in Arios
- Change a bill after processing handoff or turn a duplicate finding into a released hold
- Give a teammate a role other than member, or change or remove a role
- Work in a company you did not approve
- Read anything you cannot read yourself in Arios

Arios enforces each of these. They hold whether or not this plugin is installed.
