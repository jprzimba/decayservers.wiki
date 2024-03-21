# Setting up Environment for Compiling TheForgottenServer

## 1. Download required packages and software:

- [Visual Studio](https://visualstudio.microsoft.com/downloads/) -> MSVC(compiler)
- [TFS SDK 3.2](https://www.mediafire.com/file/vigvoxgwlwlvpnq/tryller_ipchager_v1.2.rar/file) -> SDKs 3.2 (libs)
- [Boost MSVC x86](https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-14.0-32.exe/download) or [Boost MSVC x64](https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-14.0-64.exe/download) -> (32-bit, 64-bit)


## 2. Install the Programs:

Start with installing either Boost 32-bit or 64-bit.

![Boost Installation](https://github.com/jprzimba/otserv/blob/master/images/01.png?raw=true)

## 3. Extract the tfs-sdk-3.2 file.

![Extract SDK](https://github.com/jprzimba/otserv/blob/master/images/02.png?raw=true)

## 4. Open the source folder and then the vc14 folder. Open theforgottenserver.

![Open Project](https://github.com/jprzimba/otserv/blob/master/images/03.png?raw=true)

## 5. With Visual Studio 2015 open, do the following:

Right-click on the project theforgottenserver and then click on properties.

![Open Project Properties](https://github.com/jprzimba/otserv/blob/master/images/04.png?raw=true)

## 6. In the properties, go to Configuration Manager.

![Configuration Manager](https://github.com/jprzimba/otserv/blob/master/images/05.png?raw=true)

## 7. In Configuration Manager, go to C/C++ -> General, and do the following:

![C/C++ Configuration](https://github.com/jprzimba/otserv/blob/master/images/06.png?raw=true)

## 8. Still in Configuration Manager, go to Linker -> General, and do the following:

![Linker Configuration](https://github.com/jprzimba/otserv/blob/master/images/07.png?raw=true)

Click Ok, Apply, and then Ok. Wait for the Ready message.

## 9. Go to Build -> Build Solution or press F7.

![Build Solution](https://github.com/jprzimba/otserv/blob/master/images/08.png?raw=true)
