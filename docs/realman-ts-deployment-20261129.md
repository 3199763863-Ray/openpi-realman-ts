# RealMan TS OpenPI source captured on 2026-11-29

This independent repository retains the complete history through the synchronized p5 merge `15b428a19b73f2f1f499f5c8ef264c180cee75b8` and original deployed commit `729cd127ab4b1ff7d7d918c736ccbdd0bf032cbf`.

`main` includes all four modified server source files, including p6 model/data configurations, normalization output handling and their existing tests. `snapshot/server5090-openpi-20261129` preserves the server working tree against its original base. `history/server5090/*` retains original server branch tips. `baseline/20261108` identifies the previously synchronized p5 baseline.

At capture time the service used `pi05_realman_pick_v6_action_only` and `checkpoints/pi05_realman_pick_v6_action_only/p6_30k_b16_1gpu_nofile/29999`. The inference image was `e900514eb0f902a5c65b076b2007174bac1a2c323b6bfa0f9b9461a80a33b39b`. The original p5 configurations remain available.

Parameters, normalization assets, optimizer state, datasets and image archives remain external to Git. Their deployment metadata and original site Compose override are kept in the owner's local migration backup. Source was copied read-only without restarting the live inference service. Actions are disabled during archival migration.

Robot control and the training console are maintained in [realman_pi-realman-ts](https://github.com/3199763863-Ray/realman_pi-realman-ts). Existing upstream licenses and attribution are preserved.
