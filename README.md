# Abdur Rahman Ohi

**Software developer and machine learning researcher** · Dhaka, Bangladesh

I’m pursuing an MSc in Computer Science and Engineering at BRAC University. I study how vision models respond to unfamiliar images. I also build open-source tools that help people check datasets, find evidence in papers and write in LaTeX.

[Portfolio](https://ohi07.github.io/) · [Thesis overview](https://ohi07.github.io/research/umctta/) · [CV](https://ohi07.github.io/Abdur-Rahman-Ohi-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/abdur-rahman-ohi)

## When should a vision model adapt?

For [our undergraduate thesis](https://ohi07.github.io/research/umctta/), we combined CLIP and DINOv2 and tested what happened when a model updated itself as new images arrived. On CIFAR-10-C images with two distortions at once, the model achieved **81.74% accuracy without updates**. Fixed-rate adaptation reduced that to **40.60%**. A meta-learner chose learning rates near zero and reached **81.73%**.

We ran this experiment with one random seed. In this setting, neither update strategy outperformed the original model.

In [our MSc retail study](https://github.com/ohi07/CSE791-Retail-Robustness), we’re testing whether targeted training helps a model recognize products in blurry, dim or partially obscured photos.

## My work at [VAY Tech & Lounge](https://vaytechlounge.github.io/)

I founded [VAY Tech & Lounge](https://github.com/vaytechlounge) and maintain [VAY Engine](https://github.com/vaytechlounge/VAY-Engine), a Rust editor for 2D games. I’m working on a separate 3D preview. One test I care about is whether you can move one copy of a mesh, undo the edit and leave the other copy untouched.

[Rashed](https://github.com/vaytechlounge/VAY-Engine/pull/9) built that two-instance test scene and [@Devesh-Yadav10](https://github.com/vaytechlounge/VAY-Engine/pull/8) improved the launcher. For [VAY Compute](https://github.com/vaytechlounge/VAY-Compute), I added job cancellation and a terminal monitor. [@pfrog2255](https://github.com/vaytechlounge/VAY-Compute/pull/2) documented how to run two workers on Linux.

Next, I want to test whether 3D edits survive a save and reload, and give Compute workers individual credentials. [Project plans](https://vaytechlounge.github.io/#roadmap) · [Contributors and technical guidance](https://vaytechlounge.github.io/#contributors)

## Selected projects

| Project | What it does |
| --- | --- |
| [DataLens](https://github.com/ohi07/DataLens) · [Live demo](https://datalens-opal.vercel.app/) | A browser tool for exploring CSV and Excel files without sending them to a server. |
| [RetailVision](https://github.com/ohi07/RetailVision) | A checkout prototype that matches photographed products to a catalog and flags uncertain matches for review. |
| [PacketGaze](https://github.com/ohi07/PacketGaze) | A network monitoring console for inspecting unusual flows and comparing alert thresholds. |
| [ResearchVault](https://github.com/ohi07/ResearchVault) | A local search tool that links results to the supporting page in a PDF. |
| [LaTeXuno](https://github.com/ohi07/LaTeXuno) | A local LaTeX editor with drag-and-drop figures and compiled PDF previews. |
| [GoGig](https://github.com/ohi07/GoGig) | A freelance marketplace with bidding, live messaging, test checkout and delivery approval. |
| [VAY Monitor](https://github.com/vaytechlounge/VAY-Monitor) | A local dashboard for tracking CPU, memory and GPU use over time. |

I work mainly with **Python, PyTorch, Django, FastAPI, React and SQL**. My other projects include [music generation](https://github.com/ohi07/UNN-for-Multi-Genre-Music-Generation), [video processing](https://github.com/ohi07/LocalStreamClipper) and [3D graphics](https://github.com/ohi07/Shooting-Arena-2.0).

[Browse all repositories](https://github.com/ohi07?tab=repositories)
