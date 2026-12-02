---
title: "DireLeak: Cross-socket Cache Timing Channels Exploiting Memory Directory"
collection: publications
category: conferences
selected: true
istop: istop
series: MICRO'26
authors: Chowdhuryy, Md Hafizul Islam and Cai, Kunbei and Zhang, Zhenkai and Zheng, Hao and Yao, Fan
year: 2026
permalink: /publication/10/1/2026-direleak
excerpt: 'Modern multi-socket server processors employ in-memory coherence directories to track the sharing status of memory blocks across sockets. To reduce coherence lookup latency, state-of-the-art architectures cache frequently accessed directory entries in an on-chip structure known as the memory directory cache. In this work, we show that this shared structure introduces a previously unexplored microarchitectural attack surface ...'
date: 10/1/2026
venue: 'IEEE/ACM International Symposium on Microarchitecture (MICRO)'
slidesurl: '/files/slides/direleak_slides.pdf'
paperurl: '/files/papers/direleak.pdf'
citation: 'M. H. I. Chowdhuryy, K. Cai, Z. Zhang, H. Zheng, and F. Yao, "DireLeak: Cross-socket Cache Timing Channels Exploiting Memory Directory," in IEEE/ACM International Symposium on Microarchitecture (MICRO), 2026.'
---
Modern multi-socket server processors employ in-memory coherence directories to track the sharing status of memory blocks across sockets. To reduce coherence lookup latency, state-of-the-art architectures cache frequently accessed directory entries in an on-chip structure known as the memory directory cache. In this work, we show that this shared structure introduces a previously unexplored microarchitectural attack surface. This paper conducts the first investigation of the cross-socket memory directory mechanism and explores its vulnerability to side channel attacks. Our analysis reveals that cross-socket memory access latency is directly influenced by the state of the memory directory cache, and that an adversary can intentionally interfere with that state from a remote socket. Leveraging this insight, we design and implement a high-fidelity covert channel on Intel Xeon Scalable processors that remains effective under strict domain- and socket-level isolation, reaching a peak bandwidth of 185 kbps with over 90% transmission accuracy. We further demonstrate a profiling-based side channel that infers victim execution behavior by monitoring directory cache activity at scale. DireLeak fingerprints machine-learning inference (30 models spanning 15 architecture classes) and classifies 18 server-class workloads with up to 95.1% and 92.7% accuracy, respectively. Our findings expose a previously overlooked vulnerability in the coherence subsystem and highlight the need for security-aware design in multi-socket architectures.

[Download slides here](/files/slides/direleak_slides.pdf)

[Download paper here](/files/papers/direleak.pdf)

Recommended citation: M. H. I. Chowdhuryy, K. Cai, Z. Zhang, H. Zheng, and F. Yao, "DireLeak: Cross-socket Cache Timing Channels Exploiting Memory Directory," in IEEE/ACM International Symposium on Microarchitecture (MICRO), 2026.
