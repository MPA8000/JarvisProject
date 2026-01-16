# PROJECT JASON
#### Video Demo:  <https://youtu.be/SEJe_tCbQw0>
#### Description:
## Project Jason is a project I made for CS50's course, especially for the final project of the course, he works in a similar fashion to a A.I.
## I always wanted to have something that worked like Jarvis, and I have always been fascinated with Artificial Inteligences, so I thought, why not make one for the final project of CS50? And with that I started to create JASON, a artificial inteligence to help me with my daily routine. So now with the complete scheme, I can finally describe everything about it!
## I made 3 files for this Project, they were made in python seeing that is my most familiar programming language. The main.py file is the main file of my JASON, where he makes most of his verifications and where all of his function are executed, with many imports for him to work. One of the first things that I made was import and configure the text to speech of JASON, because what's a virtual assistant without some voice, right?
## There are multiples functions on the file, for example: Speak, take_command, greet_me, start_listening and pause_listening.

## speak: It's a function made to receive certain text and speak whatever that text says, helping me to save time, without needing to write the script for the speech everytime I need something to be said.

## take_command: It's a function that makes the program start listening, and after that if the phrase is recognized, it uses the information that was just said to execute the related command. take_command also it's the function that recognizes if the user said stop or exit, for JASON to stop executing.

## greet_me: It's the function that is called immediately after JASON's activation, that makes he greet the user with a different dialogue that depends on the time he's being executed. With changes like saying good afternoon instead of good morning.

## start_listening: It's the function called when JASON starts listening to the microphone of the user, that is only listened if the correct shortcut is pressed, making so he isn't activated at all times, which could be very annoying, and to stop him from listening you just need to press CTRL + ALT + P. And for him to listen is CTRL + ALT + K.

## pause_listening: It's the opposite of start_listening, making so JASON doesn't listen the user's microphone, stopping him from listening to unwanted commands, this function is only called when the user presses the shortcut CTRL + ALT + P

## Now the rest of the file is mainly build of if and elses that check for specific words on the user's phrases, and if certain condition or conditions is/are checked to be in the phrase, then JASON proceeds to execute certain command.
## For example if you say any phrase containing "open youtube" then Jason will ask you what youtube video you want to see, and after hearing your response he's gonna open the link for the first video that corresponds to your phrase. Or maybe if you say a phrase containing "open spotify", he will open spotify for you. Of course there are many more commands that you can give him, but these are the ones I began with, and one of the simpler commands I made.
## List of commands he understands:
## "open command prompt" , "open camera" , "open notepad" , "open discord" , "open spotify" , "ip address" , "open youtube" , "open google" , "wikipedia" , "give me news" , "show the news" , "news" , "weather" , "movie" , "calculate" , "what is" , "who is" , "which is".

## Now for the second file in Project Jason, it's the online.py, which is the file that I used to write the functions that were more related to API and such, not being a big part of the main execution, but being used on it. Such as the function to search on youtube, search on google, search on wikipedia, find the ip address of the user, get the news and tell the weather. These are mainly used on the main function, and I made them to make the reading of the main file more optimized and with less text.

## And the last file that my project has, it's the one called conv.py that is just a file that stores random phrases that JASON says between commands, being just some silly phrases to give more life to this so artificial inteligence, with phrases such as: "Alright, I'm on it sir", "Okay sir, I'm working on it", "Just a second sir", "One momento and it will be done, sir", "Coming right up sir".
## That which make him feel more lively, and a bit less of just a robot to help with my daily routine.

## That about concludes all the things I had to say about my project, I hope it will be useful to you as it is for me! And I hope you like it as much as me!
## Now then, wherever you are right now, have a good day, a good morning, a good evening, a good afternoon, and a good night.