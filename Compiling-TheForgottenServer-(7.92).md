# Setting up Environment for Compiling TheForgottenServer

## 1. Download required packages and software:

- [Visual Studio 2015](https://visualstudio.microsoft.com/vs/older-downloads/) -> MSVC 2015 (compiler)
- [TFS SDK 3.2](https://www.mediafire.com/file/vigvoxgwlwlvpnq/tryller_ipchager_v1.2.rar/file) -> SDKs 3.2 (libs)
- [Boost MSVC x86](https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-14.0-32.exe/download) or [Boost MSVC x64](https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-14.0-64.exe/download) -> (32-bit, 64-bit)


## 2. Install the Programs:

Start with installing either Boost 32-bit or 64-bit.

![Boost Installation](images/01.png)

## 3. Extract the tfs-sdk-3.2 file.

![Extract SDK](explorer_2016-08-25_22-21-24.png)

## 4. Open the source folder and then the vc14 folder. Open theforgottenserver.

![Open Project](explorer_2016-08-25_21-51-38.png)

## 5. With Visual Studio 2015 open, do the following:

Right-click on the project theforgottenserver and then click on properties.

![Open Project Properties](devenv_2016-08-25_21-54-13.png)

## 6. In the properties, go to Configuration Manager.

![Configuration Manager](devenv_2016-08-25_21-57-08.png)

## 7. In Configuration Manager, go to C/C++ -> General, and do the following:

![C/C++ Configuration](devenv_2016-08-25_22-01-05.png)

## 8. Still in Configuration Manager, go to Linker -> General, and do the following:

![Linker Configuration](devenv_2016-08-25_22-05-12.png)

Click Ok, Apply, and then Ok. Wait for the Ready message.

## 9. Go to Build -> Build Solution or press F7.

![Build Solution](image_path_to_be_added.png)
