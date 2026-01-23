# Ansible Apache Role

An Ansible role for automated installation and configuration of Apache HTTP Server on Linux systems. This role ensures consistent, idempotent Apache deployments across multiple servers.

## Overview

This Ansible role automates the installation, configuration, and management of Apache web server. It follows Ansible best practices with a modular structure, making it reusable and maintainable across different environments.

## Features

- **Automated Installation**: Installs Apache on various Linux distributions
- **Idempotent Operations**: Safe to run multiple times without side effects
- **Modular Structure**: Well-organized role structure following Ansible conventions
- **Configurable**: Customizable through variables and templates
- **Multi-Distribution Support**: Works with Ubuntu, Debian, CentOS, RHEL
- **Handler Support**: Proper service management with handlers
- **Testing Support**: Includes test playbooks for validation

## Tech Stack

- **Configuration Management**: Ansible
- **Web Server**: Apache HTTP Server
- **Supported OS**: Ubuntu, Debian, CentOS, RHEL, Amazon Linux

## Role Structure

```
Ansible-apache-role/
├── defaults/          # Default variables
│   └── main.yml
├── files/            # Static files to copy
├── handlers/         # Handlers for service management
│   └── main.yml
├── meta/             # Role metadata and dependencies
│   └── main.yml
├── tasks/            # Main tasks
│   └── main.yml
├── templates/        # Jinja2 templates
├── tests/           # Test playbooks
│   └── test.yml
└── vars/            # Role variables
    └── main.yml
```

## Prerequisites

- **Ansible** (2.9 or higher) installed on control node
- **Python** (2.7 or 3.x) on target hosts
- **SSH access** to target servers
- **Sudo privileges** on target servers (for package installation)

## Installation

### Install Ansible

**macOS**:
```bash
brew install ansible
```

**Linux (Ubuntu/Debian)**:
```bash
sudo apt update
sudo apt install ansible -y
```

**Linux (CentOS/RHEL)**:
```bash
sudo yum install epel-release -y
sudo yum install ansible -y
```

**Using pip**:
```bash
pip install ansible
```

## Usage

### Basic Usage

Create a playbook (`playbook.yml`):

```yaml
---
- hosts: webservers
  become: yes
  roles:
    - Ansible-apache-role
```

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

### With Custom Variables

```yaml
---
- hosts: webservers
  become: yes
  vars:
    apache_port: 8080
    apache_document_root: /var/www/custom
  roles:
    - Ansible-apache-role
```

### Using Inventory File

Create `inventory.ini`:

```ini
[webservers]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

Run with inventory:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Role Variables

### Default Variables (defaults/main.yml)

```yaml
# Apache package name (varies by OS)
apache_package: "apache2"  # For Debian/Ubuntu
# apache_package: "httpd"  # For CentOS/RHEL

# Apache service name
apache_service: "apache2"  # For Debian/Ubuntu
# apache_service: "httpd"   # For CentOS/RHEL

# Document root
apache_document_root: "/var/www/html"

# Listen port
apache_port: 80

# Server name
apache_server_name: "localhost"

# Enable modules
apache_modules:
  - rewrite
  - ssl
  - headers
```

### Override Variables

You can override any default variable in your playbook:

```yaml
---
- hosts: webservers
  become: yes
  vars:
    apache_port: 8080
    apache_document_root: /var/www/myapp
    apache_modules:
      - rewrite
      - ssl
      - proxy
      - proxy_http
  roles:
    - Ansible-apache-role
```

## Tasks

The role performs the following tasks:

1. **Install Apache**: Installs Apache package based on OS
2. **Configure Apache**: Sets up configuration files
3. **Enable Modules**: Enables specified Apache modules
4. **Manage Service**: Ensures Apache service is running and enabled
5. **Configure Firewall**: Opens required ports (if firewall is present)

## Handlers

The role includes handlers for:

- **Restart Apache**: Restarts Apache service when configuration changes
- **Reload Apache**: Reloads Apache configuration without full restart

## Dependencies

This role has no external dependencies. However, you may want to use it with:

- Firewall configuration roles
- SSL certificate management roles
- Monitoring roles

## Example Playbooks

### Simple Apache Installation

```yaml
---
- name: Install and configure Apache
  hosts: webservers
  become: yes
  roles:
    - Ansible-apache-role
```

### Apache with Custom Configuration

```yaml
---
- name: Configure Apache for web application
  hosts: webservers
  become: yes
  vars:
    apache_port: 8080
    apache_document_root: /var/www/myapp
    apache_server_name: "example.com"
  roles:
    - Ansible-apache-role
  tasks:
    - name: Copy custom index.html
      copy:
        src: index.html
        dest: "{{ apache_document_root }}/index.html"
```

### Multi-Environment Deployment

```yaml
---
- name: Deploy Apache to production
  hosts: production_webservers
  become: yes
  vars:
    apache_port: 80
    apache_server_name: "prod.example.com"
  roles:
    - Ansible-apache-role

- name: Deploy Apache to staging
  hosts: staging_webservers
  become: yes
  vars:
    apache_port: 8080
    apache_server_name: "staging.example.com"
  roles:
    - Ansible-apache-role
```

## Testing

### Test the Role

Run the included test playbook:

```bash
ansible-playbook tests/test.yml -i tests/inventory
```

### Manual Testing

After deployment, verify Apache is running:

```bash
# Check Apache status
sudo systemctl status apache2  # Ubuntu/Debian
sudo systemctl status httpd     # CentOS/RHEL

# Test HTTP response
curl http://localhost

# Check Apache configuration
apache2ctl -t  # Ubuntu/Debian
httpd -t       # CentOS/RHEL
```

## Best Practices

1. **Use Variables**: Always use variables for configurable values
2. **Idempotency**: Ensure tasks are idempotent (safe to run multiple times)
3. **Handlers**: Use handlers for service restarts to avoid unnecessary restarts
4. **Templates**: Use Jinja2 templates for configuration files
5. **Testing**: Test roles in a development environment first
6. **Documentation**: Document all variables and usage examples
7. **Version Control**: Keep roles in version control (Git)

## Troubleshooting

### Role fails to install Apache
- Verify target hosts are accessible via SSH
- Check sudo privileges on target hosts
- Ensure package manager is working (apt/yum)

### Apache service won't start
- Check Apache configuration: `apache2ctl -t` or `httpd -t`
- Review error logs: `/var/log/apache2/error.log` or `/var/log/httpd/error_log`
- Verify port is not already in use: `netstat -tulpn | grep :80`

### Configuration not applied
- Ensure handlers are triggered (check for "notified" in playbook output)
- Verify template files are correct
- Check file permissions on configuration files

## Security Considerations

- Keep Apache updated to latest version
- Configure firewall rules appropriately
- Use SSL/TLS for production deployments
- Restrict access using security groups/firewalls
- Regularly review and update configurations
- Follow principle of least privilege

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Update documentation
6. Submit a pull request

## Related Projects

- [Terraform Infrastructure](https://github.com/Archinxua/Terraform) - AWS infrastructure provisioning
- [CI/CD Pipeline](https://github.com/Archinxua/Node-App) - Jenkins CI/CD implementation
- [Complete DevOps Automation](https://github.com/Archinxua/Portfolio-App-Automation) - End-to-end DevOps pipeline

## Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)

## License

BSD

## Author

Archin Joshi
