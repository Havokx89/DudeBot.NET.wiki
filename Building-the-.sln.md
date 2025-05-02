# Building DudeBot.NET

## Before Building
* Ensure you have [.NET 9.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) installed.
* This need to be the Build App; Runtime is not sufficient.
## Building Instructions
* Install an IDE. This example uses [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/).
* Select ``Git > Clone Repository`` and provide the URL ``https://github.com/Havokx89/DudeBot.NET.git``.    
![](https://user-images.githubusercontent.com/30205550/225780794-1c973c99-c27d-4279-b7d8-ef4ebacba3d9.png)    
* In the top menu bar, select "SysBot.Pokemon.WinForms" as the Startup project. You can choose either "Debug" or "Release".    
![](https://private-user-images.githubusercontent.com/30205550/325022842-a6080615-6652-429e-980a-736033a75bfd.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDYyMDY0NDQsIm5iZiI6MTc0NjIwNjE0NCwicGF0aCI6Ii8zMDIwNTU1MC8zMjUwMjI4NDItYTYwODA2MTUtNjY1Mi00MjllLTk4MGEtNzM2MDMzYTc1YmZkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTAyVDE3MTU0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE2MTE5YTQ0YmVmZTVlY2E4ZTQwMDc0MjE1YmQ2NzA0MWRmM2VlMGY0MjRkNWVmOTE1NmU3NDllYTgyNWYzMjMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.WduZnKBSbU9EgypBYOzQNDbg9cxnR9A64zAosV_0wyc)   
* If there have been new changes since you cloned the repository, you can get them by selecting Git > Pull. This assumes you haven't made any changes.   
![](https://user-images.githubusercontent.com/30205550/226114974-f8c44636-c957-414a-a12f-3da528d1c828.png)    
* Open the solution under Solution Explorer. Right-click on the solution and select "Rebuild Solution", or use ``Build > Rebuild Solution`` from the top menu.    
![](https://user-images.githubusercontent.com/30205550/225781029-6bc76ed3-ea89-48b4-8f08-4b66ae8cbeb6.png) ![](https://user-images.githubusercontent.com/30205550/225823398-da3f8ca8-6308-48f7-a207-1840748f9827.png)     
# Building as a Single File
Optionally, you can build locally as a single file. This will not allow you to add extra DLLs in the same folder. 
This will require 4 DLLs to be placed in the solution's folders:
* ``DudeBot.NET\SysBot.Pokemon\deps`` needs: ``PKHeX.Core.dll`` & ``PKHeX.Core.Automod.dll``
* ``DudeBot.Net\SysBot.Pokemon.WinForms\deps`` needs: ``PKHeX.Drawing.dll`` & ``PKHeX.Drawing.PokeSprite.dll``    

* Right click on "SysBot.Pokemon.Winforms" in the Solution Explorer and select "Publish."    
![](https://user-images.githubusercontent.com/30205550/226063171-04b0d7c2-c5e6-4161-ab86-616cfb62d4ad.png)
* Click on "Show All Settings" and ensure that your configuration uses an x64 profile (Release or Debug are both fine). Select a target location, and check "Produce Single File". Your settings should look like this.
![](https://private-user-images.githubusercontent.com/30205550/422151603-bd55a0d6-36c5-4bc9-a35c-d570c23b49ec.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDYyMDY0NDQsIm5iZiI6MTc0NjIwNjE0NCwicGF0aCI6Ii8zMDIwNTU1MC80MjIxNTE2MDMtYmQ1NWEwZDYtMzZjNS00YmM5LWEzNWMtZDU3MGMyM2I0OWVjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MDIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTAyVDE3MTU0NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWEyNTk4MjE5NjFlZDExM2U5M2E0MDAyYzlhYjZmZThhYWE5NzM1NTA2MGFiYTNjN2JmNWM2MDVjODliYTc3MjQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.-sz6R7kEQydmHZLucrq-6_DIHOxUn0C0TFbrs8SQwPE)
* Save your settings and click "Publish". This should build to the folder you selected.

