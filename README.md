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
| `docker_version` | `""` | Upstream version for `docker-ce` and `docker-ce-cli`, e.g. `29.10.2`. |
| `docker_containerd_version` | `""` | Version for `containerd.io`. |
| `docker_buildx_version` | `""` | Version for `docker-buildx-plugin`. |
| `docker_compose_version` | `""` | Version for `docker-compose-plugin`. |
| `docker_absent_packages` | `[docker-compose]` | Packages to remove (Compose v1, replaced by the plugin). |

A pinned package is installed at exactly that version (upgrading or downgrading to it) and apt-held, so `apt upgrade` leaves it alone; change the variable to move it. Unpinned packages are installed if missing, never upgraded, and have any earlier hold released. `apt-cache madison <package>` lists the available versions.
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
