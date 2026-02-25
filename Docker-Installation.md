****🐳 Docker Installation Guide (RHEL / Rocky / AlmaLinux 9)****

1. Install Required Packages

        sudo dnf -y install dnf-plugins-core

 2. Add Docker Official Repository

        sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo

3. Install Docker Engine + CLI + containerd

        sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

 4. Enable & Start Docker Service

        sudo systemctl enable --now docker

5. Test Docker Installation

        sudo docker run hello-world

6. List Docker Images

        sudo docker images

