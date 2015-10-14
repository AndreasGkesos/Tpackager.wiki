``Welcome to the Tpackager wiki!

Tpackager is a program that I made because I wanted to learn JavaFX better. 
Tpackager doesn't do anything very useful, it acts like an installer.
All it does is that it can take a jar file, that you made yourself and creates another jar file with a logo image inside and let you use that new jar and install your application.

Tpackager uses Java 8 and it is necessary to have jre and jdk 8.

In order Tpackaget to work, you need all .class files from [Tinstaller repo](https://github.com/AndreasGkesos/Tinstaller) to be inside Tpackagers jar.

I use this command to add the necessary files inside the jar I create with Tpackager.
``jar uf Tp.jar End.class InstallerMainWindow.class manifest.txt Save.class WelcomeLayoutI.class defaultfavicon.ico Tlogo.png information-icon.png``

If you don't do that it won't work as it should.