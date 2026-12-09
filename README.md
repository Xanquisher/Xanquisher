Hi, I'm Jayesh. I'm a network engineer, and for the past while I've been working in data center infrastructure, where racks, cabling, switches and servers all have to come together and keep running at a very large scale. Seeing that side of networking up close is what made me want to understand the technology underneath even better, so I study it and build things in my own time.

I finished my master's in Computer Networking and Telecommunications at George Mason University and earned my CCNA along the way. Right now I'm working toward CCNP, getting more comfortable with Linux, and learning to automate network and server work with Python and Ansible. My goal is to move into a network or systems engineering role where I can design and run the kind of infrastructure I currently help deliver.

Most of what you'll find here is practice for exactly that. The idea behind each project is to build a small version of something real, break it on purpose, and then work out how to fix it and how to notice it earlier next time. Each one has its own README that walks through the design, the steps and the problems that came up.

**Infrastructure and networking projects**

- [linux-hardened-server-lab](https://github.com/Xanquisher/linux-hardened-server-lab) builds a few servers from scratch and hardens them: services and timers, disks and LVM, a firewall, key-only SSH, TLS certificates, central logging and Ansible, with Rocky Linux alongside Ubuntu for comparison.
- [docker-kubernetes-app-lab](https://github.com/Xanquisher/docker-kubernetes-app-lab) packages a small shop application, runs it with Docker Compose and then on a three-node Kubernetes cluster with ingress, autoscaling and Prometheus and Grafana for monitoring.
- [containerlab-network-lab](https://github.com/Xanquisher/containerlab-network-lab) is a leaf-spine data center fabric built from Nokia SR Linux routers, with eBGP, link failure tests and a set of fault drills.
- [vyos-ansible-network-automation-lab](https://github.com/Xanquisher/vyos-ansible-network-automation-lab) uses Ansible to push routing changes to VyOS routers and then proves the change worked by comparing routing tables before and after.
- [aws-vpc-terraform-lab](https://github.com/Xanquisher/aws-vpc-terraform-lab) describes a two-zone AWS web setup with a load balancer, auto scaling and alarms in Terraform. It has been tested against a mock of AWS rather than a real account, and the README says so.

**Software projects**

- [Job-Autopilot](https://github.com/Xanquisher/Job-Autopilot) is a Python pipeline that collects job postings, filters them, keeps track of them and helps fill in applications.
- [argus-personal-ai-agent](https://github.com/Xanquisher/argus-personal-ai-agent) is the design and early code for a personal assistant.
- [ai-wellness-score-app](https://github.com/Xanquisher/ai-wellness-score-app) is a small web app that gives a daily wellness score from three questions.

If you'd like to talk about networking, infrastructure or any of these projects, you can find me on [LinkedIn](https://linkedin.com/in/jayeshs34).
