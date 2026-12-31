andrewrothstein.docker_cli_plugin
===========================
![Build Status](https://github.com/andrewrothstein/ansible-docker_cli_plugin/actions/workflows/build.yml/badge.svg)

Installs docker cli plugins like [docker-compose](https://github.com/docker/compose), et. al.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.docker_cli_plugin
  src: https://github.com/andrewrothstein/ansible-docker_cli_plugin.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-docker_cli_plugin/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.docker_cli_plugin
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

See [test.yml](test.yml)

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
