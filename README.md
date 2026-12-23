# Blockchain Foundations — Marabu Node and Miner

A TypeScript node and a multithreaded C++20 miner for the [Marabu protocol](https://www.marabu.dev/protocol). The node runs on Bun, exchanges transactions and blocks with peers, and maintains the state of the longest validated chain. The miner runs as a separate process.

## How the node works

1. **Peer discovery and synchronization.** The node exchanges peer lists, chain tips and mempool contents over TCP. When a peer announces an unknown object, the node requests it by ID.
2. **Validation and storage.** The node computes object IDs with BLAKE2s over canonical JSON. It verifies Ed25519 transaction signatures and checks block proof of work, timestamps and spending rules. It stores objects, block heights and unspent transaction outputs (UTXOs) in LevelDB.
3. **Chain selection.** When a longer chain arrives, the node finds the common ancestor and rebuilds the mempool against the new chain tip. It reconsiders transactions from the abandoned branch.
4. **Mining.** The node builds a block template from the current tip, pending transactions and a coinbase transaction. Connected miners receive fresh work when the tip changes. The node validates submitted blocks through the same pipeline it uses for peer submissions.

## Run the node

Install [Bun](https://bun.sh/) and run the following commands from the repository root.

```sh
bun install
bun run start
```

The node writes its state under `storage/`. On startup it attempts outbound connections to configured peers. Before running your own instance, review the advertised `SERVER_ID` and outbound connection in [src/node.ts](src/node.ts), the bootstrap list in [src/peers.ts](src/peers.ts) and the saved peers in [storage/discovered_peers.txt](storage/discovered_peers.txt).

| TCP port | Purpose | Entry point |
| --- | --- | --- |
| `18018` | Marabu peer messages and the protocol tester | [src/node.ts](src/node.ts) |
| `1302` | Block templates and miner submissions | [src/miner.ts](src/miner.ts) |

## Run the miner

The [Makefile](src/miner/Makefile) uses Make, Clang and Clang++ with C++20, AVX2 and FMA. It targets compatible x86 CPUs. The supplied flags do not support native Apple Silicon builds.

The miner defaults to a remote host. To use a node on the same machine, set `HOST` to `127.0.0.1` in [src/miner/client.cpp](src/miner/client.cpp) and keep `PORT` at `1302` before compiling. Review the coinbase recipient and template metadata in [src/blockbuilder.ts](src/blockbuilder.ts) before mining.

With the node running, open a second terminal at the repository root.

```sh
cd src/miner
make
./miner
```

The miner searches for a valid nonce and submits the resulting block to the node. A new template cancels the previous search. The worker count defaults to 16 and is set by `n` in [src/miner/main.cpp](src/miner/main.cpp).

## Check the implementation

### Protocol tester

The tester also defaults to a remote host. To test your local node, set `IP` to `127.0.0.1` in [testiing/tester.ts](testiing/tester.ts) and keep `PORT` at `18018`. Run the following command from the repository root while the node is running.

```sh
bun ./testiing/tester.ts
```

The tester sends the first message sequence in [testiing/testcase.ts](testiing/testcase.ts) and logs the replies for manual inspection. The directory is spelled `testiing` in this repository.

### Type checking

```sh
bun run check
```

The current TypeScript configuration flags `testcases[0]` in the tester as possibly undefined (TS2532).

## Contributors

- Antreas Panagi
- Maria Zaza
- Michail Vitantzakis

## Related Coursework

### [Blockchain Foundations — Theory](https://github.com/maria-zaza/blockchain-foundations-theory)

The theoretical component of the course, covering the mathematical
and cryptographic foundations of blockchain protocols.

Topics include:

- Cryptographic Hash Functions and Digital Signatures
- Merkle Trees and Sparse Merkle Trees
- Bitcoin Backbone Protocol
- Proof of Work and Proof of Stake
- Byzantine Fault Tolerance
- Consensus Security, Safety, and Liveness
- Probabilistic Analysis of Blockchain Protocols

## License

[MIT License](LICENSE)
