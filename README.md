cat << 'EOF' > README.md
# Local GitLab with GitLab Runner (Docker)

This project allows you to run a **local GitLab CE** and **GitLab Runner** using Docker for testing and development.

---

## 📂 Project Structure

Create folders to persist GitLab and Runner configuration:

```bash
mkdir -p gitlab
mkdir -p runner
```
## 🖥 /etc/hosts Setup

Add the following line to your host's /etc/hosts so that the Runner can access GitLab:

```bash
127.0.0.1 gitlab.local
```

## 🚀 Start GitLab and Runner

```bash
docker-compose up -d gitlab
```
Check website http://gitlab.local:8929
GitLab may take a few minutes to fully start.

Get password 
 
```bash
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```
Login: root

Password: output of the command above

## 🏷 Register GitLab Runner

After both containers are up, register the Runner:
YOUR_REGISTRATION_TOKEN you can get in admon panel
```bash
docker exec -it gitlab-runner gitlab-runner register \
  --non-interactive \
  --url "http://gitlab.local:8080" \
  --registration-token "YOUR_REGISTRATION_TOKEN" \
  --executor "shell" \
  --description "local-runner" \
  --tag-list "local,test" \
  --run-untagged="true" \
  --locked="false"

```
You can get the registration token in GitLab: Admin → CI/CD → Runners → Registration token

✅ Run a Simple Pipeline

Create a .gitlab-ci.yml file in your project
Push the project to your local GitLab repository and verify that the job runs successfully.