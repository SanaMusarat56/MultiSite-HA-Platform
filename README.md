# Automated Multi-Site Infrastructure with Kubernetes High Availability

Two virtual sites joined by a WireGuard VPN, a 3-node K3s cluster (embedded etcd), a floating IP (keepalived), and Prometheus/Grafana monitoring. Automated with Ansible and Terraform.

## Architecture
```
            Windows 11 host (VMware, VMnet8 NAT 192.168.16.0/24)
                    VIP 192.168.16.100 (keepalived)
   +----------------------+          +----------------------+
   | SITE A 192.168.10/24 |  WireGuard| SITE B 192.168.20/24 |
   | A-01 .10.1 (router)  |<========>| B-01 .20.1 (router)  |
   | A-02 .10.2           | 10.10.10.x|                      |
   +----------------------+          +----------------------+
   K3s servers: A-01 .16.101, A-02 .16.102, B-01 .16.103
```

## Components
| Layer | Tool |
|-------|------|
| Networking | Netplan, static routes, WireGuard (10.10.10.0/24) |
| Orchestration | K3s v1.37.2, 3 servers, embedded etcd |
| Load balancing | kube-proxy NodePort + keepalived VIP |
| Monitoring | node-exporter, Prometheus 2.53.0, Grafana 11.1.0 |
| Automation | Ansible (site.yml), Terraform (inventory generation) |

## Run
From WSL (control node):
```
cd ansible
ansible-playbook playbooks/site.yml
bash ../scripts/healthcheck.sh
```

## Phases
See docs/phase-01 to docs/phase-11.

## Verified results
- Health check: 9 of 9 PASS.
- Full VM power-off of A-01: VIP moved to A-02, 10 of 10 requests answered, API stayed up with 2 of 3 etcd members; everything returned by itself after power-on.

## Known limitations
- WireGuard gateway of each site is a single point of failure (Site A lost Site B access while A-01 was down).
- Prometheus and Grafana are single replicas on emptyDir (data not persistent).
- VM creation is not automated, and a node rebuild (K3s and WireGuard removed and recreated by site.yml) was tested in phase 14; the OS install and VM creation are still manual. Netplan and WireGuard are now automated (phase 13).
- Ubuntu on the VMs is 26.04.1.

## Secrets
WireGuard keys, K3s token, VRRP and Grafana passwords live outside the repository (.gitignore).


## My Changes (Sana Musarat)

Forked from Wisam-Ibrahim/MultiSite-HA-Platform for course work. Changes made in `k8s/webapp.yaml`:

1. **PodDisruptionBudget** (`webapp-pdb`, minAvailable 1): at least one webapp pod always stays up during node drain or maintenance.
2. **Readiness probe**: traffic goes only to pods that answer HTTP on port 80.
3. **Liveness probe**: a hung pod is restarted automatically.
4. Web page heading now shows my name; replicas reduced from 3 to 2 to fit my VM.

### Test results
- Both pods 1/1 Running, probes visible in `kubectl describe pod`.
- `curl localhost:30080` x6 was answered by both pods (load balancing).
- Deleted one pod: a new pod was created in about 19 seconds and the site kept answering (self-healing).
