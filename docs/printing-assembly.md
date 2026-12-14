---
title: Printing and assembly
layout: default
nav_order: 4
permalink: /printing-assembly/
---

# Printing and assembly

## 1) 3D Printing

Thomas Voisin has printed the models presented in section [3D Models]({{ '/3d-models/' | relative_url }}) on a Prusa XL 3D printer.
Prusa XL is a "professional" printer but all the models are printable on printers like Creality Ender 3.
**The printing time on Prusa XL is around 20 hours.**

![Image of the 3D printer Prusa XL at INSA Rennes.](/insa-rasprack/assets/img/prusa_xl.jpg)

## 2) Assembly

The rack is assembled according to the instructions provided by [mkelement](https://makerworld.com/en/@mklements) available on [The DIY Life website](https://the-diy-life.com/introducing-lab-rax-a-3d-printable-modular-10-rac). 
A backup link for the assembly instructions is available on the Wayback Machine: [https://web.archive.org/web/20260426180530/https://the-diy-life.com/introducing-lab-rax-a-3d-printable-modular-10-rack-system/](https://web.archive.org/web/20260426180530/https://the-diy-life.com/introducing-lab-rax-a-3d-printable-modular-10-rack-system/)

Here are some our own photos showing some steps of the assembly process:

<style>
  figcaption {
    margin-top: 0.75rem;
    text-align: center;
  }
</style>

<figure>
  <img src="{{ '/assets/img/assembly/inserts_melting.jpg' | relative_url }}" alt="Brass inserts being melted into a vertical post with a soldering iron">
  <figcaption><em>Figure 1: Brass inserts being melted into a vertical post with a soldering iron.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/half_rack.jpg' | relative_url }}" alt="Partially assembled rack with the first Raspberry Pi front plate in place">
  <figcaption><em>Figure 2: Partially assembled rack with the first Raspberry Pi front plate in place.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/back_backplate_raspberry.jpg' | relative_url }}" alt="Back of a Raspberry Pi support, with nuts seated in the hexagonal recesses">
  <figcaption><em>Figure 3: Back of a Raspberry Pi support, with nuts seated in the hexagonal recesses.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/front_backplate_raspberry.jpg' | relative_url }}" alt="Raspberry Pi mounted on its support">
  <figcaption><em>Figure 4: Raspberry Pi mounted on its support.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/mounted_rack_empty.jpg' | relative_url }}" alt="Assembled rack with the seven numbered front plates, before installing the equipment">
  <figcaption><em>Figure 6: Assembled rack with the seven numbered front plates, before installing the equipment.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/panel_right_switch.jpg' | relative_url }}" alt="Right side panel fixed to the Ethernet switch">
  <figcaption><em>Figure 7: Right side panel fixed to the Ethernet switch.</em></figcaption>
</figure>

## 3) Improvements

### Magnetic mounting system

The Raspberry Pi front plates are held in the rack by magnets: neodymium magnets are placed in the rack and
steel plates are fixed on the back of each front plate.
This system makes it easy to rack and unrack each Raspberry Pi.

<figure>
  <img src="{{ '/assets/img/assembly/neodym_magnet.jpg' | relative_url }}" alt="Neodymium magnets in the rack">
  <figcaption><em>Neodymium magnets in the rack.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/assembly/steel_plate_backplate_raspberry.jpg' | relative_url }}" alt="Steel plates on the back of a Raspberry Pi front plate">
  <figcaption><em>Steel plates on the back of a Raspberry Pi front plate.</em></figcaption>
</figure>

### Supervision screen 

To provide a quick and simple overview of the health of the Raspberry Pis,
we installed an 8.8-inch LCD panel on the left side. It is powered over USB
and connected via mini-HDMI to the Raspberry Pi that hosts the Beszel monitoring dashboard.

<figure>
  <img src="{{ '/assets/img/assembly/rasprack_screen.jpg' | relative_url }}" alt="8.8-inch LCD panel on the side of the rack displaying the Beszel monitoring dashboard">
  <figcaption><em>8.8-inch LCD panel on the left side of the rack, displaying the Beszel monitoring dashboard.</em></figcaption>
</figure>

The LCD panel is available in the Bill Of Materials section.