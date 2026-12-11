# Ansible Playbook Homelab

My Homelab's IaC (Infrastructure as Code). It currently only manages one
system - my homeserver. Future additions will include some setup and maintenance
for my OPNsense firewall.

## Usage

`ansible-playbook run.yml`

## Using ansible-vault with RBW:

`ansible-vault --vault-id default@vault-rbw-client.py`

## Installing terminfo for kitty on a remote

`kitty +kitten ssh homeserver`

## Technologies

<!-- - [Molecule]()  -->

- [ansible-sops](https://docs.ansible.com/projects/ansible/latest/collections/community/sops)
  and [SOPS](https://github.com/getsops/sops)
- [ansible-lint](https://github.com/ansible/ansible-lint) and
  [yaml-lint](https://github.com/adrienverge/yamllint)
- [![Pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
  and
  [![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-%23FE5196?logo=conventionalcommits&logoColor=white)](https://conventionalcommits.org)
