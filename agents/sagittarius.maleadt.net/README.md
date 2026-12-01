# sagittarius.maleadt.net

A CI-only host running NixOS. The host itself is on a dedicated VLAN (VLAN 4,
192.168.4.0/24) whose gateway only lets it reach the internet, so the agent
container uses podman's default bridge network, NATed through the host. The
host's firewall additionally keeps the container from reaching local networks or
the host itself (DNS aside).

The host's configuration, including the agent's systemd unit, the token and the
depot sweeper, is in Tim's homelab repository (`hosts/sagittarius`).
