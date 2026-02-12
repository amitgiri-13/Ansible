# What is Ansible?

**Ansible automates the management of remote systems and controls their desired state.Ansible is an open-source automation tool that reduces complexity and works across different environments. It allows you to automate virtually any IT task with ease.**

![alt text](./images/ansible1.png)


## Control node

    A system on which Ansible is installed. You run Ansible commands such as ansible or ansible-inventory on a control node.
## Inventory

    A list of managed nodes that are logically organized. You create an inventory on the control node to describe host deployments to Ansible.

## Managed node

    A remote system, or host, that Ansible controls.

---




## Common Use Cases

- Eliminate repetition and simplify workflows  
- Manage and maintain system configuration  
- Continuously deploy complex software  
- Perform zero-downtime rolling updates  

Ansible uses simple, human-readable scripts called **playbooks** to automate tasks. In a playbook, you define the desired state of a local or remote system. Ansible then ensures that the system matches and remains in that defined state.

---

# Core Principles of Ansible

## 1. Agent-less Architecture

Ansible does not require installing additional software (agents) on managed nodes.  
It uses SSH to communicate with remote systems, reducing maintenance overhead.

## 2. Simplicity

- Playbooks use clean and readable **YAML syntax**.  
- Code often reads like documentation.  
- Uses existing OS credentials for authentication.  
- Decentralized architecture.

## 3. Scalability and Flexibility

- Modular design supports:
  - Multiple operating systems  
  - Cloud platforms  
  - Network devices  
- Easily scale automation across many systems.

## 4. Idempotence and Predictability

Ansible ensures **idempotency**:
- If the system is already in the desired state, no changes are made.
- Running the same playbook multiple times produces the same result without unintended side effects.

---

## Installation

```bash
# create virtual environment
python -m venv .env

# activate virtual environment
source .env/bin/activate

# install ansible
pip install ansible
```

---

