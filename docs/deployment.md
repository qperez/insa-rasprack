---
title: Deployment
layout: default
nav_order: 5
permalink: /deployment/
---

# Deployment

A dedicated repository contains the deployment files of the INSA Rasprack:
[qperez/insa-rasprack-deployment](https://github.com/qperez/insa-rasprack-deployment).

## Operating system

Each machine is installed with [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/) (formerly Raspbian), with SSH configured
so that it can be administered remotely.

## Provisioning with Ansible

Once the machines are reachable over SSH, we use [Ansible](https://docs.ansible.com/)
to deploy to them.
