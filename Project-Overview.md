
# Overview

The purpose of this project is to create Linux char driver to log PPS (pulse per second) events with maximum timing precision. It needs to be pointed out that PPS driver already exists in the Linux kernel and is used for things NTP time sync. However purpose of this project is use this example to learn Linux internals and possibly creating somewhat different interrupt handling.

New PPS device shall be able to use circular buffer to log times of hardware events. It is assumed that user-space program shall be able to retrieve timestamps up to certain level.

The motivation is to be able to obtain most accurate time stamps for serial data, which is broader topic, but logging interrupt times would be a good start.  In the past I faced the problem when RS-232 data had to be timestamped with most accurate precision.  If C user-space API is used to handle serial data there are inevitable and not well defined delays between when say CR character arrives on the serial wire and when the same character becomes available to the C program.  Ideally I want to be able to retrieve not only char data itself but also kernel-level time stamp for each char or for some of them (say for CR if dealing with ASCII data)

![diagram](pictures/diagram.svg)

# Target Build System
The first implementation shall use buildroot but I want to explore yocto option as well.

# Hardware Platform

TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.