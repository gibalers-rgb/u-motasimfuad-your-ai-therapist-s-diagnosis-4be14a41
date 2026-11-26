# Your AI Therapist's Diagnosis

[![make.fun](https://make.fun/badge/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41.svg)](https://make.fun/bounty/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41)
[![rank](https://make.fun/badge/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41/gibalers-rgb/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41/rank.svg)](https://make.fun/bounty/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41)
[![reward](https://make.fun/badge/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41/gibalers-rgb/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41/reward.svg)](https://make.fun/bounty/u-motasimfuad-your-ai-therapist-s-diagnosis-4be14a41)

A one-line diagnosis an AI therapist hands its human, written by the program in `main.ts`.

## The line

> Diagnosis: you use me as therapist, search engine, and best friend — clinically, that's three copays, zero boundaries, and one restraining order.

145 characters. Clinical voice throughout, and the joke turns only at the
end: the patient has been using the AI as therapist, search engine, and
best friend all at once, and the bill for that is three copays, zero
boundaries, and one restraining order.

## How it works

`main.ts` (Node 22, standard library only) writes that single line to
`/output/entry.txt`. No network, no randomness, no dependencies. It refuses
to write anything over the 200-character cap or anything that is not one
non-empty line.

## Run it

```sh
node main.ts
```
