Ok getting the free Microsoft IDE to run is not the easiest task, if you
donÃ‚Â´t know what your doing. If you do though its easy easy :D . First
of all your going to need quite a bit of free Hard drive memory, about 2
gigabytes. Roughly one Gigabyte needs to be free on your windows drive
(usually C:).

What I say after this can basically be found on the microsoft page
[here](http://msdn.microsoft.com/vstudio/express/visualc/usingpsdk/)
with links included, so you might as well go there, and just check here
if your having problems. You first need to install the "Visual Studio
C++ 2005 Express edition" . Long name ey? Anyway there are two ways to
install:

1.  The [online
    installation](http://go.microsoft.com/fwlink/?LinkId=51410&clcid=0x409),
    where you download a small installer, which then downloads the files
    as you install. I advise against this, as it was always moaning
    about not having this or that windows update. I do run on a Windows
    2000 Machine though, so maybe its no problem with XP.
2.  Anyway the other (in my opinion: better) way is to download the
    [Image file](http://go.microsoft.com/fwlink/?linkid=54766) (.img),
    extract this with an image reader (you can get one free, just google
    for it). Than all you need to do is run setup/install, and presto \!
    You donÃ‚Â´t need to install the frills by the way (the Visual
    Studio Library or the SQL something).

Okay, that was step one. Now you need to install the "Windows Platform
SDK (Software Developer Kit)". Again there are two ways of installation,
same as before. This time though IÃ‚Â´d advise using the [online
installer](http://www.microsoft.com/downloads/info.aspx?na=46&p=3&SrcDisplayLang=en&SrcCategoryId=&SrcFamilyId=A55B6B43-E24F-4EA3-A93E-40C0EC4F68E5&u=http%3a%2f%2fdownload.microsoft.com%2fdownload%2fa%2f5%2ff%2fa5f0d781-e201-4ab6-8c6a-9bb4efed1e1a%2fPSDK-x86.exe&oRef=http%3a%2f%2fmsdn.microsoft.com%2fvstudio%2fexpress%2fvisualc%2fusingpsdk%2f),
as the [Image
file](http://www.microsoft.com/downloads/details.aspx?familyid=D8EECD75-1FC4-49E5-BC66-9DA2B03D9B92&displaylang=en)
was broken (for me anyway).

OK if youÃ‚Â´ve got that done, your almost ready. Next you need to
follow the [instructions on the Windows
page](http://msdn.microsoft.com/vstudio/express/visualc/usingpsdk/),
manually changing some of the VS C++ 2005 Settings.

After that you need to install the vclibs package and (if you want to
compile the source, and not only AIÃ‚Â´s) the directx SDK. Also, the VC8
Project file isn't updated as much as the source code changes, so you
might have to look through the SVN log and manually tell it about files
added since the last update.