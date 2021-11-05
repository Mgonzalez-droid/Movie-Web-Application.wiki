Oracle instant client is necessary to connect to backend and front end of the web application, I was able to successfully install on my Mac and Matthew was able to Install on linux. We had a pretty similar process but Windows will differ, but I am hoping this will help.

# Mac/Linux install
1. go to this link to download the basic package and any extra features you may want (only basic is needed but I downloaded SQL* Plus Package as well)

2. unzip the files and you will get a folder named instantclient_19_8_2 (if you installed any additional package with this install merge them into one instantclient_19_8_2 folder)

3. Once that is complete I moved a copy of the folder to my user home directory (~), I left the original in my downloads folder as well

4. Create a new directory called lib in the home directory (mkdir ~/lib/)

5. Make a symbolic link inside of the new lib directory as so:

'ln -s ~/instantclient_18_1/libclntsh.dylib ~/lib/'

6. Once you complete this create an alias like so:

'export PATH=~/instantclient_18_1:$PATH'

7. Now you can either restart to update the changes to the bashrc file (linux) or just run this command:

'source ~/.bashrc'

8. You should now be able to connect to the connect to the oracle client.

# Windows
TBD

