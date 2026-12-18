# V2X Communication Security

A hands-on study of security in Vehicle-to-Everything (V2X) communication: it
takes a standards-based ETSI message tool, feeds it realistic traffic from a
simulator, runs concrete attacks that the tool accepts, then adds a
signature-based defence and re-runs the attacks so they fail.

> Course project — *Wireless Networks and Security*, An-Najah National University.


## Overview

An unauthenticated V2X receiver trusts whatever it hears. This project shows
that weakness in a reproducible way and then closes it:

1. **Generate real traffic.** Vehicles from the **SUMO** simulator, driving on a
   real **OpenStreetMap** map of Nablus, are turned into ETSI **CAM**
   (Cooperative Awareness Messages) and visualized live in **RViz** through the
   `etsi_its_messages` tool.
2. **Attack the unprotected system.** Three attacks are launched against it:
   - **Spoofing** — a single fabricated vehicle (station ID `666`).
   - **Sybil** — one attacker fabricating many identities at once.
   - **Tampering** — altering a genuine message's content (e.g. speed).
   The tool accepts and displays all of them, because every message is
   well-formed and unauthenticated.
3. **Defend with signatures.** A **signer** attaches an ECDSA-based
   authentication tag to every legitimate message, and a **verifier** checks it
   and forwards only valid messages. Re-running the attacks, the fabricated
   messages are now rejected and never reach the map.

## The tool

[`ika-rwth-aachen/etsi_its_messages`](https://github.com/ika-rwth-aachen/etsi_its_messages)
— a ROS 2 package that encodes/decodes ETSI ITS messages (CAM, DENM, …) and
visualizes them in RViz. In this project the tool contributes the encoding,
conversion, and visualization; everything else (the SUMO bridge, the attacks,
and the security layer) was written for this project.

## Results

Measured over a 30-second run with the defence active:

| Metric | Value |
|---|---|
| Legitimate messages accepted | **8,497** |
| Attacker messages rejected | **216** |
| False positives | **0** |
| Detection of forged messages | **100%** |

Every spoofing and Sybil message was rejected; every legitimate vehicle was
accepted. See the article for the per-attack breakdown and the cost of the
defence.

## Repository contents

```
.
├── README.md                 # this file
├── Haneen_Baradia.pdf        # the full IEEE-format article
└── article/                  # LaTeX source + figures (optional)
```

If you also publish the code, a suggested layout is:

```
code/
├── sumo_to_cam.py      # SUMO vehicles  -> CAMs (no security)
├── attack_spoof.py     # spoofing: one fabricated vehicle
├── attack_sybil.py     # Sybil: many fabricated vehicles
├── make_keys.py        # generate the ECDSA key pair
├── secure_sumo.py      # SUMO vehicles  -> signed CAMs (signer)
├── verifier.py         # check tags; forward only valid CAMs
├── verifier_stats.py   # verifier + accepted/rejected charts
└── security_demo.py    # standalone ECDSA sign/verify test
```

## How to reproduce

**Environment:** Ubuntu 24.04 (native or WSL2) · ROS 2 Jazzy ·
`etsi_its_messages` · SUMO · Python `cryptography`.

1. **Import the map** — download a bounding box of the study area from
   OpenStreetMap and convert it to a SUMO network with `netconvert`; generate
   trips with `randomTrips.py`.
2. **Generate traffic as CAMs** — run the bridge node, which steps SUMO via
   TraCI and publishes one CAM per vehicle, 10 times per second, into the
   conversion node; watch it in RViz.
3. **Run the attacks** — launch the spoofing and Sybil programs against the
   unprotected channel; observe the fabricated vehicles appear on the map.
4. **Enable the defence** — generate keys, run the signer instead of the plain
   bridge, and run the verifier; re-launch the attacks and observe that the
   fabricated messages are rejected.

Full commands are listed in the appendix of the article.

## The article

[`Haneen_Baradia.pdf`](Haneen_Baradia.pdf) — a 10-page IEEE-format write-up
covering the background (ETSI ITS, PKI, CAM on the wire), the threat model, the
attacks, the signature-based defence, the implementation, and the measured
results.

## Ethical use

All attacks were run against a local simulation on the author's own machine. The
purpose is defensive: to show why authentication is needed in V2X and how a
signature layer stops the demonstrated attacks. Nothing here targets real
vehicles or real infrastructure.

## Author

**Haneen Baradia** — Software Engineering and Cybersecurity,
An-Najah National University.
GitHub: [@Haneen-Baradia](https://github.com/Haneen-Baradia)
