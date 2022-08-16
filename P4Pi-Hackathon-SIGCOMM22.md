# Welcome to the P4Pi Hackathon at SIGCOMM 2022!

A half day, in-person hackathon for P4 educators, enthusiasts and newcomers. 

## Time and Location

Friday, August 26, 2022 13:30-18:00 CET

Beurs van Berlage conference venue, Amsterdam
[Details](https://conferences.sigcomm.org/sigcomm/2022/venue.html)

The room is Graanbeurszaal.


## Agenda


| Time  CET       | Session         | 
|-------------------:|-----------------|
| 13:30 - 13:45        | *Introduction*  |
| 13:45 - 14:00        | *Projects brainstorming and forming groups*     | 
| 14:00 - 17:00        | **Hacking!**    |               
| 17:00 - 17:45        | *Project presentations*    |          
| 17:45 - 18:00        | *Closing*       |              

## Audience Expectations and Prerequisites
This hackathon is suitable for both P4 newcomers and existing practitioners. We expect the audiences to have basic knowledge in computer networking, programming skills, and UNIX-based operating system. 

## Communication

Information will be sent by email to registered participants, as well as posted here.

The Slack channel [SIGCOMM #sigcomm22-hackathon](https://app.slack.com/client/T0107RGGMU6/C03RPDXG0TU) will be used before and during the hackathon. Post your questions there!

## Equipment

The hackathon requires participants to bring and use their own laptop. 

It is recommended (but not mandatory) to have a Raspberry Pi platform ready for the tutorial. Please refer to our [Required Equipment](https://github.com/p4lang/p4pi/wiki/Required-Equipment) page.



## P4Pi Image

We strongly recommend preparing a microSD card with the latest P4Pi image prior to the hackathon, as downloading the image and copying it can take significant time. To do so, follow the instructions on the [Installing P4Pi](https://github.com/p4lang/p4pi/wiki/Installing-P4Pi) page. 

Alternatively, we will provide a virtual machine (VM) so that participants can also enjoy the P4Pi environment on their own laptop if they do not have a Raspberry Pi.

If you don't have a Raspberry Pi, you can get started using p4app. [See below for details](#Using-p4app)

## Learning P4

If you are new to P4, we strongly recommend the [P4 Learn page](https://p4.org/learn/).

The following four short videos by Stephen Ibanez are also recommended:

* [Part 1 - Introduction to Data Plane Programming](https://www.youtube.com/watch?v=4w-jEr99pBE)
* [Part 2 - Basics Part I](https://www.youtube.com/watch?v=cvDtVobw9wE)
* [Part 3 - Basics Part II](https://www.youtube.com/watch?v=6LXtneLfAPI)
* [Part 4 - Basic Tunneling Application](https://www.youtube.com/watch?v=KlEi87XYMBE)

In addition, it is helpful to go through the [tutorial exercises on Github](https://github.com/p4lang/tutorials).

## Using p4app

If you don't have a Raspberry Pi, but you want to participate in the hackathon, we recommend you to start with `p4app`. 
`p4app` is a docker-based tool that can be used to develop, run, debug, and test P4 programs.  It is easy to install and simple to use. `p4app` uses a software switch to run the developed P4 program, and `mininet` can be used for testing in an emulation environment.

Our team has prepared two `p4app` examples that will help you to quickly get started.

The instructions related to `p4app` are available in the dedicated [`p4app` folder](https://github.com/p4lang/p4pi/tree/master/p4app) .


## Getting started with P4Pi

The [P4Pi videos playlist](https://youtube.com/playlist?list=PLf7HGRMAlJBw2uudODtQT2B7JRcNgm-vV) provides an introduction to P4Pi, and shows how to use it.

# Tracks and Projects

## Tracks

As P4Pi is useful to different groups of users, there will be 3 project tracks:

* Educators - for participants who aim to use P4PI in their classroom and that will use the hackathon to practice using the platform and develop additional contents.
* Contributors - for participants with previous knowledge in P4 who want to port their code to P4PI or to develop better tools, more applications or other target specific projects.
* Hackers - for participants with expert knowledge in P4 who wish to use the platform for research and development purposes, explore new use cases and come up with cool ideas.

A hackathon project can belong to one or more of the tracks above. No restrictions!

## Proposed Projects

Some proposed project ideas (contact us to suggest more!):

 | Track           | Topic             |
|-----------------|------------------|
 | Hackers         | IP scrambling            |
 | Contributors / Hackers | Advanced firewall |
 | Contributors    | Network configuration        |
  | Contributors         | Port P4 examples to P4Pi |
  | Hackers | P4-based games (e.g., Tic-tac, Wordle) |
 | Educators       | Teaching enhancements    |
|   Hackers | Network monitoring |
|   Hackers | IoT use cases |
|   ... | ...|

   
# FAQ

* Q: I don't have a group. Can I still participate?

  A: Yes! we will be forming groups during the hackathon

* Q: I am only starting with P4. Can I still participate?

  A: Yes! beyond the tutorials mentioned above, we will have mentors that will help during the hackathon. The best way to learn P4 is through hands-on experience.

* Q: Can I contribute to more than one track?

  A: Yes, a project can apply to more than one track.

* Q: Is P4Pi just for teaching P4 or networking at large?

  A: We envision P4Pi as a platform for teaching networking at large, and it was already used this way in course. As P4Pi is still a puppy, the examples are focused on P4. 

## References

Please reference the following papers when citing P4Pi:
* https://github.com/p4lang/p4pi

* "P4Pi: P4 on Raspberry Pi for Networking Education". Sándor Laki, Radostin Stoyanov, Dávid Kis, Robert Soulé, Péter Vörös and Noa Zilberman. ACM SIGCOMM Computer Communication Review, Volume 51, Number 3, July 2021

* "Building an Internet Router with P4Pi". Radostin Stoyanov, Adam Wolnikowski, Robert Soulé, Sándor Laki, and Noa Zilberman. 4th P4 Workshop in Europe (EuroP4) 2021, December 2021.

### Organizers

The following have contributed to the organization of this hackathon (in alphabetic order):

Damu Ding (Oxford), Xinpeng Hong (Oxford), Sandor Laki (ELTE), David Kis (ELTE), Fernando Ramos (IST Lisbon), Salvatore Signorello (Lisbon), Robert Soulé (Yale), Mingyuan Zang (DTU), Noa Zilberman (Oxford)
