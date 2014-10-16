#Instructions for Setting Up a Server for PatentsView API

1. Download the code
  1. Use your favorite tool to get the code from Github: https://github.com/CSSIP-AIR/PatentsView-API and put it at `c:\PatentsView-API`.
1. Using the Windows Server Manager, add the Web Server (IIS) role.
  1. While going through that wizard, be sure to include:
    1. .NET 3.5 Framework.
    1. HTTP Activation - which is under the .NET 4.5 group. Clicking that will confirm to add a slew of other features.
    1. If you get a warning on the confirmation screen that you need to specify a different source for missing files, specify the source: `C:\Windows\WinSxS`.
1. Install PHP via the Web Platform Installer
  1. http://www.microsoft.com/web/gallery/install.aspx?appid=PHP53 and click the "Install Now" button.
  1. Run the `php53.exe` file that was downloaded.
  1. On the "Prerequisites" page, deselect the drivers for SQL Server.
  1. Click install.
  1. It will probably say that it failed to install "PHP Manager for IIS", so we will install it manually.
1. Install PHP Manager
  1. Go to: http://phpmanager.codeplex.com/releases/view/69115
  1. Download "PHP Manager 1.2 for IIS 7 - x64"
  1. Run the download
1. Configure IIS
  1. Run the PHP Manager
    1. It will say the it has some recommendations. Accept those, which are to set index.php as a default doc and to monitor changes to the php.ini file.
  1. Added IIS_IUSRS permission to c:\PatentsView-API (read&exec, list, read)
  1. Created a new site called querymodule_v0 with a a path to c:\PatentsView-Api\querymodule\public_html
1. Add a Windows firewall rule if you defined the site to use anything other than port 80.
  1. For example, add an inbound rule to allow TCP port 8080.