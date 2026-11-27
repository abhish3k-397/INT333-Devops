# Advanced Playbook Features and Control Flow

This guide covers advanced Ansible playbook features including **Handlers**, **Variables**, **Facts**, interactive **Prompts**, selective execution with **Tags**, error recovery using **Blocks**, and managing **Environment Variables**.

---

## 1. Handlers: Reactive Event-Driven Tasks

### What is a Handler?
A **Handler** is a specialized task that only runs when explicitly triggered by a `notify` directive from another task whose status was **changed**.

### Key Rules of Handlers:
- Handlers run once and only once at the very end of the play, regardless of how many tasks notified them.
- If no task changes state, handlers do not run (preserving idempotency).

```yaml
---
- name: Web Server with Handlers
  hosts: webservers
  become: true

  tasks:
    - name: Deploy updated Nginx configuration
      copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
      notify: Restart Nginx Service

  handlers:
    - name: Restart Nginx Service
      service:
        name: nginx
        state: restarted
```

---

## 2. Variables and Facts

### Variable Precedence:
Variables can be defined in multiple locations (from lowest to highest precedence):
1. Role defaults (`defaults/main.yml`)
2. Inventory vars / `group_vars/`
3. Play vars (`vars:` block)
4. Playbook `vars_files`
5. Task vars (`vars:` under a task)
6. Extra vars passed on the command line (`-e "key=value"` - Highest precedence)

### Using Facts (`ansible_facts`):
Ansible automatically executes the `setup` module to discover facts before running tasks:

```yaml
- name: Display Host Facts
  hosts: all
  tasks:
    - name: Print OS and Memory Info
      debug:
        msg: >
          Host {{ ansible_facts['hostname'] }} runs {{ ansible_facts['distribution'] }}
          version {{ ansible_facts['distribution_version'] }} with
          {{ ansible_facts['memtotal_mb'] }} MB RAM.
```

---

## 3. Interactive Prompts (`vars_prompt`)

When playbooks require sensitive credentials that should not be stored in files or Git, prompt the operator at execution time:

```yaml
---
- name: Create System User with Prompted Password
  hosts: all
  become: true

  vars_prompt:
    - name: new_username
      prompt: "Enter the new username to create"
      private: false

    - name: new_password
      prompt: "Enter password for the user"
      private: true
      encrypt: "sha512_crypt"
      confirm: true

  tasks:
    - name: Create user account
      user:
        name: "{{ new_username }}"
        password: "{{ new_password }}"
        shell: /bin/bash
        state: present
```

---

## 4. Tags: Selective Task Execution

Tags allow you to run or skip specific subsets of tasks within a large playbook.

```yaml
tasks:
  - name: Install dependencies
    apt:
      name: [git, curl, nginx]
      state: present
    tags: [packages, setup]

  - name: Copy config file
    template:
      src: app.conf.j2
      dest: /etc/app.conf
    tags: [config]

  - name: Deploy application code
    git:
      repo: https://github.com/example/app.git
      dest: /var/www/app
    tags: [deploy, code]
```

### Executing with Tags:
```bash
# Run only tasks tagged with 'config'
ansible-playbook -i inventory.ini site.yml --tags "config"

# Run tasks tagged with either 'packages' or 'deploy'
ansible-playbook -i inventory.ini site.yml --tags "packages,deploy"

# Skip long-running package installs
ansible-playbook -i inventory.ini site.yml --skip-tags "packages"
```

---

## 5. Blocks: Grouping, Error Handling, and Recovery

**Blocks** allow logical grouping of tasks and provide `try / catch / finally` exception handling using `block`, `rescue`, and `always`.

```yaml
---
- name: Resilient Database Migration
  hosts: dbservers
  become: true

  tasks:
    - name: Execute Migration with Rollback Protection
      block:
        - name: Attempt Database Schema Upgrade
          command: /usr/local/bin/migrate_db.sh --upgrade
          register: migration_result

        - name: Log Successful Upgrade
          debug:
            msg: "Database migration completed without errors."

      rescue:
        - name: Handle Failure and Rollback
          command: /usr/local/bin/migrate_db.sh --rollback
          
        - name: Notify Operations Team of Failure
          uri:
            url: https://hooks.slack.com/services/XXXXX/YYYYY/ZZZZZ
            method: POST
            body_format: json
            body:
              text: "CRITICAL: Database migration failed on {{ inventory_hostname }}! Rolled back."

      always:
        - name: Clean up temporary migration lock files
          file:
            path: /tmp/migration.lock
            state: absent
```

---

## 6. Managing Environment Variables

You can set custom environment variables for individual tasks or the entire play using the `environment` keyword:

```yaml
- name: Install Tooling Requiring Proxy and Custom PATH
  hosts: all
  environment:
    http_proxy: "http://proxy.internal.corp:8080"
    https_proxy: "http://proxy.internal.corp:8080"
    PATH: "/opt/custom/bin:{{ ansible_facts['env']['PATH'] }}"

  tasks:
    - name: Download package via corporate proxy
      get_url:
        url: https://releases.example.com/tool.tar.gz
        dest: /tmp/tool.tar.gz
```

---

## 7. Summary Check

- [x] Configure reactive `handlers` triggered by `notify`.
- [x] Understand variable evaluation order and `ansible_facts`.
- [x] Securely collect credentials at runtime with `vars_prompt`.
- [x] Filter task execution using `--tags` and `--skip-tags`.
- [x] Implement robust error recovery using `block`, `rescue`, and `always`.
- [x] Inject custom environment variables via `environment`.
