# Signing Borrow Transactions (EVM)

Every Borrow transaction is an unsigned EVM transaction that your app signs. This file
covers the payload, the two ways to submit, and signing code for server-side signers
(viem, ethers, Python `eth-account`) and browser wallets (wagmi).

The TypeScript snippets import from `./borrow-api` and `./borrow-runner` (both in
[`quickstart-lifecycle.md`](./quickstart-lifecycle.md)) and from `./payload` (below).
Rename the modules to fit the project.

---

## The Payload

Each item in `transactions[]` has `signingFormat: "EVM_TRANSACTION"`, a `chainId` string
(for example `"8453"`) and a `signablePayload`, which is a JSON **string**:

```json
{"from":"0xUser...","to":"0xContract...","data":"0x617ba037...","gasLimit":"350000"}
```

| Key | Notes |
|---|---|
| `from` | The user's address. Check it matches your signer before signing. |
| `to` | Target contract (token, pool, Morpho, wrapper, allocator or bundler). |
| `data` | Calldata. |
| `gasLimit` | Gas limit as a decimal string. |
| `value` | Native amount in wei, usually a decimal string but sometimes the number `0` (on `BUNDLE`). It can appear on `WRAP`, `BUNDLE` and a Lista native-collateral `SUPPLY`. Parse it with `BigInt(String(value))`. |

There is no `nonce`, `type` or fee field. Some payloads also carry `chainId`; ignore it and
any other extra key, and take the chain id from the transaction's `chainId`. The signer
sets the nonce and EIP-1559 fees. Confirm the keys against a live response before you rely
on them.

When the API cannot estimate gas, for example because the transaction depends on an
earlier one in the same action (a `SUPPLY` after its `APPROVAL`), it uses a fixed gas
limit. Pass `gasLimit` through as the gas limit; do not lower it. A fixed gas limit can
also mean the transaction will revert. Check wallet balances and the simulate `outcome`
before building.

The payload rule in SKILL.md applies: never change `to`, `data`, `value` or `gasLimit`.
Renaming `gasLimit` to `gas` or converting a string to a `BigInt` for a library is fine. If
something is wrong, build a new action.

Before signing, check:

- `signingFormat` is `EVM_TRANSACTION` (anything else is out of scope for this skill).
- `from` equals the signer's address, ignoring case.
- The signer or RPC is on the chain in `chainId`.

Save as `payload.ts`. Signers throw `NotSentError` (from the runner) for checks that fail
before anything reaches the wallet, so the runner knows nothing was broadcast.

```typescript
import type { Address, Hex } from "viem";
import { NotSentError, type BorrowTransaction } from "./borrow-runner";

export type EvmPayload = {
  from: Address;
  to: Address;
  data: Hex;
  gasLimit?: string | number;
  value?: string | number;
};

export function parseEvmPayload(transaction: BorrowTransaction): EvmPayload {
  if (transaction.signingFormat !== "EVM_TRANSACTION" || transaction.signablePayload === undefined) {
    throw new NotSentError(`Unsupported transaction ${transaction.id} (${transaction.signingFormat})`);
  }
  const payload = transaction.signablePayload;
  return (typeof payload === "string" ? JSON.parse(payload) : payload) as EvmPayload;
}

/** The fields to pass to viem's sendTransaction or prepareTransactionRequest. */
export function toViemRequest(payload: EvmPayload) {
  return {
    to: payload.to,
    data: payload.data,
    ...(payload.gasLimit !== undefined ? { gas: BigInt(String(payload.gasLimit)) } : {}),
    ...(payload.value !== undefined ? { value: BigInt(String(payload.value)) } : {}),
  };
}
```

---

## `transactionHash` or `signedPayload`

`POST /v1/transactions/{transactionId}/submit` takes exactly one of:

| Field | Use when | Who broadcasts |
|---|---|---|
| `transactionHash` | Your wallet or signer broadcasts (browser wallets, viem or ethers with an RPC, most custody APIs). | You. Save the hash, then report it right after the broadcast. |
| `signedPayload` | Your signer only signs and returns a raw transaction (HSM, KMS, some MPC setups). | Yield.xyz. Send the serialized signed transaction as a `0x` hex string. |

With `transactionHash`, the transaction is on its way before submit is called. If submit
then fails or the page reloads, the transaction stays `CREATED`, and signing it again would
send it twice. The runner in [`quickstart-lifecycle.md`](./quickstart-lifecycle.md) saves
the hash first and submits the saved hash on resume.

If Yield.xyz fails to broadcast a `signedPayload`, the call returns `503` and the
transaction is marked `FAILED`; build a new action. Each transaction can be submitted once,
while it is `CREATED`.

Either way, wait for the transaction to be `CONFIRMED` (by polling the action) before
signing the next one. The runner does this; the functions below plug into it as
`signAndSend`.

---

## Server-Side: viem

Save as `viem-signer.ts`.

```typescript
import { createWalletClient, http, type Chain, type Hex } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { arbitrum, base, mainnet, optimism } from "viem/chains";
import { requireEnv } from "./borrow-api";
import { parseEvmPayload, toViemRequest } from "./payload";
import { NotSentError, type BorrowTransaction, type Submission } from "./borrow-runner";

// The networks your product supports, with an RPC URL for each.
const CHAINS: Record<number, { chain: Chain; rpcUrl: string | undefined }> = {
  [mainnet.id]: { chain: mainnet, rpcUrl: process.env.RPC_URL_ETHEREUM },
  [base.id]: { chain: base, rpcUrl: process.env.RPC_URL_BASE },
  [arbitrum.id]: { chain: arbitrum, rpcUrl: process.env.RPC_URL_ARBITRUM },
  [optimism.id]: { chain: optimism, rpcUrl: process.env.RPC_URL_OPTIMISM },
};

const account = privateKeyToAccount(requireEnv("SIGNER_PRIVATE_KEY") as Hex);

function walletFor(transaction: BorrowTransaction) {
  const entry = CHAINS[Number(transaction.chainId)];
  if (entry === undefined) throw new NotSentError(`No chain configured for chainId ${transaction.chainId}`);
  const payload = parseEvmPayload(transaction);
  if (payload.from.toLowerCase() !== account.address.toLowerCase()) {
    throw new NotSentError(`Transaction ${transaction.id} is for ${payload.from}, not the signer`);
  }
  const wallet = createWalletClient({ account, chain: entry.chain, transport: http(entry.rpcUrl) });
  return { wallet, request: toViemRequest(payload) };
}

/** Signs and broadcasts, then returns the hash for the submit call. */
export async function signAndSend(transaction: BorrowTransaction): Promise<Submission> {
  const { wallet, request } = walletFor(transaction);
  return { transactionHash: await wallet.sendTransaction(request) };
}

/** Signs only, for the signedPayload path where Yield.xyz broadcasts. */
export async function signOnly(transaction: BorrowTransaction): Promise<Submission> {
  const { wallet, request } = walletFor(transaction);
  return { signedPayload: await wallet.signTransaction(await wallet.prepareTransactionRequest(request)) };
}
```

viem fills the nonce and fees, and because the client has a `chain`, it checks the RPC is
on that chain before sending. Both functions check that `from` is the signer. A private
key in an environment variable is only for development and tests: in production, use your
custody, MPC or KMS signer behind the same `signAndSend` shape. Per the secrets rule, name
the variable and let the user add it to `.env`.

## Server-Side: ethers v6

The same flow with ethers. It differs from viem in the provider and the field names
(`gasLimit` instead of `gas`, and `chainId` passed explicitly so ethers checks the
provider's chain). This sample reads one RPC URL per chain id, such as `RPC_URL_8453`.

```typescript
import { ethers } from "ethers";
import { requireEnv } from "./borrow-api";
import { parseEvmPayload } from "./payload";
import { NotSentError, type BorrowTransaction, type Submission } from "./borrow-runner";

export async function signAndSend(transaction: BorrowTransaction): Promise<Submission> {
  const payload = parseEvmPayload(transaction);
  const provider = new ethers.JsonRpcProvider(requireEnv(`RPC_URL_${transaction.chainId}`));
  const wallet = new ethers.Wallet(requireEnv("SIGNER_PRIVATE_KEY"), provider);
  if (payload.from.toLowerCase() !== wallet.address.toLowerCase()) throw new NotSentError("Wrong signer");
  const response = await wallet.sendTransaction({
    to: payload.to,
    data: payload.data,
    chainId: BigInt(transaction.chainId), // ethers checks the provider is on this chain
    ...(payload.gasLimit !== undefined ? { gasLimit: BigInt(String(payload.gasLimit)) } : {}),
    ...(payload.value !== undefined ? { value: BigInt(String(payload.value)) } : {}),
  });
  return { transactionHash: response.hash };
}
```

## Browser Wallets: wagmi v2

Save as `wagmi-signer.ts`. Import the actions from `wagmi/actions` and pass the config
from `useConfig()`.

```typescript
import type { Config } from "wagmi";
import { getAccount, getWalletClient, switchChain } from "wagmi/actions";
import { parseEvmPayload, toViemRequest } from "./payload";
import { NotSentError, type BorrowTransaction, type Submission } from "./borrow-runner";

/** In a component: `const signer = browserSigner(useConfig());` */
export function browserSigner(config: Config) {
  return async (transaction: BorrowTransaction): Promise<Submission> => {
    const payload = parseEvmPayload(transaction);
    const chainId = Number(transaction.chainId);
    const { address, chainId: currentChainId } = getAccount(config);
    if (address === undefined || address.toLowerCase() !== payload.from.toLowerCase()) {
      throw new NotSentError("Connect the wallet the action was built for");
    }
    if (currentChainId !== chainId) {
      await switchChain(config, { chainId }); // the chain must be in config.chains
    }
    const walletClient = await getWalletClient(config, { chainId });
    return { transactionHash: await walletClient.sendTransaction(toViemRequest(payload)) };
  };
}
```

Notes for browser wallets:

- Each transaction opens its own wallet prompt. Show a step list (for example "Approve
  USDC", "Supply WETH", "Borrow USDC") built from `transactions[].type` so the user knows
  what comes next.
- Do not wait on the wallet's own receipt helper; poll the action instead.
- **Rejection.** A declined prompt throws `UserRejectedRequestError` (code `4001`). The
  transaction stays `CREATED`; show "Try again", not a failure. The runner returns
  `rejected` for it.
- **Speed-up or cancel in the wallet.** The wallet replaces the transaction with a new
  hash, and the hash your app reported never confirms, so the action ends `STALE`. Read
  positions to see what happened, then build a new action.
- **The key.** The browser calls your own backend route (see the API key rule and the
  Next.js route in [`quickstart-lifecycle.md`](./quickstart-lifecycle.md)).
- **The widget.** The widget's `signTypedData` is a requirement of the widget's provider
  interface only. REST Borrow on EVM returns no EIP-712 payloads.

## Resuming in the Browser

```typescript
import { createBorrowApi } from "./borrow-api";
import { browserStore, runBorrowAction, type BorrowAction, type RunResult } from "./borrow-runner";
import { browserSigner } from "./wagmi-signer";
import type { Config } from "wagmi";

// Browser: calls your own route, which adds the key on the server.
export const borrowApi = createBorrowApi({ baseUrl: "/api/borrow" });

type Page<T> = { items: T[]; total: number; offset: number; limit: number };

export async function startBorrow(config: Config, body: object): Promise<RunResult> {
  const created = await borrowApi<BorrowAction>("/actions", { method: "POST", body: JSON.stringify(body) });
  localStorage.setItem("borrow:actionId", created.id);
  return runBorrowAction(borrowApi, created.id, browserSigner(config), browserStore);
}

/** On page load: actions this wallet left in flight. */
export async function findInFlight(address: string): Promise<BorrowAction[]> {
  const params = new URLSearchParams({ address, statuses: "CREATED,PROCESSING,STALE" });
  const page = await borrowApi<Page<BorrowAction>>(`/actions?${params}`);
  return page.items;
}
```

- **Resume.** Store the action id in `localStorage`, and use `browserStore` for the
  runner. On load, find in-flight actions with
  `GET /v1/actions?address=<0x…>&statuses=CREATED,PROCESSING,STALE` and call the runner
  again with each action id you want to continue.
- **No cancel.** There is no cancel endpoint. An abandoned `CREATED` action is harmless,
  so build a new action rather than reusing an old one the user walked away from.
- **Stale metadata.** An old action's `metadata` describes the position when it was built.
  Before continuing one whose next transaction is `BORROW` or `WITHDRAW`, simulate again
  (`integrationId`, `action`, `address`, and `rawArguments` as `args`) and show the new
  health factor.

---

## Backend Signing in Python (`requests` + `eth-account`)

This sample builds an action, signs each transaction with `eth-account`, lets Yield.xyz
broadcast it through `signedPayload`, and waits for each to confirm before the next. It
reads the nonce and fees over JSON-RPC with `requests`, so it needs no other packages.
It needs `eth-account` 0.13 or later (for `raw_transaction`) and an RPC URL for the
market's network.

```python
import json
import os
import time

import requests
from eth_account import Account
from eth_utils import to_checksum_address  # installed with eth-account

BORROW_API = "https://borrow.yield.xyz/v1"
HEADERS = {"x-api-key": os.environ["YIELD_API_KEY"], "content-type": "application/json"}
RPC_URL = os.environ["RPC_URL"]  # RPC for the market's network
account = Account.from_key(os.environ["SIGNER_PRIVATE_KEY"])


def api(method, path, body=None):
    response = requests.request(method, f"{BORROW_API}{path}", headers=HEADERS, json=body, timeout=30)
    try:
        data = response.json() if response.content else None
    except ValueError:
        data = None
    if not response.ok:
        data = data if isinstance(data, dict) else {}
        detail = (
            (data.get("details") or {}).get("reason")
            or "; ".join((data.get("validation") or {}).get("message") or [])
            or data.get("message")
            or response.reason
        )
        raise RuntimeError(f"Borrow API {response.status_code} on {path}: {detail}")
    return data


def rpc(method, params):
    response = requests.post(
        RPC_URL, json={"jsonrpc": "2.0", "id": 1, "method": method, "params": params}, timeout=15
    )
    response.raise_for_status()
    body = response.json()
    if "error" in body:
        raise RuntimeError(f"RPC {method} failed: {body['error']}")
    return body["result"]


def to_int(value):
    return int(value, 16) if str(value).startswith("0x") else int(value)


def sign(transaction):
    if transaction.get("signingFormat") != "EVM_TRANSACTION":
        raise RuntimeError(f"Unsupported signing format on {transaction['id']}")
    payload = transaction["signablePayload"]
    payload = json.loads(payload) if isinstance(payload, str) else payload
    if payload["from"].lower() != account.address.lower():
        raise RuntimeError("signablePayload.from does not match the signer")
    chain_id = int(transaction["chainId"])
    if int(rpc("eth_chainId", []), 16) != chain_id:
        raise RuntimeError("RPC_URL is on a different chain than the transaction")

    unsigned = {
        "chainId": chain_id,
        "nonce": int(rpc("eth_getTransactionCount", [account.address, "pending"]), 16),
        "to": to_checksum_address(payload["to"]),  # same address, checksummed for eth-account
        "data": payload["data"],
        "value": to_int(payload.get("value", "0")),
        "gas": to_int(payload["gasLimit"]),  # eth-account calls the gas limit "gas"
    }
    base_fee = rpc("eth_getBlockByNumber", ["latest", False]).get("baseFeePerGas")
    if base_fee is not None:
        priority = int(rpc("eth_maxPriorityFeePerGas", []), 16)
        unsigned.update(type=2, maxPriorityFeePerGas=priority, maxFeePerGas=2 * int(base_fee, 16) + priority)
    else:
        unsigned["gasPrice"] = int(rpc("eth_gasPrice", []), 16)

    signed = account.sign_transaction(unsigned)
    return "0x" + bytes(signed.raw_transaction).hex()


def wait_for(action_id, transaction_id, timeout_s=1800, poll_s=3):
    """Returns ("confirmed", action), or ("delayed", action) if it is still pending at the timeout."""
    deadline = time.time() + timeout_s
    while True:
        action = api("GET", f"/actions/{action_id}")
        transaction = next(t for t in action["transactions"] if t["id"] == transaction_id)
        if transaction["status"] in ("CONFIRMED", "SKIPPED"):
            return "confirmed", action
        if transaction["status"] == "FAILED" or action["status"] == "FAILED":
            raise RuntimeError(f"{transaction['type']} failed; build a new action")
        if time.time() >= deadline:
            return "delayed", action  # still pending: run again later with the same action id
        time.sleep(poll_s)


def run(action):
    for transaction in action["transactions"]:
        current = next(t for t in api("GET", f"/actions/{action['id']}")["transactions"] if t["id"] == transaction["id"])
        if current["status"] in ("CONFIRMED", "SKIPPED"):
            continue
        if current["status"] == "FAILED":
            raise RuntimeError(f"{current['type']} failed; build a new action")
        if current["status"] == "CREATED":
            result = api("POST", f"/transactions/{current['id']}/submit", {"signedPayload": sign(current)})
            print(f"{current['type']}: {result['link']}")
        state, latest = wait_for(action["id"], current["id"])
        if state == "delayed":
            return {"kind": "delayed", "action_id": action["id"], "action": latest}
    return {"kind": "success", "action_id": action["id"], "action": api("GET", f"/actions/{action['id']}")}


if __name__ == "__main__":
    body = {
        "integrationId": "morpho-blue-borrow",
        "action": "borrow",
        "address": account.address,
        "args": {"marketId": os.environ["MARKET_ID"], "amount": "10", "collateralAmount": "0.001"},
    }
    preview = api("POST", "/actions/simulate", body)
    print("Predicted health factor:", preview["outcome"]["predictedHealthFactor"])
    action = api("POST", "/actions", body)
    result = run(action)
    print(f"{result['kind']}: action {result['action_id']} is {result['action']['status']}")
```

Because Yield.xyz broadcasts here, a run that stops after signing has sent nothing: a
transaction that is still `CREATED` on the next run can be signed again. To broadcast
yourself instead, send `signed.raw_transaction` with `eth_sendRawTransaction`, save the
hash, and submit `{"transactionHash": <hash>}`; then submit the saved hash on a rerun
instead of signing again, as the TypeScript runner does. In production, replace the private
key with your custody or KMS signer and keep the same order: sign, submit, wait for
`CONFIRMED`, next.
