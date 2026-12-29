# What was found: Version diff

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
The failure is real, but there is no sign of a buyer. A December 2026 paper (https://arxiv.org/abs/2612.38820) shows that fine-tuning improved a robot world model's prediction error while it nearly stopped sensing outside pushes (2% detected, against 98% when trained without them), so the usual check missed the loss. WRBench (https://arxiv.org/abs/2606.20545) reports that model updates improve picture quality without reliably improving whether events end correctly. TetraState's authors list a study of whether such reports change engineers' release decisions as future work, so demand is untested.

## Who might pay
My inference: self-driving and robot companies that retrain world models often, and labs shipping new versions. Most would probably add this to tools they already run.

## What the second check changed
The status and the promise of 2 hold, but the lead evidence was too strong. TetraState kept the V-JEPA 2 model weights fixed and changed only the test code, so it never compared an old and a newly trained world model; the first answer mentioned this but still marked it 'same'. I also found a closer product: Voxel51's free tool lets users compare two models and break results down by situation. Its documented example is object detection, and its Cosmos tutorial compares inputs with generated outputs, not two world-model versions, so it is next door. The first answer said nobody links changes back to training clips. For video generators, the Motive paper does find which clips improve or damage motion, but it does not compare releases. World Mechanics, which raised $30 million in December 2026, is building tools to trace model behaviour back to data, though its published example is a surgical action classifier. The simple alternative still mostly wins: run both versions on a fixed test set and block the release if any test that used to pass now fails.

## Closest matches
- [Voxel51 FiftyOne model evaluation](https://docs.voxel51.com/user_guide/app.html) (company, near): Lets a team compare one model's results against another's and break them down by scenario; the documented example is object detection, not world-model predictions.
- [World Mechanics](https://a16z.com/announcement/investing-in-world-mechanics/) (company, near): Its investor says it builds methods to see what a physical-world model has learned and trace unexpected behaviour back to training data; no version comparison or release hold is described.
- [Motive (Motion Attribution for Video Generation)](https://arxiv.org/abs/2601.08828) (paper, near): Finds which fine-tuning clips improve or degrade motion in a video-generation model, and uses that to choose better training clips.
- [ai-release-gate](https://github.com/simplyfai-tech/ai-release-gate) (open source, loose): A small free tool that blocks an AI change if any fixed test that used to pass now fails or any group of tests gets worse; it is not made for world models and had no stars when opened.
- [Reactor Serve (Markov Robotics story)](https://www.reactor.inc/blog/markov-robotics) (company, near): Lets a robot team switch a running robot between versions of its control model without stopping, so versions can be compared on hardware; it does not find what got worse or hold a release by itself.
- [TetraState (One Verdict Is Not Enough)](https://arxiv.org/abs/2610.41130) (paper, same): Runs each of 506 physics video tests under four settings on Cosmos 3 Nano and V-JEPA 2, then lists which tests changed outcome between revisions. The V-JEPA 2 revisions compared were changes to the test setup, not newly trained models; one moved average accuracy 2.6 points but changed 214 test labels.
- [e2e-regression-gate](https://github.com/joshlaubach/e2e-regression-gate) (open source, near): Runs two versions of a driving model on the same Waymo scenes and gives a pass, fail or not-enough-evidence verdict for each type of situation, then recommends whether to hold the release. It tests driving models, not world models, and had no stars when opened.
- [Antioch](https://antioch.com/blog/series-a) (company, near): Sells cloud simulation where robot teams test a software or hardware change across thousands of scenarios and see what improved and what got worse before using real hardware; the thing being tested is the robot system, not a world model.
- [NVIDIA SIL-Wheel Arena](https://research.nvidia.com/labs/sil/projects/sil-wheel-docs/evaluation/arena.html) (in house, near): An NVIDIA research system where people compare two anonymous models' outputs for the same input side by side and vote, building a ranking as new models are added; it ranks models and does not itself hold a release.

## Turned out not to match
- TetraState: near, not same. The V-JEPA 2 versions it compared differ only in test code with the model unchanged, so it has not been shown on a retrained world model.
- NVIDIA SIL-Wheel Arena: people vote on which model's output they prefer and models are ranked; it does not show which situations got worse.

## World model companies whose pages mention it
- [Sereact](https://sereact.ai/posts/series-b) (does it in house, partly): Each updated robot policy must pass automated regression checks before it is sent to the fleet; no detail is given on how old and new versions are compared, and it concerns the robot policy, not the world model alone.
- [Rhoda AI](https://www.rhoda.ai/research/direct-video-action) (does it in house, partly): It runs several models forward from the identical starting scene to compare them and choose between them; it does not describe holding or rolling back a release.

## LLM companies it came from
0.security, Graphify Labs, Blacksmith, PreMan, Meticulous, Flow Engineering, Koddex, RWX
