****Step 1. Update System****

        sudo dnf update -y

****Step 2. Install Java (Required for Jenkins)****

        sudo dnf install java-17-openjdk -y

        java --version

****Step 3. Add the Official Jenkins Repository****

        sudo dnf install wget -y

        sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo

****Step 4. Import Jenkins GPG Key****

        sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

****Step 5. Install Jenkins****

        sudo dnf install jenkins -y

****Step 6. Start & Enable Jenkins Service****

        sudo systemctl daemon-reload

        sudo systemctl enable jenkins

        sudo systemctl start jenkins

        sudo systemctl status jenkins


