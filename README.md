ansible-role-docker [![Ansible CI](https://github.com/Diehlabs/ansible-role-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/Diehlabs/ansible-role-docker/actions/workflows/ci.yml)
=========

Installs Docker Engine, plus the compose and buildx plugins, on Ubuntu/Debian from Docker's own apt repository. On macOS it installs Docker Desktop through Homebrew.

On Debian/Ubuntu the role follows [Docker's install steps](https://docs.docker.com/engine/install/ubuntu/):

- It saves the signing key to `/etc/apt/keyrings/docker.asc`.
- It owns the whole of `/etc/apt/sources.list.d/docker.list`. If another Docker source exists with a different `Signed-By`, apt stops working, so remove any older Docker source files (for example `download_docker_com_linux_ubuntu.list`).
- It installs the Docker SDK for Python from apt (`python3-docker`) for Ansible's docker modules. On Ubuntu 24.04, pip can't install into the system Python (PEP 668).

Role Variables
--------------

| Variable | Default | Description |
| --- | --- | --- |
| `docker_group_members` | `[]` | Users to add to the `docker` group. |
| `docker_packages` | engine, CLI, containerd, buildx and compose plugins | Packages installed from Docker's apt repository. |
| `docker_pip_executable` | `/usr/local/bin/pip3` | macOS only: the pip that installs the Docker SDK for Python. |

Example Playbook
----------------

    - hosts: docker_hosts
      become: true
      roles:
        - role: docker
          vars:
            docker_group_members: [chris]

License
-------

MIT
