#### Message
This template supports ASP.NET Core version 2. The project references an unsupported version.

#### Explanation
The Item Template always adds a reference to NuGet package AfominDotCom.AspNetCore.AngularCLI to the project.
That NuGet package demands ASP.NET Core version 2.0. If you proceed with the installation, the NuGet package installation will fail and leave the project in a wrong state. You will need to remove the NuGet package reference manually in that case.

As an option, you may consider to upgrade your project. 

Proceed with the installation only if you know what you are doing. 


