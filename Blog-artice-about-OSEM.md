# Open Source Event Manager
One project of the annual Google Summer of Code is the Open Source Event Manager developed by openSUSE. Let me first start with a short description of OSEM: 

> An event management tool tailored to Free and Open Source Software conferences.

That's it. With OSEM it's incredible easy to set up and manage all tasks to organize a successful open source conference! This year three students spend their summer to make OSEM better. Last week the midterms are past and now it is time to take a short summary about what we have achieved so far.

## The Landing Page
One goal of conference organizers is to reach the desired amount of registrations and submitted proposals. To achieve this, it is important to show potential participants all information at a glance. One great chance to do this are landing pages. Unfortunately the process till now was to develop a separate landing page and then redirect the users to OSEM for registration and to submit their nice proposals.
But with the success of Gopesh's project we are now able to create a landing page directly in OSEM. After setting up a conference in OSEM the organizers just have to do a few clicks and then the landing page is ready to go. This is awesome, isn't it?

## Necessary refactoring under the hood and open ID feature
As things grow it's sometimes necessary to refactor to keep things maintainable and clear. This, as you can imagine, very crucial task was part of Stella's project. The primary focus was to simplify the user and person model which involved some essential data migrations. Furthermore Stella implemented the openID feature for OSEM. This means that the users can now register e.g. with their google account to osem. I'm sure this encourages users to register for a conference faster!  

## Organizers Dashboard
Last but not least I would like to say a few words about my project: the organizer dashboard! The goal of this project is to develop a opportunity for conference organizers to see all marketing relevant information at a glance. This includes information about user registrations and proposal submissions over time and inform about what happened since their last login. Furthermore organizers are now able to create marketing campaigns including URL tracking codes. This is an incredible useful feature, because now the organizers not only know how many but also where the clicks, registrations and proposal submissions are come from.

## Contribute!
As you can see, there are lots of changes happening these days to OSEM. But there are also still many things left to do! This project is great, because it brings awesome FOSS people from all over the world together. Help us make OSEM even better, come in touch with us on  [GitHub](https://github.com/openSUSE/osem/) or [#osem](irc://irc.freenode.net/)
