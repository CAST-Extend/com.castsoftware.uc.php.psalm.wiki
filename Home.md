Welcome to the com.castsoftware.uc.php.psalm wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license

* [Introduction](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#introduction)
* [Pre-requisite](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#pre-requisite)
* [AIP Console compatibility](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#aip-console-compatibility)
* [Supported DBMS servers](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#supported-dbms-servers)
* [Download, installation and configuration instructions](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#download-installation-and-configuration-instructions)
* [Operation instructions](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#operation-instructions)
* [What results can you expect?](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#what-results-can-you-expect)
* [Known issues](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#known-issues)
* [Release Notes](https://github.com/CAST-Extend/com.castsoftware.uc.php.psalm/wiki#release-notes)

# Introduction
CAST Integration Psalm Quality rules is an extension which leverage Psalm capability into CAST Dashboard.

In what situation should you install this extension?
This extension can be used when PHP application need Psalm rules which are listed to be scanned with below mentioned pre-requisite.

# Pre-requisite
On analysis machine PHP >= 7.1, Composer and Psalm to be installed. Instruction followed for each.

[PHP 7.1](https://windows.php.net/downloads/releases/archives/) OR 
[Direct PHP >= 7.1 above Download link](https://windows.php.net/downloads/releases/archives/php-7.4.11-nts-Win32-vc15-x64.zip)
In System environment variables -> Add the PHP path

[Download & Install Composer](https://getcomposer.org/)

[Psalm Installation](https://psalm.dev/docs/running_psalm/installation/)


Once installation is completed, in command prompt execute the below commands on where you have the source code.
For example you have the source code in C:\Source\Thangadurai\ **Php_Source**> then, your command will be

Below 2 commands are one time activity
* C:\Source\Thangadurai\ **Php_Source**> composer require --dev vimeo/psalm
* C:\Source\Thangadurai\ **Php_Source**> vendor\bin\psalm --init

Below command to create "cast_psalm_output.json" file for CAST, it is very much needed.
* C:\Source\Thangadurai\ **Php_Source**> vendor\bin\psalm --report="cast_psalm_output.json"

The last command will generate "**cast_psalm_output.json**" file. This is the key file for our CAST extension.

## AIP Console compatibility
This extension has been tested with AIP Console 1.14.x and above, and AIP 8.3.6 and above.


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):
 
| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. 
Create Analysis unit. As per operation instructions.

# Operation instructions

**Create Analysis Unit through AIP Console**

![image](https://user-images.githubusercontent.com/17064023/106764916-47a6ba00-665e-11eb-8db4-2643b47dd2a9.png)



**Create Analysis Unit with CAST-MS**

![image](https://user-images.githubusercontent.com/17064023/106754952-94d15e80-6653-11eb-933b-e77202f26486.png)



# What results can you expect?
![image](https://user-images.githubusercontent.com/17064023/105037811-906a4a80-5a84-11eb-9b9e-6d2b06f8b175.png)

# Known issues
None

# Release Notes
**Versions**

1.0.0 - Initial version

