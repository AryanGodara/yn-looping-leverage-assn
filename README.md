# ERC4626 Aave Vault

## Directory Structure

```txt
src/
├── VaultCore.sol            # Main ERC4626 vault implementation
├── AaveV3Strategy.sol       # Aave V3 yield strategy
├── interfaces/
│   └── IStrategy.sol        # Strategy interface
├── deploy/
│   └── BaseDeployScript.sol # Base deployment script
└── test/
    ├── e2e/                 # End-to-end tests
    └── unit/                # Unit tests
```

## Installation

Tooling required:

- [Foundry](https://github.com/gakonst/foundry)
- Make
- [Bun](https://bun.sh/) (`curl -fsSL https://bun.sh/install | bash`)

## Configuration

Run `make setup` and customize `.env` if necessary.

By default:

- `PRIVATE_KEY_LOCAL` is set the to the first Anvil devnet account (seeded by ETH)

## Makefile Commands

### Lifecycle

- `cd ../.. && make setup` — initialize libraries and npm packages
- `make setup` — sets up symlinks & copies `.env.example` to `.env` if `.env` does not exist
- `make build` — build your project
- `make watch` — watch files and re-run tests on temp local devnet
- `make clean` — remove compiled files

### Testing

- `make test` — run tests on temp local devnet
- `make test-gas` — run tests and show gas report on temp local devnet
- `make test-fork` — run tests and show gas report using `$(RPC_$(CONFIG))` as RPC endpoint

### Code Quality

- `make check` — checks formatting & linting, but do not change files
- `make format` — formats code & applies lint fixes
- `make solhint` — applies lint fixes
- `make solhint-check` — checks linting
- `make forge-fmt` — formats code
- `make forge-fmt-check` — check formatting

### Deployment

- `make anvil` — run local Anvil devnet on port 31337
- `make validate-upgrades` — uses OpenZeppelin Upgrades to perform checks related to upgradeability (automatically called by `make deploy`)

---

- `make deploy` — executes a deploy script to deploy contracts to the chain, with many options (env variables):
  - `$CONFIG` — the configuration to use (one of `LOCAL` (default), `TEST`, `MAIN`)
  - `$(RPC_($CONFIG))` (e.g. `$RPC_LOCAL`) — the RPC endpoint to use in the given config
  - `$(USE_FOUNDRY_ACCOUNT)` — whether to use Foundry accounts (otherwise, use env variable keys)
  - If using Foundry accounts:
    - `$(ACCOUNT_$(CONFIG))` — the name of the account to use in the given config
    - `$(PASSFILE_$(CONFIG))` — the path to a file containing the password for the account
  - Otherwise:
    - `$(PRIVATE_KEY_$(CONFIG))` — the private key to use for the given config
  - `$MODE` — one of `deploy` (default), `dry`, `resume`
    - `deploy` deploys normally
    - `dry` does a dry run (does not send transactions)
    - `resume` resumes the last deployment
  - `$DEPLOY_SCRIPT` — the basename of the deploy script to use from the deployment (looked in up `src/deploy`, defaults to `DeployL1Upgradeable.s.sol`)
  - `$(VERIFY_$(CONFIG))` — whether to verify the contracts on Etherscan in the given config
    - `$ETHERSCAN_API_KEY` — the Etherscan API key to use for verification

---

- `make save-deployment` — saves information related to the latest deployment to `deployment/$DEPLOYMENT_NAME`:
  - a mapping of contract aliases to addresses in `deployment.json`
    - The aliases are specified in the deploy script, they're necessary because we could deploy multiple copy of the same contract.
    - We also want to be able to map to a different ABI in the case of proxys.
  - a mapping of contract aliases to contract names in `abiMap.json`
  - a mapping of contract names to their ABIs in `abis.json`
  - `$DEPLOYMENT_NAME` defaults to `$CONFIG`
  - also reads `$DEPLOY_SCRIPT` and `$(RPC_$(CONFIG))` to know which deployment to save

Note that we don't currently support verification of contracts separate from deployment. This
requires knowing the constructor arguments, and these are not saved automatically — we would have to
log them from the deploy script.

To use Foundry accounts, run:

```sh
cast wallet import <account-name> --interactive
```

Then copy your private key in, set a password (don't reuse), and save the password in
`.password.local` (or any other file that you specify in `$(PASSFILE_$(CONFIG))`. Set the account
name in `$(ACCOUNT_$(CONFIG))`.

Full example for the `LOCAL` config with the first Anvil key:

```sh
cast wallet import test-account-0 --interactive
echo "password" > .password.local

# save in .env:
ACCOUNT_LOCAL=test-account-0
PASSFILE_LOCAL=.password.local
USE_FOUNDRY_ACCOUNT=true
```
