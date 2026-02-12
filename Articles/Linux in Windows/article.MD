# Prerequisites
---

1. A Windows 10 or 11 machine with administrative access.
2. Internet Connection.
3. Basic understanding of command line interfaces and language.
4. Basic understanding of Linux as a standalone OS from Windows. 

## Introduction


---

I’m currently working through course materials and labs for an upcoming Azure certification exam. Many of these labs require the integration of various software and tools that run best with or are dependent on Linux packages. In fact, the Azure Command Line (Azure CLI) is built with Linux in mind!

It’s important that IT pros stay versed in the various enterprise operating systems and toolsets available at and for the enterprise environment, which is why I’ll be putting together a step-by-step guide for you to get a Linux environment up and running on top of your Windows machine without the need for a separate piece of hardware. 

## Getting Started: Installing Windows subsystem for Linux (WSL)

Windows Subsystem for Linux is a powerful tool that installs, configures, and runs a Linux distribution (Distro) without the need for a separate boot method or virtual machine.

**Use the following steps to install WSL:**

### Install via CLI or PowerShell

**Step 1:** On your Windows device, press the Windows key and search “PowerShell”. 

Right-click the PowerShell ISE application and click “run as administrator”. 

![image.png](Images/ex-1.png)
**Step 2:**  Once the command line opens, enter the following text and press “enter”: 

```powershell
wsl --install
```

**Step 3** The command will run and after a few moments of package installation, follow the prompts to create a Linux user and password. 

![image.png](Images/ex-1.png)
**Step 4**: Once installation is complete, you can close out of the command line. WSL is successfully installed on your Windows computer!

**Step 5:** Any time you wish to work in Linux, press the Windows key and type “WSL”. You can select and launch the application like any normal software package. 

![image.png](Images/ex-1.png)
## Conclusion & Next Steps

This was a short guide on how to quickly get the Windows Subsystem for Linux installed on your Windows device for studying and lab practice. 

In future articles, I’ll show you how to download a Linux distro online, install a virtualization software, and run Linux from a virtual machine.

I’ll also be sure to write about basic Linux OS principals and command line basics for easy file manipulation and navigation. 

I hope this guide was easy to understand. If you’d like to dive deeper, feel free to check any of the listed resources below. They’ll fill in any gaps I may have missed. 

Thank you and happy labbing!

## Resources

[Install WSL](https://www.bing.com/ck/a?!&&p=77b326efd628db82a77c90df94cbae313d3978e7bfa9b79a067dd2d91b1a2fdcJmltdHM9MTc3MDc2ODAwMA&ptn=3&ver=2&hsh=4&fclid=3c59f8e3-11f7-6603-265a-ee1f1071679b&psq=wsl&u=a1aHR0cHM6Ly9sZWFybi5taWNyb3NvZnQuY29tL2VuLXVzL3dpbmRvd3Mvd3NsL2luc3RhbGw)

Microsoft learn guide on installing WSL.

[Linux distribution](https://www.bing.com/ck/a?!&&p=825850ceb35cd5dc9634a18b57f436f1178ad467208cff79195335ed8610ee7cJmltdHM9MTc3MDc2ODAwMA&ptn=3&ver=2&hsh=4&fclid=3c59f8e3-11f7-6603-265a-ee1f1071679b&psq=what+is+a+linux+distro&u=a1aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvTGludXhfZGlzdHJpYnV0aW9u)

Understanding Linux Distributions.

[Command-line interface](https://en.wikipedia.org/wiki/Command-line_interface)

Understanding Command Line Interfaces (CLIs).