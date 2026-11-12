
# Overview

The purpose of this project is to create Linux char driver to log PPS (pulse per second) events with maximum timing precision. It needs to be pointed out that PPS driver already exists in the Linux kernel and is used for things NTP time sync. However purpose of this project is use this example to learn Linux internals and possibly creating somewhat different interrupt handling.

New PPS device shall be able to use circular buffer to log times of hardware events. It is assumed that user-space program shall be able to retrieve timestamps up to certain level.

The motivation is to be able to obtain most accurate time stamps for serial data, which is broader topic, but logging interrupt times would be a good start.  In the past I faced the problem when RS-232 data had to be timestamped with most accurate precision.  If C user-space API is used to handle serial data there are inevitable and not well defined delays between when say CR character arrives on the serial wire and when the same character becomes available to the C program.  Ideally I want to be able to retrieve not only char data itself but also kernel-level time stamp for each char or for some of them (say for CR if dealing with ASCII data)

![diagram](pictures/diagram.svg)

# Target Build System
The first implementation shall use buildroot but I want to explore yocto option as well.

# Hardware Platform

This should be running on generic Linux platform based on amd64 or arm64. For letter I plan to use RPi3/4 
The list of the proposed hardware:
* Garmin GPS receiver with RS-232 output and PPS output wired to pin 1 or other applicable pin (I have it in my possession)
* Mini-PC like [Advantech UTX-3115](https://www.google.com/search?ibp=oshop&prds=pvt:hg,pvo:29,imageDocid:15192947816505298956,headlineOfferDocid:13886209736813824536,productDocid:13886209736813824536&q=product&sa=X&ved=2ahUKEwjzgqLA_IKYAxW7LUQIHUqbC3kQxa4PegoIAggACAAICxAB) or another OnLogic industrial PC.
* RPI 3/4 boards

There is no need to borrow or purchase anything at least at this point.

# Open Source Projects Used

Linux Kernel serial port / PPS documentation and source code. It is planned to use it for reference with designing completely new module with no plans to borrow the code.

# Previously Discussed Content

I plan to use aesdchar driver as a starting point for my module, as well as some implementation of the circular buffer.

# New Content
I plan to review / learn the following items:
* Interrupt handling in Linux module.
* Using monolithic clock in the Linux module

Other items will be added as needed.

# Shared Material

There will be no shared materials at this point

# Source Code Organization

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.