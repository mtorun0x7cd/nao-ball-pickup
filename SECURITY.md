# Security policy

## Scope

This repository is an archived academic project (TH Köln, Special Aspects of Mobile Autonomous Systems, Winter 2021/22), retained for reference and portfolio purposes. It is **not under active development**, and no version receives functional or security updates. The code was written as a student exercise to drive a NAO robot on a lab network, not as a hardened or deployable system; it must not be operated outside a trusted, isolated lab network.

## What to report privately

- A secret, a credential or personal data committed to this repository by mistake, in a file or in the history.
- A weakness in the workflows under `.github/` or in the hook under `.githooks/` that could let someone change what this repository runs or publishes.

## How to report

Write to [info@mtorun0x7cd.com](mailto:info@mtorun0x7cd.com), naming the file, the problem and how to see it. The repository is archived and read-only, so a report goes by e-mail.

## Known limitations

The source carries the posture of student research code targeting Python 2.7 and a legacy NAOqi Python SDK. These weaknesses are known and recorded here for transparency, not as a maintenance backlog:

- **End-of-life toolchain.** The project requires Python 2.7 and a legacy NAOqi Python SDK, both unsupported and no longer receiving security fixes.
- **Outdated dependencies.** The versions pinned in `requirements.txt` for Python 2.7 have published vulnerabilities. On 2026-12-23 the GitHub Advisory Database listed 75 advisories for Pillow 6.2.2, nine of them critical, 4 for NumPy 1.16.6 and 1 for opencv-python 4.2.0.32. The pins stay as they are, so install them only in an isolated environment and open no image from outside the project with them.
- **Unauthenticated robot link.** All image processing runs on a remote PC, which exchanges camera frames and motor commands with the robot over the NAOqi network protocol with no application-level authentication in this configuration; anyone able to reach the robot's control port on the network segment can drive it.
- **No input or failure handling.** Detection thresholds, head-tracking gains, and the pickup keyframes are hard-coded for a specific test setup, and the pickup drives raw joint trajectories with no whole-body balance control, so an out-of-distribution pose can push the centre of mass outside the support polygon; NAOqi's fall manager mitigates the impact but does not prevent the fall.
- **No tests.** The repository ships no automated tests; correctness was assessed by observing the physical robot.

The code contains a placeholder robot IP (`<robot-ip>`) rather than any committed credential. A placeholder that has the form of a credential is documented as one in [`.gitleaks.toml`](.gitleaks.toml).

## What to expect

I will confirm receipt as soon as I have read your report. A fix is not guaranteed, because the project is archived.
