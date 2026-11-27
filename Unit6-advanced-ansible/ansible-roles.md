# Ansible Roles and Modular Automation

This guide covers the architecture, directory structure, creation, and execution of **Ansible Roles**, utilizing **Ansible Galaxy**, and structuring enterprise-grade reusable automation.

---

## 1. What is an Ansible Role?

An **Ansible Role** is a standardized, self-contained file and folder structure used to bundle variables, tasks, handlers, templates, and modules into reusable, shareable units.

### Why Use Roles?
- **Separation of Concerns**: Deconstructs monolithic 1,000-line playbooks into clean, dedicated directories.
- **Portability & Sharing**: A well-designed role (e.g., `geerlingguy.nginx`) can be shared across multiple projects and teams via Git or Ansible Galaxy.
- **Automatic Path Resolution**: Tasks, templates, and handlers automatically know where to look for relative files without hardcoding paths.

---

## 2. Standard Role Directory Structure

Every standard Ansible role follows this layout:

```text
roles/nginx_server/
├── defaults/
│   └── main.yml        # Default variables with lowest precedence (easy to override)
├── vars/
│   └── main.yml        # Internal role variables with high precedence
├── tasks/
│   └── main.yml        # Main list of tasks executed by the role
├── handlers/
│   └── main.yml        # Handlers triggered by notify directives
├── templates/
│   └── nginx.conf.j2   # Jinja2 templates rendered on managed nodes
├── files/
│   └── static.html     # Static files copied to managed nodes
├── meta/
│   └── main.yml        # Role metadata, author info, dependencies
└── README.md           # Documentation and usage instructions
```

---

## 3. Creating a Custom Role from Scratch

Let's build a production-grade `nginx_server` role.

### Step 1: Initialize the Role Skeleton
Use `ansible-galaxy` to generate the official directory structure:

```bash
mkdir -p roles
cd roles
ansible-galaxy role init nginx_server
```

### Step 2: Define Default Variables (`roles/nginx_server/defaults/main.yml`)
```yaml
---
# defaults file for nginx_server
nginx_port: 80
nginx_server_name: localhost
nginx_doc_root: /var/www/html
nginx_worker_connections: 1024
nginx_enable_status: false
```

### Step 3: Create the Jinja2 Template (`roles/nginx_server/templates/nginx.conf.j2`)
```jinja2
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections {{ nginx_worker_connections }};
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen {{ nginx_port }};
        server_name {{ nginx_server_name }};
        root {{ nginx_doc_root }};
        index index.html index.htm;

        location / {
            try_files $uri $uri/ =404;
        }

        {% if nginx_enable_status %}
        location /nginx_status {
            stub_status on;
            allow 127.0.0.1;
            deny all;
        }
        {% endif %}
    }
}
```

### Step 4: Define Handlers (`roles/nginx_server/handlers/main.yml`)
```yaml
---
# handlers file for nginx_server
- name: Restart Nginx
  service:
    name: nginx
    state: restarted

- name: Reload Nginx
  service:
    name: nginx
    state: reloaded
```

### Step 5: Define Tasks (`roles/nginx_server/tasks/main.yml`)
```yaml
---
# tasks file for nginx_server
- name: Install Nginx package
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: Create custom document root
  file:
    path: "{{ nginx_doc_root }}"
    state: directory
    owner: www-data
    group: www-data
    mode: '0755'

- name: Deploy dynamic Nginx configuration from Jinja2 template
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
  notify: Reload Nginx

- name: Deploy sample index page
  copy:
    dest: "{{ nginx_doc_root }}/index.html"
    content: "<h1>Automated by Ansible Role: nginx_server</h1>\n"
    owner: www-data
    group: www-data
    mode: '0644'

- name: Ensure Nginx service is enabled and started
  service:
    name: nginx
    state: started
    enabled: yes
```

---

## 4. Invoking Roles in Playbooks

Now, in your root playbook `site.yml`, invoke the role cleanly:

```yaml
---
- name: Configure Web Fleet
  hosts: webservers
  become: true

  roles:
    - role: nginx_server
      vars:
        nginx_port: 8080
        nginx_server_name: "prod.example.com"
        nginx_enable_status: true
```

---

## 5. Working with Ansible Galaxy

**Ansible Galaxy** is the community and vendor hub for Ansible content.

### 1. Searching for Roles:
```bash
ansible-galaxy search nginx
```

### 2. Installing Roles:
```bash
# Install Jeff Geerling's famous Docker role
ansible-galaxy install geerlingguy.docker
```

### 3. Using a `requirements.yml` File:
In team environments, pin dependencies in `requirements.yml`:

```yaml
---
roles:
  - name: geerlingguy.nginx
    version: 3.1.4
  - name: geerlingguy.mysql
    version: 4.3.0
```

Install all listed roles in one command:
```bash
ansible-galaxy install -r requirements.yml -p ./roles
```

---

## 6. Summary Check

- [x] Describe standard role anatomy (`tasks`, `handlers`, `templates`, `defaults`, `vars`).
- [x] Generate role skeletons using `ansible-galaxy role init`.
- [x] Parameterize configurations using Jinja2 templates (`.j2`).
- [x] Declare and execute roles inside playbooks with parameter overrides.
- [x] Install external community roles via Ansible Galaxy.
