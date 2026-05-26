
# Home_Server_Setup

Introduction

This repository documents my personal home server project built using Linux, Docker, SSH, and Tailscale. The purpose of this project is to create a practical learning environment where I can improve my skills in system administration, networking, cybersecurity, remote server management, and self-hosting technologies.

Instead of relying only on theoretical knowledge, I wanted to build and manage a real server environment from scratch. I also wanted to host my own services rather than depending completely on third-party cloud platforms. This project allows me to understand how modern infrastructure works while also creating something useful for daily use.

The server is managed remotely from my Mac using SSH and is designed to be lightweight, expandable, and secure.


Why I Built This Server

I started this project because I wanted both a practical learning environment and a personal self-hosted infrastructure that I could fully manage myself. I was interested in learning Linux servers, Docker containers, networking, remote access, and system administration, but I also wanted to host my own services instead of relying entirely on external cloud services.

Building a home server felt like the perfect project because it combines both learning and real-world usage. Every service I deploy teaches me something new while also making the server more useful for daily life.

The project also helps me:

* Learn Linux administration
* Practice networking concepts
* Understand remote infrastructure management
* Learn containerization with Docker
* Improve troubleshooting skills
* Learn self-hosting technologies
* Build a technical portfolio for future job opportunities

This server is both a learning platform and a long-term personal infrastructure project.


Hardware Used

Main Server

* HP EliteDesk 800 G2 SFF
* Intel Core i5 processor
* SSD storage
* Ubuntu Server installed
* Connected through home network and accessible remotely

Why I Chose This Hardware

I chose the HP EliteDesk because it offers:

* Low power consumption
* Quiet operation
* Reliable enterprise-grade hardware
* Good upgrade options
* Affordable second-hand pricing
* Enough performance for multiple self-hosted services

One downside of using an SFF (Small Form Factor) system is limited internal expansion compared to larger desktops or rack servers. However, for learning and personal hosting, it provides a very good balance between performance, efficiency, and cost.


Operating System

The server runs:

* Ubuntu Server

I specifically chose Ubuntu Server instead of a desktop operating system because:

* It is lightweight
* Uses fewer system resources
* Has strong community support
* Is commonly used in real server environments
* Works well with Docker and self-hosted services

I also wanted to become comfortable managing systems entirely through the terminal without depending on a graphical interface.


Remote Access Setup

The server is mainly managed remotely from my MacBook using SSH.

Technologies Used

* SSH
* Tailscale

Why I Use SSH

SSH allows secure remote terminal access to the server from anywhere on the network. This helps me manage the server without needing a monitor or keyboard connected directly to it.

Why I Use Tailscale

Tailscale allows secure remote access without exposing ports directly to the internet. I chose Tailscale because:

* It is beginner friendly
* Easy to configure
* More secure than simple port forwarding
* Works well across multiple devices
* Makes remote access simple even outside my home network

This setup allows me to securely manage my server remotely while learning modern remote networking concepts.


Docker and Containerisation

One of the main goals of this project is learning containerisation using Docker.

Why Docker

Docker makes it easier to:

* Deploy applications quickly
* Keep services isolated
* Reduce dependency issues
* Simplify updates and maintenance
* Rebuild environments consistently

Using containers also helps me understand modern infrastructure and DevOps-style deployment practices.


Current and Planned Services

This server is intended to host several self-hosted applications and services.

Current Focus

* Docker environment setup
* Remote management
* GitHub documentation
* Linux administration practice

Planned Services

* Portainer
* Nextcloud
* Pi-hole
* Plex
* Monitoring dashboards
* Reverse proxy setup
* Domain-based access system
* Backup and automation solutions

As the project grows, this repository will continue documenting configurations, troubleshooting steps, architecture decisions, and lessons learned.


Security Considerations

Since this is an internet-accessible environment, security is an important part of the project.

Some current security practices include:

* Using SSH for remote management
* Using Tailscale instead of exposing ports publicly
* Avoiding storing passwords or sensitive information in GitHub repositories
* Learning Linux permissions and access control
* Keeping services updated regularly

Future improvements may include:

* Reverse proxy security
* SSL certificates
* Firewall hardening
* Monitoring and logging
* VPN-only service access


Challenges Faced

Some of the challenges faced during this project include:

* Learning Linux command-line management
* Understanding Docker networking
* Remote access troubleshooting
* SSH configuration
* Understanding storage and networking concepts
* Managing services without a graphical interface

These challenges are also the reason this project has been valuable for learning.


What I Am Learning

This project is helping me improve practical skills in:

* Linux administration
* Docker and containers
* Networking
* Remote infrastructure management
* Self-hosting
* Troubleshooting
* Documentation practices
* Cybersecurity fundamentals


Future Goals

Some future goals for this project include:

* Fully self-hosted cloud storage
* Secure remote access architecture
* Service monitoring dashboards
* Automated backups
* Learning reverse proxies and DNS management
* Infrastructure automation
* Better understanding of system security and hardening


Final Notes

This repository is a long-term learning and infrastructure project. The goal is not only to host services, but also to continuously improve technical skills through practical implementation, troubleshooting, experimentation, and documentation.

As I continue learning, this repository will evolve alongside the server itself.
