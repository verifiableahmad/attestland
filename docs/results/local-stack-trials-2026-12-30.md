# Local stack trials: RISC Zero, browser verifier, Kueue, Cilium, SeaweedFS (2026-12-30)

Seven small trials to check the tools before building on them. The trial code is
throwaway and not in the repo, so these numbers are for planning, not claims.
The model weights were pseudo-random: the model trial measures cost, not accuracy.

## Setup

- Laptop: Apple M3 Max, 16 cores, 48 GiB, macOS 27.3; Docker Desktop with 16 CPUs and 23.4 GiB
- Versions: `versions.env`, sections "Proof system" and "Local environment"
- Hosts are built with `disable-dev-mode`, so fake receipts are neither made nor accepted
- Every timing is one run. Proving ran on an otherwise idle machine; the Kueue and
  Cilium trials ran while a large compile used the same laptop

## Summary

| # | Question | Answer |
|---|---|---|
| 1 | Does proving on the Mac use its GPU? | No. Only CPU prover modules appear in the debug log |
| 2 | Does the same proof work on Linux arm64? | Yes: same image id and output as on the Mac, at about the same speed |
| 3 | Is the program's image id the same from two folders? | Yes on one machine; it changes with the Cargo home path |
| 4 | Can a browser verify a receipt? | Yes, in about 0.02 s in Chrome, with a 238 KB download |
| 5 | How large a model fits in about 5 minutes? | About 400,000 weights on this laptop, with 11 GB of memory |
| 6 | Does Kueue share GPUs fairly between organisations? | Yes, by weight, within about 5 s |
| 7 | Do Cilium and SeaweedFS object lock work on k3d? | Yes, with the settings below |

## Proving (trials 1, 2 and 5)

Small rule program (a yes/no decision over a salted, hidden input; 9,997 user cycles):

| Machine | Receipt | Prove | Peak memory | Size | Verify |
|---|---|---:|---:|---:|---:|
| macOS | succinct | 8.4 s | 1.7 GB | 223 KB | 0.010 s |
| macOS | composite | 3.2 s | 0.6 GB | 221 KB | 0.010 s |
| Linux arm64 container | succinct | 9.6 s | 1.5 GB | 223 KB | 0.011 s |
| Linux arm64 container | composite | 3.5 s | 0.6 GB | 221 KB | 0.010 s |

A changed output, a changed proof byte and a wrong image id were refused on both
machines. The container ran the guest file built on the Mac, on the same laptop.
Peak memory is measured differently (the process on macOS, the whole container on
Linux), so do not compare those two columns closely.

Integer model (fully connected, i8 weights, i32 sums, ReLU), on macOS. The proof
binds a hash of the weights, a salted commitment to the input, and the output:

| Layers | Weights | User cycles | Segments | Receipt | Prove | Peak memory |
|---|---:|---:|---:|---|---:|---:|
| 16-16-1 | 272 | 9,684 | 1 | succinct | 7.0 s | 1.6 GB |
| 32-32-16-1 | 1,552 | 23,151 | 1 | succinct | 8.5 s | 1.7 GB |
| 256-128-16 | 34,816 | 347,579 | 1 | composite | 25.4 s | 4.7 GB |
| 256-128-16 | 34,816 | 347,579 | 1 | succinct | 30.3 s | 5.3 GB |
| 1024-384-16 | 399,360 | 3,885,058 | 5 | succinct | 300.0 s | 10.9 GB |

- The cost settles at about 9.7 user cycles per weight. A plain loop was used, with no tuning.
- The guest's output matched a native run of the same code every time, and a changed output was refused.
- A succinct receipt stays at 223 KB and verifies in about 0.01 s for every size tried.
- One half-size segment (2^19 cycles) peaked at about 5 GB; five full ones (2^20 each)
  at about 11 GB. Plan prover memory by segment size.
- RISC Zero 3.2.0 publishes binaries for macOS arm64 and Linux x86_64 only. On Linux
  arm64, `r0vm` has to be built from source (`cargo install --locked risc0-r0vm@3.2.0`
  in `rust:1.99.0-bookworm`) and guest programs built elsewhere.

## Image id (trial 3)

The guest file was byte-identical from three folders. It still embeds 13 absolute
`~/.cargo/registry` paths, so a build under another Cargo home should give another
image id. A published image id therefore needs a container build or a path remap;
neither has been tried yet.

## Browser verifier (trial 4)

`risc0-zkvm` without default features compiles to `wasm32-unknown-unknown` unchanged.

- Size: 1.4 MB, 339 KB with gzip, 238 KB with brotli
- Verify: 19 to 28 ms in Chrome 159 and 51 to 61 ms in Node 22, for both receipt types; loading takes 9 ms from local disk
- Receipts proven in the Linux container verify too (checked in Node)
- Refused in both Node and Chrome 159: a wrong image id, a truncated receipt, an
  empty one, and one flipped bit at each of 40 places across each receipt

## Kueue fair sharing (trial 6)

Kueue v0.21.2 on k3s v1.36.4, 8 fake GPUs held by the cohort, three organisations
that own none, weights 1, 1 and 2. Each submitted 12 one-GPU jobs that never end:

| Step | Running a / b / c | Settled after |
|---|---|---:|
| a alone | 8 / 0 / 0 | 11.6 s |
| b arrives | 4 / 4 / 0 | 4.6 s |
| c arrives, weight 2 | 2 / 2 / 4 | 5.0 s |
| c leaves | 4 / 4 / 0 | 1.3 s |

Each split still held 5 s later. The jobs exit at once when evicted; a job with a
grace period gives its GPU back later. Evicted jobs start again from the beginning.

Kueue's default webhooks also intercept every Deployment and StatefulSet, so
nothing of that kind can be created while Kueue starts. Install it before the
workloads and wait for it, or enable only the job types in use.

## Cilium (trial 7)

Cilium v1.20.3 replaces kube-proxy on a three-node k3d cluster. With a policy that
allows one client one path, the allowed path answered, another path returned 403,
an unlabelled client and the internet timed out. All four worked before the policy.

Settings and traps:

- Set `k8sServiceHost: 127.0.0.1` and `k8sServicePort: 6444`, k3s's own address on every
  node. `cilium install` guesses the laptop's kubeconfig address and never starts.
- Start k3s with `--flannel-backend=none --disable-network-policy --disable-kube-proxy`.
- After `k3d cluster stop` and `start`, Docker gave two nodes each other's IP. Cilium
  kept the old ones and traffic between nodes stopped, while `cilium status` said OK.
  Restarting the Cilium daemon set fixed it in 24 s. The local stack must do this on
  every start, or run a single node.

## SeaweedFS object lock (trial 7)

SeaweedFS 4.59, compliance mode with a 25 s retention. All 17 checks passed:

- A locked version could not be deleted by its writer, by the admin, or with the
  governance bypass; its retention could not be shortened or downgraded.
- It survived an overwrite and a delete marker, and could be deleted after expiry.
- Legal hold blocked deletion until released; versioning could not be suspended.
- A bucket's default retention locks plain writes. Use this: a writer that sets
  retention itself needs the extra `PutObjectRetention` permission.

This protects against callers of the S3 interface only. Whoever controls the disk
or the pod can still delete the files.
