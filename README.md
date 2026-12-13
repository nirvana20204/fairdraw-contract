# FairDraw Intelligent Contract

AI-adjudicated giveaway eligibility on GenLayer. The host commits a SHA-256
seed before entries open; entrants submit a handle, live evidence URL and proof
statement; validators fetch the evidence (`gl.nondet.web.get`), an LLM judges
every published rule (`gl.nondet.exec_prompt`), and validators independently
re-judge under the Equivalence Principle (`gl.vm.run_nondet_unsafe`) before the
verdict and per-rule reasoning are stored on-chain. The winner is
`sha256(seed || eligible ids) mod n` — recomputable by anyone.

- Contract: `fairdraw.py`
- Deployed (GenLayer Studio, chain 61999): `0x14416EfcfDDcF687341A540bA0FEEB5148424093`
- Explorer: https://explorer-studio.genlayer.com/address/0x14416EfcfDDcF687341A540bA0FEEB5148424093
- E2E test report: `DEPLOYMENT.md`
- Full app + live demo: https://github.com/nirvana20204/fairdraw · https://nirvana20204.github.io/fairdraw/
