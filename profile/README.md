# External programs and files for the computer checks in "The Four Color Theorem with Linearly Many Reducible Configurations and Near-Linear Time Coloring"

The following repositories contain the reducible configurations, discharging rules, and programs used to verify the proofs in "[The Four Color Theorem with Linearly Many Reducible Configurations and Near-Linear Time Coloring](https://arxiv.org/abs/2603.24880)".

+ [reducible-configurations](https://github.com/near-linear-4ct/reducible-configurations): Contains 8200 D-reducible configuration files.

+ [discharging-rules](https://github.com/near-linear-4ct/discharging-rules): Contains 84 discharging rule files.

+ [computer-checks](https://github.com/near-linear-4ct/computer-checks): Contains the program for enumerating cartwheels and combining discharging rules, and cartwheels.

+ [reducibility_checker](https://github.com/edge-coloring/reducibility_checker): Contains the program for checking reducibility. Note that this repository is hosted outside this organization because we use the common algorithm with previous works.

+ [lean4](https://github.com/near-linear-4ct/reducibility_checker): **(NEW)** Contains a formal proof of the near-linear time four-coloring algorithm in Lean 4

## Reproducibility of our work

For those interested in independently reproducing our computational work, whether manually or by using LLMs, we provide instructions for writing source code.
We also outline several key metrics that should be consistent across all correct implementations.
Please consult the [instructions-for-checking-reproducibility](https://github.com/near-linear-4ct/instructions-for-checking-reproducibility).
