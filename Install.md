# Table of Content

[Requirements](#Requirements)

[Webserver](#how-to-install-webserver-on-windows)

[CMS](#how-to-install-the-cms)

# Requirements

[PHP 7.3^](https://www.php.net)

| PHP Extension | Apache2 Modules |
| :----------- | :---------- |
| Soap | Rewrite |
| Curl | Headers |
| BCMath |
| Ctype |
| Fileinfo |
| JSON |
| Mbstring |
| OpenSSL |
| PDO |
| Tokenizer |
| XML |
| GMP |

# How to install webserver on windows

For a detailed tutorial how to install Apache and PHP check out this video: [YouTube](https://www.youtube.com/watch?v=kuMTZowwjus).

### For this part we will use XAMPP for easy usage.

1. Download the latest XAMPP version [here](https://www.apachefriends.org/index.html)
2. Follow the installation
3. Open XAMPP control panel as admin


![image](https://user-images.githubusercontent.com/23101343/167481481-7135fac2-ffd0-46ad-80df-5948844da67a.png)


4. Click on Apache config and select httpd.conf
5. Search for DocumentRoot and <Directory> around line 252.
6. add /public behind /htdocs in both lines
7. Enable Rewrite and Headers module by removing the # infront

![image](https://user-images.githubusercontent.com/23101343/167482788-022177b0-c876-48cd-9760-da1e3d7a5f77.png)

8. Go back to the control panel, click config again and select php.ini
9. Search for "extension={extension name}" and enable all extensions from the list [above](#Requirements) (if an extension does not exists its enabled by default.)
10. Start the apache and the mysql server

# How to install the CMS

1. Download the latest release [here](https://github.com/World-of-Warriors/WarriorCMS/releases/latest)
2. Unzip all files into your webservers htdocs folder
3. Rename the .env.example file to .env
4. Launch your application
5. Navigate through the installer