# Linux4SAM Linux git tree

This is a forked repository of ["Linus' Linux git tree"](https://github.com/mirrors/linux)

It will collect support for the Atmel ARM-based microprocessors: AT91 product line (aka AT91SAM) as described on [Linux4SAM website](http://www.at91.com/linux4sam/bin/view/Linux4SAM/LinuxKernel)

This repository is managed by Atmel Linux Kernel developers.

# Branches
* **linus2639_5series_1.x**: original **v2.6.39** based support for **AT91SAM9x5 family** as described in [Linux4SAM AT91SAM9x5 family special page](http://www.at91.com/linux4sam/bin/view/Linux4SAM/SAM9x5Page#Linux_Kernel)
* **at91-3.4-trunk/***: set of git branches based on **v3.4** that are supporting **all AT91 SoCs**. These branches are containing many enhancements that are being pushed in Linux mainline during the v3.4 - v3.8 time-frame. Each of them is a feature branch.
* **at91-3.4-trunk_merge**: collection of all material present in each feature branch, supporting **all AT91 SoCs**.
* **at91-3.4-trunk_merge_patch_series**: same as preceding branch: collection of all material present in each feature branch. This branch is built as a fast-forward collection of commits: no merge during staking of patches. This branch is useful for building a coherent patch series.