| Hostname | OS | RAM | vCPU | Disk | Network | Planned IP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `fgt-perimeter` | FortiOS (FortiGate-VM eval) | 2 GB | 1 | OVF default | port1: VMnet2, port2: VMnet3, port3: VMnet4 | `192.168.10.1`, `192.168.30.1`, `172.16.20.1` (VIP: `192.168.10.20`) |
| `kali-ext` | Kali Linux | 2 GB | 2 | 40 GB | VMnet2 | `192.168.10.10/24` |
| `dc01` | Windows Server 2022 | 2.5 GB | 2 | 60 GB | VMnet3 | `192.168.30.10/24` |
| `win11-pc01` | Windows 11 Enterprise | 3 GB | 2 | 60 GB | VMnet3 | `192.168.30.50/24` |
| `web-dmz01` | Ubuntu Server 24.04 LTS | 1 GB | 1 | 25 GB | VMnet4 | `172.16.20.10/24` |
| `siem01` | Ubuntu Server 24.04 LTS | 4 GB | 2 | 60 GB | VMnet3 | `192.168.30.20/24` |
```[cite: 4]