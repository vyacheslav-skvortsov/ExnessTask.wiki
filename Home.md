# Сборка для WebApi
1.	Сбор изменений из VCS
_git clone https://github.com/vyacheslav-skvortsov/ExnessTask %WorkingDir% _
2.	Восстановление nuget пакетов
_nuget install %WorkingDir%\packages.config_
3.	Сборка солюшена
_msbuild.exe %WorkingDir%\ExnessTask.sln /t:Build /p:Configuration=Release_
4.	Развертывание WebApi
_msdeploy.exe -source:package='%WorkingDir%\ExnessTask.csproj.zip' -dest:auto,computerName="%DeployServiceUrl%",userName="%UserName%",password="%Password%",authtype="basic",includeAcls="False" -verb:sync -setParamFile:"%WorkingDir%\ExnessTask.csproj.SetParameters.xml" -AllowUntrusted -setParam:"IIS Web Application Name"="%system.SiteName%" –verbose_

# Запуск тестов
В Dependencies указан билд «Сборка для WebApi». Для того, чтобы сначала собралось и развернулось WebApi
1.	Сбор изменений из VCS
_git clone https://github.com/vyacheslav-skvortsov/ExnessTask %WorkingDir% _
2.	Восстановление nuget пакетов
_nuget install %WorkingDir%\packages.config_
3.	Сборка солюшена
_msbuild.exe %WorkingDir%\ExnessTask.sln /t:Build /p:Configuration=Release_
4.	Запуск тестов
_%WorkingDir%\packages\NUnit.ConsoleRunner.3.6.1\tools\nunit3-console.exe %WorkingDir%\ExnessTask.Tests\bin\Debug\ExnessTask.Tests.dl /labels=all_
_Не знаю, как в TFS, но в Teamcity отчет по тестам построится автоматически, потому что у Nunit есть встроенный EventListener для Teamcity._

PS. Описал очень условно, но все основные шаги присутствуют. 
