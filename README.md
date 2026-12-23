# Soft-Contact Reinforcement Learning for Dexterous Manipulation

**Galaxea R1 Pro · Wuji Hand 2 · Isaac Sim · PhysX FEM**

How much does a soft finger pad change a grasp? At the same joint angles, a pad can compress against a bowl, widening the contact patch and changing how the bowl moves. This project models that deformation during policy training to narrow the gap between simulated and physical grasping.

| Result | Scope |
| --- | --- |
| **99.7% success** | Internal single-task cup and bowl manipulation benchmark in simulation |
| **1,152 → 48 GPU-hours (−95.8%)** | Estimated compute per development cycle after changing the collection budget and curriculum |
| **96 → 256 environments per GPU (2.67×)** | Parallel capacity test with deformable pads |

[![Simulated R1 Pro manipulating tableware with Wuji Hand 2](media/trial.gif)](media/trial.mp4)

[Watch the simulation clip (MP4)](media/trial.mp4)

## From a physical hand to a deformable contact model

| Physical Wuji Hand 2 | Simulated pads highlighted in yellow |
| :---: | :---: |
| ![Physical hand with compliant pads](media/hand.jpg) | ![Finger and palm pads modeled in PhysX FEM](media/fem.jpg) |

I modeled the compliant regions on the fingers and palm separately using the native PhysX finite element method (FEM). The implementation involved tuning material properties, mesh resolution, pad attachments and collision pairs. The aim was to reproduce how the contact surface changes under load during a heavy-bowl transfer.

We also tested a reduced-coordinate MuJoCo-Warp flex model. It supported 208 environments per GPU, but our internal tests showed lower fidelity for deformable contact. We retained PhysX FEM and increased parallel capacity by tuning environment limits and contact buffers.

## Learning from demonstrations

A human hand and a robotic hand can move a bowl in the same way with different finger configurations. The [CHORD](https://arxiv.org/abs/2607.00033) training approach uses the effect of contact on the object to guide learning.

1. **Extract the demonstration.** Use hand and object trajectories and contact information to establish the intended object motion.
2. **Guide the object.** Virtual Object Control (VOC) supplies auxiliary forces and torques during early training.
3. **Reduce assistance.** Gradually decrease VOC so the policy must generate the required motion through contact with the deformable pads.
4. **Reuse experience.** Sample previous interactions from a replay buffer to make better use of expensive FEM rollouts.

## Training budget and iteration time

The development cycle went from an estimated **6 days on eight GPUs to 2 days on one GPU**. Elapsed time fell by **66.7%**. Total GPU-hours fell by **95.8%** because the revised cycle also used fewer GPUs and a different data collection budget.

| Configuration | GPUs | Envs/GPU | Estimated elapsed time | Estimated GPU-hours |
| --- | ---: | ---: | ---: | ---: |
| PhysX FEM + PPO | 8 | 96 | 28 days | 5,376 |
| PhysX FEM + FlashSAC (baseline) | 8 | 96 | 6 days | 1,152 |
| MuJoCo-Warp flex trial | 8 | 208 | 3.5 days | 672 |
| Optimized PhysX FEM | 8 | 256 | 2.5 days | 480 |
| PhysX FEM, revised development cycle | 1 | — | 2 days | 48 |

**Equal collection volume.** The first four configurations use the same collection volume. Comparing the FlashSAC baseline with optimized PhysX FEM gives **1,152 → 480 GPU-hours (−58.3%)** at eight GPUs.

**Revised development cycle.** Adjusting the collection budget and curriculum brought the estimate to **48 GPU-hours**. This comparison does not establish equal final policy quality. All estimates use RTX PRO 6000 GPUs and multiply GPU count by elapsed hours.

## Sim-to-real validation

The 99.7% figure describes the internal simulation task. Physical transfer and the contribution of pad compliance require separate evaluation. The next experiments are designed to answer three questions.

- **Contact model.** How do rigid and deformable training environments compare when evaluated on the same soft-pad task and trial count?
- **Material sensitivity.** How robust is the policy across five Young’s modulus values and four Poisson ratios? At 48 GPU-hours per run, the proposed 20-condition sweep would require 960 GPU-hours.
- **Policy adaptation.** Can a teacher with access to privileged contact information train a student that relies on observations available on the robot?

[Related project · Five-finger manipulation between conveyor pegs](https://github.com/aibrainarchitect/dexterous-manipulation-between-pegs)

*Source · XYZ Robotics, Seoul AI Hub / AWS GPU presentation, November 2026, slides 8–10 and 12. Images and simulation footage are from the presentation.*
