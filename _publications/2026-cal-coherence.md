---
title: "Timing Channels Exploiting Cross-Socket Coherence Protocols"
collection: publications
category: manuscripts
istop: isnottop
series: CAL'26
authors: Chowdhuryy, Md Hafizul Islam and Yao, Fan
year: 2026
permalink: /publication/12/1/2026-cal-coherence
excerpt: 'Cache coherence in modern multi-socket servers is maintained through a directory in main memory, which records where each block is cached across the system. Since consulting that directory on every remote miss can be prohibitively slow, state-of-the-art designs retain its recently used directory entries in a small on-chip buffer, the directory metadata store (DMS) ...'
date: 12/1/2026
venue: 'IEEE Computer Architecture Letters (CAL)'
paperurl: '/files/papers/cal-coherence.pdf'
citation: 'M. H. I. Chowdhuryy and F. Yao, "Timing Channels Exploiting Cross-Socket Coherence Protocols," IEEE Computer Architecture Letters (CAL), 2026.'
---
Cache coherence in modern multi-socket servers is maintained through a directory in main memory, which records where each block is cached across the system. Since consulting that directory on every remote miss can be prohibitively slow, state-of-the-art designs retain its recently used directory entries in a small on-chip buffer, the directory metadata store (DMS). We find that this performance optimization introduces new implications for cross-socket microarchitectural security that have not been examined. Specifically, we observe that the DMS is logically shared with (i.e., accessible to) every socket, so perturbation of the DMS from one socket is observable by others. Building on this, we construct the first timing channel that uses the inherently shared DMS coherence metadata as its cross-socket medium, requiring no memory sharing between the communicating parties. We observe that the latency of a remote memory access depends on whether the corresponding memory directory entry remains resident in the DMS, and that an adversary on one socket can infer DMS residency by timing its own memory accesses. Leveraging this behavior, we construct a cross-socket covert channel on a quad-socket Intel Xeon Scalable server, achieving a transmission rate of 4.5 kbps with 97.4% bit accuracy. The channel stays robust under background memory access activities, retaining 88% to 97% accuracy under different noise levels. Our findings unveil a previously unexplored cross-socket covert channel in the coherence subsystem and highlight the need for security-aware design in multi-socket architectures.

[Download paper here](/files/papers/cal-coherence.pdf)

Recommended citation: M. H. I. Chowdhuryy and F. Yao, "Timing Channels Exploiting Cross-Socket Coherence Protocols," IEEE Computer Architecture Letters (CAL), 2026.
