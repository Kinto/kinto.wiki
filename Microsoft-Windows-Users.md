## Prerequisites
To run Kinto application on MS-Windows properly you need to install [python compiler](https://www.python.org/downloads/windows/) and the
[Visual C++ Build tools](https://wiki.python.org/moin/WindowsCompilers). Amongst compilers such as [MSBuild](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16), [MSYS](http://www.mingw.org/wiki/MSYS), [MinGW](http://www.mingw.org/wiki/HOWTO_Install_the_MinGW_GCC_Compiler_Suite), [Cygwin](https://cygwin.com/install.html), etc., in which prepare native tools to install and run the application depends on your taste you can choose one. I, personally, prefer [Microsoft Build Tools](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16) accompany with Powershell and [Scoop]() to have the best experience in the MS-Windows environment. Following instruction helps you to install required and optional prerequisites to do so.

### [Required]
* You can access to [Microsoft Build Tools](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16) and follow its instruction to install one possible python compiler.
* Since *libffi* is needed to run *kinto* project properly, you should have made it once you've installed Build Tools **14.0+** by applying following lines in x86/x64 **Native Tool Command Prompt**

```shell
git clone git://github.com/libffi/libffi.git
```

Navigate to *libffi* folder and from there run the following line

```powershell
path/to/configure CC=path/to/msvcc.sh CXX=path/to/msvcc.sh LD=link CPP="cl -nologo -EP"
```

<ins>If you're on x64 arch machine you should have set</ins>

> CC="path/to/msvcc.sh -m64" and CXX="path/to/msvcc.sh -m64"

and run the above command instead. [libffi homepage](https://github.com/libffi/libffi) has more information if it's needed. Also, it's noticeable that if you haven't installed *git* yet, you can easily install it via command line thanks to *scoop* as following

```shell
scoop install git-with-openssh
```

### [Optional]
Command-line tool [scoop](https://scoop.sh) is an optional and useful tool to install and manage application via a command line (almost like brew in *Mac*). To take advantage of it you need to change the execution policy to either of `Unrestricted`, `RemoteSigned`, or `Bypass` due to run scrips via *Powershell* by executing following lines

```powershell
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
iwr -useb get.scoop.sh | iex
```

Yet, if you've not installed `scoop`, you can skip the first line and install those requirements manually unless you might wanna execute all lines <del>you might ignore installed ones</del>.

```shell
scoop install openssl pkg-config python
pip install virtualenv
```