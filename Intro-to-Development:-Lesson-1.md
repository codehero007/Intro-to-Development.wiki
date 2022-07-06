Welcome to **Intro to Development: C#, JavaScript, HTML, CSS Bootcamp!**

## Table of Contents

1. [Prerequisites](#Prerequisites)
1. [Intro to C#](#Intro-to-C)
1. [Intro to HTML](#Intro-to-HTML)
1. [Intro to JavaScript](#Intro-to-JavaScript)
1. [Intro to CSS](#Intro-to-CSS)

## Prerequisites

**System requirements:**

1. Windows 10 operating system
1. 8.35 GB of storage available
1. Microsoft Edge (recommended) or Google Chrome browser
1. A good internet connection

**Download and install the following:**
 
1. [Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/community/) (or later version)
    * Make sure **ASP.NET and web development** option is selected during the installation process.
1. [SQL Server Management Studio (SSMS)](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)

> Note: Please make sure your computer meets the system requirements and have installed the software before continuing.

## Intro to C#

**Step 1: Create a web app**
1. Open visual studio. Create a new project, select **ASP.NET Core Web App** template, then click **Next**.
![devenv_7EDgF3mDfr](https://user-images.githubusercontent.com/107969471/175435372-40cc8077-53d0-4298-be8d-930a24c89fc2.png)
2. Add **DemoApp** as a project name, save to your desired location, then click **Next**.
![devenv_R9mswrQNak](https://user-images.githubusercontent.com/107969471/175437732-5fa4a4e4-7b2b-4de8-a2ef-3158822e34e5.png)
3. On **Additional Information**, select **.NET 6.0** as the framework, then click **Create**.
![devenv_j9N89QvClB](https://user-images.githubusercontent.com/107969471/175436251-ddb43df4-e103-4f10-bff0-16667eae9535.png)
> Note: If **.NET 6.0** is not available, you probably have an older version of Visual Studio and might not be able to complete the lab. Please make sure you install **Visual Studio Community 2022** (or a later version) before proceeding to the next steps.
4. Start your application by pressing run button, which starts **debug mode**, to make sure it builds and loads successfully.
![devenv_75dqmcPNjv](https://user-images.githubusercontent.com/107969471/175438168-76d69422-5bb2-4767-beb7-bba467e00d71.gif)
> Note: Starting the application for the first time will prompt you to trust the SSL certificate. Click yes on the next two screens. After that, a browser window will automatically pop up and you might have to **Continue to localhost (unsafe)**, since on **Step 3** we left **Configure for HTTPS** selected by default. _You're encouraged to read up on SSL, HTTPS, and localhost on your own time._
5. After the home page loads, press the **Stop Debugging** button.
![devenv_KCPhtWjwYU](https://user-images.githubusercontent.com/107969471/175440576-9847be75-6735-4c66-ab7b-745a5b933daf.png)

```csharp
var message = "This is a message";
```