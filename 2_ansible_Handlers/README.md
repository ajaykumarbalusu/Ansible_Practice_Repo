# Ansible Handlers Demo

This project demonstrates how Ansible handlers work in a real DevOps scenario.

The example uses Ansible to configure Apache web servers and deploy a website.

The Apache service is restarted only when the website file is changed.

---

## Architecture

```text
                    Ansible Control Node
                            |
                            | SSH
                            |
                  +---------+---------+
                  |                   |
                  v                   v
                Web01               Web02
                  |                   |
                  v                   v
               Apache              Apache
                  |                   |
                  v                   v
              index.html          index.html
