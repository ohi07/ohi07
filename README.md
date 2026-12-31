# Abdur Rahman Ohi

Software developer and MSc student in Computer Science and Engineering at BRAC University, Dhaka.

I study how well a vision model’s confidence matches its accuracy. I also maintain open-source tools for writing research papers and searching Bengali documents.

[Portfolio](https://ohi07.github.io/) · [CV](https://ohi07.github.io/Abdur-Rahman-Ohi-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/abdur-rahman-ohi)

## Open source

- **[LaTeXuno](https://github.com/ohi07/LaTeXuno)** lets you write LaTeX papers locally, manage BibTeX references and preview the PDF. Recent work with contributors helps catch missing characters even when a build succeeds.
- **[BanglaLens](https://github.com/ohi07/BanglaLens)** extracts text and tables from Bengali and English scans offline. One search can find both `425` and `৪২৫` while preserving the original text.
- **[SimuCity](https://github.com/ohi07/SimuCity)** compares traffic signal strategies at four intersections in Dhaka. [Try closing a street](https://simucity.vercel.app/) to see how the route changes.

## Research

**[CRAD-KD](https://ohi07.github.io/research/crad-kd/) · CSE752**

Avishek Sengupta and I compared knowledge distillation methods across four CIFAR settings. In our single-seed study, CRAD-KD reduced calibration error in all four. Standard distillation led on accuracy in both imbalanced settings. I’m continuing the [experiments with a second student architecture](https://github.com/ohi07/CRAD-KD).

**[Retail product recognition](https://ohi07.github.io/research/retail/) · CSE791**

In my independent study, targeted augmentation improved accuracy under severe blur by 8.02 percentage points over generic augmentation. Basic augmentation performed best on clear images.

**[Continual test-time adaptation](https://ohi07.github.io/research/umctta/) · Undergraduate thesis**

Our team studied when updating a vision model on unfamiliar images can hurt accuracy. We combined CLIP and DINOv2 and compared fixed and learned update rates against a frozen model.

## My work at [VAY Tech & Lounge](https://vaytechlounge.github.io/)

I founded [VAY Tech & Lounge](https://github.com/vaytechlounge) and maintain [VAY Engine](https://github.com/vaytechlounge/VAY-Engine), a Rust editor for 2D games. I’m working on a separate 3D preview. One test I care about is whether you can move one copy of a mesh, undo the edit and leave the other copy untouched.

[Rashed](https://github.com/vaytechlounge/VAY-Engine/pull/9) built that two-instance test scene and [@Devesh-Yadav10](https://github.com/vaytechlounge/VAY-Engine/pull/8) improved the launcher. For [VAY Compute](https://github.com/vaytechlounge/VAY-Compute), I added job cancellation and a terminal monitor. [@pfrog2255](https://github.com/vaytechlounge/VAY-Compute/pull/2) documented how to run two workers on Linux.

Next, I want to test whether 3D edits survive a save and reload, and give Compute workers individual credentials. [Project plans](https://vaytechlounge.github.io/#roadmap) · [Contributors and technical guidance](https://vaytechlounge.github.io/#contributors)

[More projects](https://ohi07.github.io/#projects) · [Technical notes](https://ohi07.github.io/#writing)
