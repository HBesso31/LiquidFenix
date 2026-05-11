# Aragon CLI DAICO Course

This guide is a beginner-friendly course plan for configuring a Liquid Fenix style DAICO with the legacy Aragon stack, Open Enterprise apps, and a continuous fundraising phase.

## Status and scope

The original bounty refers to Rinkeby, Aragon CLI, and Open Enterprise apps. Those are legacy tools:

- Rinkeby is no longer an active Ethereum test network.
- Aragon CLI is part of the legacy Aragon stack, not the current Aragon OSx stack.
- Open Enterprise apps were published for legacy Aragon DAOs.
- Windows was not the primary supported environment for Aragon CLI. A Windows computer can still follow the course by using WSL or an equivalent Linux shell.

For that reason, this course is written as a reproducible training outline and checklist, not as financial, production, or mainnet deployment guidance. Do not use real funds or production DAO permissions while learning.

## Learning goals

By the end of the course, a participant should be able to:

1. Prepare a Windows computer for legacy Aragon CLI work.
2. Install and verify the Aragon CLI toolchain.
3. Create or connect to a legacy Aragon DAO.
4. Install Open Enterprise apps into that DAO.
5. Find app proxy addresses and configure permissions through Aragon ACL commands.
6. Plan the upgrade path from a basic Open Enterprise DAO to a continuous fundraising DAICO.
7. Repeat the configuration using their own DAO name, app addresses, and governance settings.

## Course format

Recommended delivery:

1. Session 1: Environment setup and CLI basics.
2. Session 2: DAO creation and Open Enterprise app installation.
3. Session 3: Permissions, governance flow, and continuous fundraising configuration.
4. Feedback session 1: Verify each participant can reproduce the install.
5. Feedback session 2: Review each participant's DAO configuration choices.

Each recorded video should show the full terminal window, the wallet or signer prompt, and the DAO UI after each major command. When a participant must replace a value, pause and show the value source before continuing.

## Prerequisites

Use a Windows computer with one of these terminal options:

- Recommended: Windows Subsystem for Linux with Ubuntu.
- Acceptable for historical reproduction: Git Bash or PowerShell with the required build tools.

Install these tools before starting:

- Git.
- Node.js 12.x through a version manager.
- Yarn.
- Python and native build tools required by older Node packages.
- IPFS or the Aragon CLI IPFS helper.
- A browser wallet or signer supported by the legacy Aragon guide.

For WSL, the setup path is:

```bash
sudo apt update
sudo apt install -y git curl build-essential python
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 12.7.0
nvm use 12.7.0
npm install --global yarn
```

Verify the versions:

```bash
node --version
npm --version
yarn --version
git --version
```

Expected result: `node --version` prints a `v12.x` version.

## Install Aragon CLI

Install the legacy CLI:

```bash
npm install --global @aragon/cli
aragon --version
```

If IPFS is not installed globally, use the CLI helper:

```bash
aragon ipfs install
```

For training, start with local development commands before attempting any public network:

```bash
aragon devchain
```

Keep the devchain terminal open while using another terminal for DAO commands.

## Create a practice DAO

Use a disposable local practice DAO first. Do not use a personal mainnet wallet for the first walkthrough.

Create a variable for the DAO identifier used throughout the course:

```bash
dao=liquidfenix-practice
```

Follow the current legacy Aragon custom deployment guide for the exact DAO creation command supported by the installed CLI version. After deployment, list installed apps:

```bash
dao apps $dao --all
```

Record the proxy addresses for:

- Voting.
- Token Manager.
- Finance or Vault.
- Agent, if installed.
- Any Open Enterprise app added later.

Store them in a training worksheet, not in source control.

## Open Enterprise app installation pattern

Open Enterprise apps are installed into an existing legacy Aragon DAO with `dao install`. The general pattern is:

```bash
dao install $dao <app-name>.hatch.aragonpm.eth
```

Some app docs use Mainnet examples by default. For a supported historical test network, append the appropriate environment flag documented by Aragon CLI:

```bash
dao install $dao <app-name>.hatch.aragonpm.eth --environment aragon:<network>
```

After every install:

```bash
dao apps $dao --all
```

Then create the app permission required by that app. The common ACL shape is:

```bash
dao acl create $dao <app-proxy-address> <PERMISSION_NAME> <manager-address> <manager-address>
```

For a beginner course, use Voting as the manager for app changes after the initial setup. That makes future configuration changes require a DAO vote instead of a single trainer address.

## Suggested Open Enterprise modules

Install only the modules needed for the DAICO workflow being taught. A practical beginner sequence is:

1. About: describe the DAO purpose, project status, and links.
2. Projects: connect bounty or project work to governance.
3. Rewards: track contributor payouts or recurring rewards if the DAO uses that workflow.
4. Address Book: label trusted operational addresses.
5. Dot Voting or Allocations: teach prioritization if the organization needs lightweight preference signaling.

For each module, the video should cover:

- What the app does in one sentence.
- The install command.
- How to find the proxy address.
- The permission name required by the app docs.
- Who manages that permission.
- How to verify the app appears in the DAO UI.

## Continuous fundraising upgrade checklist

Continuous fundraising is the DAICO-specific part of the course. Treat it as an upgrade phase after the base DAO works.

Before upgrading, document:

- Token used for fundraising.
- Accepted reserve asset.
- Initial token supply.
- Beneficiary or reserve address.
- Governance body allowed to change fundraising parameters.
- Tap or spending limit rules.
- Refund, ragequit, or exit policy if the chosen app supports it.
- Emergency pause or shutdown authority.

Then perform the upgrade in this order:

1. Confirm the base DAO has Voting, Token Manager, Finance or Vault, and Agent if the fundraising app needs to execute external calls.
2. Install the continuous fundraising app package documented for the target deployment.
3. Record the app proxy address with `dao apps $dao --all`.
4. Create required permissions with Voting as the manager.
5. Configure fundraising parameters in the app UI or with the app's documented initialization command.
6. Run one small test contribution on a test network or local fork.
7. Run one governance change, such as updating a tap value, to prove the DAO controls the app.
8. Export screenshots and command output for the course notes.

Do not improvise contract parameters. If the exact continuous fundraising package, initialization arguments, or network deployment cannot be verified from the app documentation, stop the exercise and record the missing information.

## Trainer worksheet

Copy this table for each participant:

| Item | Value |
| --- | --- |
| Computer setup | WSL / Git Bash / PowerShell |
| Node version |  |
| Aragon CLI version |  |
| Network |  |
| DAO name or address |  |
| Voting proxy |  |
| Token Manager proxy |  |
| Finance or Vault proxy |  |
| Agent proxy |  |
| About proxy |  |
| Projects proxy |  |
| Rewards proxy |  |
| Continuous fundraising proxy |  |
| Voting support setting |  |
| Voting quorum setting |  |
| Fundraising reserve asset |  |
| Tap or spending limit |  |
| Emergency manager |  |

## Common troubleshooting

- If `node-gyp` fails, confirm Node 12.x and native build tools are active in the same terminal.
- If `aragon` is not found, confirm the global npm bin directory is on `PATH`.
- If the DAO UI does not show a new app, confirm the app permission was created.
- If a transaction is not shown in the signer, confirm the signer is on the same network as the CLI environment.
- If a command uses a real network, confirm that the account has test ETH for that network and that no private key is stored in the repository.

## References

- Aragon legacy CLI docs: https://legacy-docs.aragon.org/developers/tools/aragoncli
- Aragon custom deployment guide: https://legacy-docs.aragon.org/developers/tools/guides/custom-deploy
- Open Enterprise docs: https://autark.gitbook.io/open-enterprise/
- Open Enterprise About app install pattern: https://autark.gitbook.io/open-enterprise/apps/about
- Aragon Agent guide mentioned in the issue: https://hack.aragon.org/docs/guides-use-agent
