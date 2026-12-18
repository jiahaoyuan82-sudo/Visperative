# Visperative (视择)

**Experience-driven gait-command adaptation for a humanoid robot with a frozen locomotion policy**

Jiahao Yuan\*, Ziming Qiao\*, Liwei Zhang, Hao Gu, Junwen Lou, Chengzhang Xu, Xiaoyong Liu, Chunhong Yuan† — WE YOUNG Open Lab (\* equal contribution, † corresponding author)

🌐 **Project page:** https://jiahaoyuan82-sudo.github.io/Visperative/
📄 **Paper:** [Visperative_Paper.pdf](Visperative_Paper.pdf)

Visperative leaves a frozen PPO locomotion policy (Agibot X2, MuJoCo) untouched and chooses, every 2 s, which five-dimensional gait command it executes, using an experience bank of the robot's own trials.

- 10° slope: final success 0% → 72% (87% with 16 candidates)
- 10° slope + ice: 0 → 446 / 600 trials across 10 seeds (p = 0.002)
- Experience retrieval: 22% → 71% completion, 10 / 10 seeds (32,400 controlled trials)
- 0.24 ms per high-level decision

The project page includes an interactive replay of one logged trial (all 32 candidate sequences per decision), a terrain explorer and the controlled-test results.
