vagrant

what vagrant is ?
vagrant is the goal is to solve the problem of it works on my machine it doesn't work on production on it or it works on my machine it doesn't work on this on other developers machine that happens because somewhere along the road you might be on a different operating system say your machine is mac or windows machine and you're pushing it out to a linux you know server that alone cause problems you might be running wamp or mamp on your computer or installation of apache slack or you have a different toolset that you're using then another developer at any rate your environments are not the same so solve that by spinning up a virtual machine in our computer that's extact same thing we're going to be pushing to staging or production so we will use virtualBox and vagrant to spin up.

When you run provising script against your virtual machine exactly as you would aginst staging or production so the provisioning it will install the correct version of software and user permission and it will install any other software configuration so end of the day there are basically the same environment 


what is docker?
we have our machine and we have got our project code and docker runs off of containers so i use my docker file which is usually to maybe thirty line file..docket file really small the docker file builds what's called a docker image.it contains all my project code it contains you know say an installation of nodejs if it's node js app that i need and so it's my complete application wrapped up in an image.this image is designed to sit on top so from that image i can then run as many containers as i want until i run out of processing power and ram on my machine, so this is virtual machine on my mac again and i have docker image on the machine. now i can run that environment anywhere.

If a machice has docker on it my container is going to run and it's going to work so then you push that docker image up to say docker hub or quad io which are kind of like the github of docker images and there's a bunch out there you can have your own private 

coreos/mesos

if you start running out of overall cluster memory or overall cluster computing you just add more nodes so let's say okay i'm going to add 10 more computers to this clusters and now I can run 30 more containers 

Step 1:
We are going to spin up a docker server and then we are going to run a web application on it so first off on my digitalocean let's go ahead and create a droplet
