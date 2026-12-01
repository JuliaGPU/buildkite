# sagittarius.1 to sagittarius.4

Four agents on one CI-only host running NixOS, an Intel NUC 11 with an i7-1165G7
(4 cores, 8 threads), its Iris Xe iGPU and 32GiB of RAM.

The host is tuned for throughput rather than latency. With a single agent using
4 threads, the CPU was busy less than a third of the time (a CI job is single-threaded
for much of its run: package installation, precompilation, kernel compilation) while
jobs queued. Four agents of 2 threads each share the CPU and the iGPU instead; each
has its own home (Julia depot and caches), so concurrent jobs don't share a depot.
Together the job containers are limited to 28 of the 32GiB.

The host itself is on a dedicated VLAN (VLAN 4, 192.168.4.0/24) whose gateway only
lets it reach the internet, so the agent containers use podman's default bridge
network, NATed through the host. The host's firewall additionally keeps the
containers from reaching local networks or the host itself (DNS aside).

The host's configuration, including the agents' systemd units, the token and the
depot sweeper, is in Tim's homelab repository (`hosts/sagittarius`).
