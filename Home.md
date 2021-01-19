Welcome to the com.castsoftware.uc.php.psalm wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license


# Introduction
CAST Integration Psalm Quality rules is an extension which leverage Psalm capability into CAST Dashboard.

# Pre-requisite

[PHP 7.1](https://windows.php.net/downloads/releases/archives/)

[Composer](https://getcomposer.org/)

[Psalm Installation](https://psalm.dev/docs/running_psalm/installation/)



composer require --dev vimeo/psalm

vendor\bin\psalm --init

vendor\bin\psalm --report="cast_psalm_output.json"
