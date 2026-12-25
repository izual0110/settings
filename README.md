# Settings

Personal configuration files for [Zed](zed/), [VS Code](vs%20code/), and [tmux](tmux/).

## Devcontainer builder

Open [index.html](index.html) in a browser to configure a Fedora 45 development container. No build step required.

Run the generator from your project's root directory:

```sh
bash /path/to/settings/generate-devcontainer.sh --java-lts --clojure
```

Creates `.devcontainer/Dockerfile` and `.devcontainer/devcontainer.json`. Then reopen the project in a Dev Containers-compatible editor.

Create `~/.agents/skills` on the host before opening the container. The generated configuration bind-mounts it read-only at `/root/.agents/skills`.

Use `--help` for all options or `--force` to replace existing generated files.

Python 3 is installed by default from the distribution's repositories.

Selecting **PHP** or passing `--php` installs the distribution's PHP CLI and the official Phpactor PHAR as `/usr/local/bin/phpactor` during the container build.

With `--claude`, the Claude Code executable is also copied to `/usr/local/bin/claude`. With `--codex`, Codex is installed to `/usr/local/lib/codex`, including its bundled resources, with its command in `/usr/local/bin`. Both CLIs remain available when a login shell resets `PATH` or the container uses a different user. Codex's `CODEX_HOME` override applies only during installation; runtime settings and authentication still use the current user's home. Regenerate the Dockerfile and rebuild the container to apply this to an existing setup.

With `--claude`, the generated root-based container mounts the shared Docker named volume `claude-config` at `/root/.claude` and sets `CLAUDE_CONFIG_DIR` to that path. Sign in once inside a container; subsequent containers using the same Docker engine reuse saved authentication and configuration. Docker creates the volume automatically and retains it across container rebuilds. Only use it with trusted projects because it contains credentials and conversation history. If overriding the container user, adjust the mount path and permissions accordingly.

Docker/Compose tools are always installed and the host Docker socket is **not mounted by default**. Enable the **Docker socket — dangerous** checkbox or pass `--docker-socket` to mount `/var/run/docker.sock`; the host must provide this socket. **Dangerous:** socket access lets the container control the host's Docker daemon and may grant root-level access on Linux; use only for trusted projects.

Selecting Java (or Clojure, which includes Java) reveals optional Maven (`mvn`) and Gradle checkboxes. From the CLI, use `--maven` (alias `--mvn`) and/or `--gradle`; either adds Java LTS if no Java version was selected. Both tools use the selected JDK and are copied from official Docker images, without installing another JDK.

```sh
bash /path/to/settings/generate-devcontainer.sh --java-lts --maven --gradle
```

Use `--mariadb` (or the **MariaDB client** checkbox under Tools) to install the distribution's SQL client without a database server (`mariadb` on Fedora).

Fedora defaults to `current` (45). Use `--version 44` to keep Fedora 44 or `--version latest` to follow the floating tag.

<details>
<summary>Deprecated distributions</summary>

- `--os ubuntu` defaults to 26.04 LTS. Ubuntu 22.04 uses a Phpactor release compatible with PHP 8.1.
- `--os alpine` defaults to 3.24 and uses musl-compatible Temurin images for Java.

Both use `mariadb-client` for `--mariadb`.

</details>

## CI

GitHub Actions builds Docker images for Fedora `current` and all three distributions' `latest` tags on pushes, pull requests, and manual runs. All builds enable all optional packages, including Maven and Gradle, using Java LTS because the LTS and latest Java options are mutually exclusive. Images are built for validation only and are not published. Docker BuildKit layers are cached in GitHub Actions separately for each distribution and version; builds still check for updated base images.

## Tests

```sh
python3 -m unittest discover -s tests -v
node --test tests/test_devcontainer.js
```

Frontend tests use Node.js built-in modules; no npm install is required.
