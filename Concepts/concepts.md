# Ansible Concepts

These core concepts apply to all uses of Ansible. Understanding them will help you work effectively with Ansible and its documentation.

---

## Control Node

The **control node** is the machine where you run Ansible CLI tools such as:

- `ansible`
- `ansible-playbook`
- `ansible-vault`
- `ansible-console`

Any system that meets the software requirements can act as a control node, including:

- Laptops  
- Desktops  
- Servers  
- Containers (Execution Environments)

Multiple control nodes can exist, but Ansible does not coordinate between them by default.

---

## Managed Nodes

Also called **hosts**, managed nodes are the target machines that Ansible manages. These can include:

- Servers  
- Network devices  
- Cloud instances  
- Any reachable computer  

Ansible is typically **not installed** on managed nodes. It connects remotely (usually via SSH). Installing Ansible on managed nodes is only required in rare setups like `ansible-pull`.

---

## Inventory

The **inventory** is a list of managed nodes provided by one or more inventory sources.

It defines:

- Hostnames or IP addresses  
- Host-specific variables  
- Groups of hosts  

Inventories allow you to:

- Select specific hosts in a play  
- Assign variables to groups  
- Manage large infrastructures efficiently  

An inventory file is sometimes called a **hostfile**.

---

# Playbooks

A **playbook** is a YAML file that defines automation workflows.

- It contains one or more **plays**
- It is the file executed by `ansible-playbook`
- It is human-readable and easy to maintain

---

## Plays

A **play** is the main execution unit inside a playbook.

It:

- Maps managed nodes (hosts) to tasks  
- Contains variables  
- Includes roles  
- Defines an ordered list of tasks  

A play essentially loops over:

- Target hosts  
- Tasks to execute  

---

## Roles

A **role** is a structured way to organize reusable Ansible content.

A role can include:

- Tasks  
- Handlers  
- Variables  
- Templates  
- Files  
- Plugins  

Roles must be imported into a play before use.

---

## Tasks

A **task** defines a single action to be executed on a managed node.

Examples:

- Install a package  
- Start a service  
- Create a user  

You can run a single task using:

- `ansible` (ad hoc command)  
- `ansible-console`  

---

## Handlers

A **handler** is a special type of task.

It only runs when:

- A previous task notifies it  
- That task results in a **changed** state  

Handlers are commonly used to:

- Restart services  
- Reload configurations  

---

## Modules

**Modules** are the actual pieces of code Ansible runs on managed nodes to perform tasks.

Each module performs a specific function, such as:

- Managing users  
- Installing packages  
- Configuring databases  
- Managing network devices  

Modules are:

- Executed remotely  
- Grouped into collections  
- Called inside tasks  

---

## Plugins

**Plugins** extend Ansible’s core functionality.

Types of plugins include:

- **Connection plugins** – control how Ansible connects to hosts  
- **Filter plugins** – manipulate data  
- **Callback plugins** – customize console output  

Plugins enhance flexibility and behavior control.

---

## Collections

A **collection** is a distribution format for Ansible content.

A collection can contain:

- Playbooks  
- Roles  
- Modules  
- Plugins  

Collections are installed using **Ansible Galaxy**.

Each resource inside a collection can be used independently.

---

