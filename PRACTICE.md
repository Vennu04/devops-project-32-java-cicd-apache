# Practice Module — Real Time CI/CD Pipeline for Java Application to Deploy on Apache Server

A hands-on lab to run this project's actual Jenkins pipeline against the vendored Spring PetClinic app (`JavaApp-CICD/`): compile and test with Maven, gate on SonarQube and OWASP Dependency-Check, build and scan a Docker image with Trivy, push to Docker Hub, require manual approval, then deploy both to a standalone Docker container and to Tomcat 9 on the same host.

## Prerequisites

- AWS account, Terraform, AWS CLI
- Docker Hub account
- Gmail account with an App Password (pipeline emails an approver and a build report)
- Basic Jenkins administration familiarity

## Part A — Provision the Jenkins host

1. From a local machine, install Terraform and AWS CLI, then `aws configure`.
2. In `Jenkins-Server-TF`: create the S3 bucket + DynamoDB table referenced in `backend.tf`, set your key pair name in `variables.tfvars`, then:
   ```bash
   terraform plan --var-file=variables.tfvars
   terraform apply --var-file=variables.tfvars
   ```
3. SSH into the new EC2 instance and confirm Jenkins is up: `http://<public-ip>:8080`, login with `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`.

**Checkpoint:** `terraform apply` completes and you can log into Jenkins with the initial admin password.

## Part B — Install and wire the toolchain

1. Install the plugins: Eclipse Temurin Installer, SonarQube Scanner, Email Extension, Docker + Docker Commons + Docker Pipeline + Docker API + Docker Build Step, OWASP Dependency-Check.
2. Configure Manage Jenkins > Tools: a JDK, `maven3`, `sonar-scanner`, `DP-Check`, and `docker` — **pick one JDK version and use it consistently** (this project's own `pom.xml` targets Java 1.8 while the Jenkinsfile's `jdk17` tool doesn't match — don't repeat that inconsistency).
3. Stand up SonarQube on the same instance's port 9000 (or a separate host), generate a token, add it as a Jenkins Secret Text credential, and register the server URL under Manage Jenkins > System > SonarQube Servers.
4. Create a Docker Hub credential (`docker`) and a GitHub personal access token credential for repo checkout.
5. Set up Email Notification with a Gmail App Password (port 465 open in the security group).

**Checkpoint:** a manual "Test Connection" against SonarQube succeeds, and a test build can pull your GitHub repo using the stored credential.

## Part C — Install Tomcat 9 alongside Jenkins

1. On the Jenkins host:
   ```bash
   sudo wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.65/bin/apache-tomcat-9.0.65.tar.gz
   sudo tar -xvf apache-tomcat-9.0.65.tar.gz
   ```
2. Add an admin user to `conf/tomcat-users.xml`, comment out the `RemoteAddrValve` restriction in both the `manager` and `host-manager` `context.xml` files, and symlink `startTomcat`/`stopTomcat`.
3. Change the connector port in `conf/server.xml` from 8080 to **8083** (8080 is Jenkins).
4. Grant `ubuntu` and `jenkins` passwordless `sudo` for the specific `cp` command that lands the WAR in `webapps/` (`visudo`).

**Checkpoint:** `http://<host-ip>:8083` shows the Tomcat landing page, and `sudo -u jenkins cp <any-file> /opt/apache-tomcat-9.0.65/webapps/` runs without a password prompt.

## Part D — Run the real pipeline

1. Create a Jenkins Pipeline job pointed at `JavaApp-CICD/Jenkinsfile` (or paste its contents into the Pipeline script box).
2. Trigger a build and watch it move through the actual stages in this repo's `Jenkinsfile`: `clean workspace` → `Checkout From Git` → `mvn clean compile` → `mvn test` → SonarQube analysis (`sonar.projectKey=Petclinic`) → quality gate wait → `mvn clean install` → OWASP Dependency-Check → Docker build/tag/push (`sreedhar8897/petclinic:latest`) → Trivy image scan → clean up any existing `pet1` container → **Manual Approval** (emails an approver, times out after 10 minutes) → `docker run -d --name pet1 -p 8082:8080` → copy `target/petclinic.war` into Tomcat's `webapps/`.
3. Approve the deployment gate when the email arrives (or directly in the Jenkins UI).

**Checkpoint:** `http://<host-ip>:8083/petclinic` (via Tomcat) and `http://<host-ip>:8082` (via the `pet1` container) both serve the PetClinic UI from the *same* build artifact.

## Part E — Compare the Ansible-driven path

This repo also ships a second, independent deploy path via Ansible (`docker.yaml`, `deploy-k8s.yaml`) that is not wired into the Jenkinsfile:

1. Read `docker.yaml` — it builds `petclinic7`, tags/pushes it as `sevenajay/petclinic7:latest`, and runs it as `pet1` on port 8081. Note that the Docker Hub credential must come from Ansible Vault or an environment variable — never inline in the playbook (the original file had a credential inlined; treat that as a rotate-immediately event if you ever see it in the wild).
2. Read `deploy-k8s.yaml` — it copies a `deployment.yaml` (Kubernetes Deployment + LoadBalancer Service for `sevenajay/petclinic7:latest`) to a K8s control host and applies it.
3. If you want to actually run this path, replace the inline credential reference with `ansible-vault` or `--extra-vars`, then: `ansible-playbook docker.yaml` followed by `ansible-playbook deploy-k8s.yaml` against your own inventory.

**Checkpoint:** you can explain, in your own words, why this repo effectively has two unrelated deployment mechanisms (Jenkinsfile→Docker+Tomcat vs. Ansible→K8s) pushing to two different Docker Hub image names — this is a real signal of an unreconciled/in-progress project, not a bug in your setup.

## Clean up

1. `docker stop pet1 && docker rm pet1` on the Jenkins host
2. Remove the WAR from Tomcat's `webapps/` and stop Tomcat (`sudo stopTomcat`)
3. Delete the Docker Hub image tag(s) you pushed, if no longer needed
4. If you ran the Ansible/K8s path: `kubectl delete -f deployment.yaml` (or `deploy.yaml`'s referenced manifest) against that cluster
5. From the Terraform directory: `terraform destroy --var-file=variables.tfvars` to remove the Jenkins EC2 instance and its networking
6. Delete the S3 bucket and DynamoDB table used for Terraform state, once you're sure no other environment depends on them
7. Revoke the Gmail App Password, the Docker Hub PAT, and the GitHub token created for this lab

## Review Questions

1. `pom.xml` pins Java 1.8 (`maven.compiler.source`/`target`), but the Jenkinsfile configures a Jenkins `jdk17` tool for the build. What actually happens when a JDK 17 `javac`/toolchain compiles code targeting the `1.8` source/target level, and why might this "work" in CI while masking a real incompatibility?
2. The pipeline's `Manual Approval` stage emails an approver and blocks for up to 10 minutes with `input()`. What happens to the Jenkins executor/agent while that pipeline is paused waiting for approval, and why does that matter if you're running a small, resource-constrained self-hosted setup?
3. The `Deploy to container` stage runs `docker run -d --name pet1 -p 8082:8080 ...` directly on the Jenkins host, and the `Deploy To Tomcat` stage copies the WAR into the same host's Tomcat. What's the operational risk of deploying an application onto the same machine that runs your CI orchestrator, versus deploying to a separate target host or environment?
4. This project ships two independent, non-integrated deployment paths — a Jenkinsfile pushing `sreedhar8897/petclinic:latest` to a Docker container + Tomcat, and an Ansible playbook pushing a differently-named image (`sevenajay/petclinic7:latest`) to Kubernetes. If you had to unify these into one pipeline, what would you need to reconcile first (image naming, target environment, credential storage)?
5. The original `docker.yaml` Ansible playbook had a Docker Hub credential written directly into the YAML file (visible in plaintext to anyone with repo read access, and preserved forever in git history once committed). Why is `ansible-vault` or a CI secret store a categorically different risk profile than "just don't commit it next time" — what happens to the already-committed value?
6. Tomcat's `manager` and `host-manager` `context.xml` `RemoteAddrValve` restriction (which normally limits manager access to `127.0.0.1`) is explicitly commented out in this setup so Jenkins can deploy remotely. What's the resulting exposure if the Tomcat manager port/security group were ever accidentally opened to `0.0.0.0/0`, and what's a safer alternative to achieve the same remote-deploy capability (hint: think about what mechanism this Jenkinsfile actually uses instead of the Tomcat Manager API)?
