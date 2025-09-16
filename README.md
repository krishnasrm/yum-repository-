📄 Description

   This configuration defines two local repositories for installing packages from a mounted directory instead of downloading them from the internet.

   Each section ([path-1], [path-2]) represents a repository.

  name is a label for the repository.

  baseurl points to a local path (like a mounted ISO or DVD).

  enabled=1 activates the repository.

  gpgcheck=0 disables signature checking for packages.
