# Ansible Practice

Hands-on Ansible practice by Ujunwa Ozouli, a junior DevOps engineer learning by building and verifying each step.

## Projects in this repo

### 1. Install and start nginx with Ansible

File: `first-playbook.yml`

- Wrote an Ansible playbook using the `apt` and `service` modules.
- Installed nginx on a target Ubuntu server and made sure the service was started and enabled.
- Verified the run finished successfully: `ok=3, changed=1, failed=0`.

### 2. Install Kubernetes (K3s) with Ansible

File: `k3s-playbook.yml`

- Wrote an Ansible playbook to install K3s, a lightweight Kubernetes, on the target server.
- Disabled Traefik, ServiceLB, and metrics-server to keep the setup light for a small instance.
- Verified the Kubernetes node reached `Ready` status.
- Deployed an `hello-nginx` pod running `nginx:alpine`.
- Exposed the pod with a NodePort Service and verified the "Welcome to nginx!" page in a browser, with access restricted to my own IP address.

## Tools used

- Ansible
- AWS
- Kubernetes (K3s)
- nginx
- Ubuntu Linux
- SSH

## What I learned

- How Ansible control and target nodes communicate over SSH.
- How to write, syntax-check, and run a playbook.
- How to read a PLAY RECAP to confirm a run succeeded.
- How a Kubernetes pod and NodePort Service work together to serve a web page.
- Why security group rules matter: a service can be running correctly but still unreachable until the right port is opened.






## Continuous integration with GitHub Actions
[![Ansible Playbook Check](https://github.com/engruju/ansible-practice/actions/workflows/ansible-check.ymlbadge.svg)](https://github.com/engruju/ansible-practice/actions/workflows/ansible-check.yml)
This repo has a GitHub Actions workflow at `.github/workflows/ansible-check.yml.

On every push to `main`, GitHub Actions:
- Starts a fresh Ubuntu runner
- Checks out this repo
- Sets up Python and installs Ansible
- Runs a syntax check on 'first-playbook.yml'
- Runs a syntax check on 'k3s-playbook.yml'

The first run passed successfully. This catches playbook syntax errors automatically before the playbooks are run against a real server.

On every push to main, GitHub Actions:

- Starts a fresh Ubuntu runner
- Checks out this repo
- Sets up Python and installs Ansible
- Runs a syntax check on first-playbook.yml
- Runs a syntax check on k3s-playbook.yml

The first run passed successfully. This catches playbook syntax errors automatically before the playbooks are run against a real server./badge.svg)](
[This repo has a GitHub Actions workflow at .github/workflows/ansible-check.yml.

On every push to main, GitHub Actions:
- Starts a fresh Ubuntu runner
- Checks out this repo
- Sets up Python and installs Ansible
- Runs a syntax check on first-playbook.yml
- Runs a syntax check on k3s-playbook.yml

The first run passed successfully. This catches playbook syntax errors automatically before the playbooks are run against a real server.
