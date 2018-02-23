# Sample build

```powershell
$ErrorActionPreference = 'Stop'

## need to sort out certs and app insights key
Get-Module AzureRM

$envName = "test9"
$SqlServerPassword = "#KyboshJunkMonkey33"
$appDbPwd = "ShazbortNurgleBottomly66!"
$workerUserPassword = "FishDogRunsQuietlyOnIce"
$workerClientPassword = "MotorHomePhoneJumper"
$coreConnection = @{Type="SQLAzure"; Value ="Server=172.18.2.4;Initial Catalog=xxx;User ID=xxx;Password=xxx;"}
$apiEnvironment = "production"
$standardCert = "*.cashfaccloud.co.uk,cashfaccloud.co.uk"
$certid = "F0A7437CB4FF8DA87CCAB81F7FA4C2908BFE56C2"
$certPassword = "!Aerobat2"
$certFile = "D:\SourceCode\CashGrid\Azure\cashfacCloud.pfx"

$appInsightsKey = "bb47fdba-47f0-4edf-bdcd-dbc923d3a453"

$location = "northeurope"

#our ip
$StartIP = "87.242.141.206"
$EndIP = "87.242.141.206"

#environment
$resourceGroup = "w2p-{0}" -f $envName

$planName = "w2p-{0}" -f $envName

$webApi = "w2papi{0}" -f $envName
$identityServer = "w2pis{0}" -f $envName
$demoUI = "w2pui{0}" -f $envName

$webApiBaseUrl = "https://{0}.azurewebsites.net" -f $webApi
$identityServerBaseUrl = "https://{0}.azurewebsites.net" -f $identityServer
$demoUIBaseUrl = "https://{0}.azurewebsites.net" -f $demoUI

$storage = "w2p{0}" -f $envName

$sqlServerName = "w2p-{0}" -f $envName

$isSqlDb = "w2puser{0}"  -f $envName

$apiSqlDb = "w2pdata{0}00"  -f $envName

$appDbUser = "W2P"

# =================== functions =====================================================
# upload cert
function New-Cert{
    Param( [string] $certName, [string] $certFilename, [string] $certPfxPassword)

    $pfx = New-AzureRmApplicationGatewaySslCertificate -Name $certName `
            -CertificateFile $certFilename `
            -Password $certPfxPassword 

    $PropertiesObject = @{
        pfxBlob = $pfx.Data
        password = $pfx.Password 
    }

    New-AzureRmResource -Name $certName -Location $location `
                        -PropertyObject $PropertiesObject `
                        -ResourceGroupName $resourceGroup `
                        -ResourceType Microsoft.Web/certificates `
                        -ApiVersion 2015-08-01 -Force

}


# create sql database
function New-SqlServer {
    Param( [string] $serverName)

    $secpasswd = ConvertTo-SecureString $SqlServerPassword -AsPlainText -Force
    $dbCreds = New-Object System.Management.Automation.PSCredential ("u0000", $secpasswd)

    New-AzureRMSQLServer -ServerName $serverName -Location $location -SqlAdministratorCredentials $dbCreds -ResourceGroupName $resourceGroup
    New-AzureRmSqlServerFirewallRule -FirewallRuleName "AllowYourIp" -StartIpAddress $StartIP -EndIPAddress $EndIP -ServerName $serverName -ResourceGroupName $resourceGroup
    New-AzureRmSqlServerFirewallRule -AllowAllAzureIPs -ServerName $serverName -ResourceGroupName $resourceGroup
}

# create database
function New-Database{
    Param( [string] $serverName, [string] $dbName)

    New-AzureRMSQLDatabase -ServerName $serverName -DatabaseName $dbName -ResourceGroupName $resourceGroup
}

#create connection string
function Get-DbConnectionString{
    Param( [string] $serverName, [string] $dbName)

    return @{ 
        Type="SQLAzure"; 
        Value ="Server=tcp:$serverName.database.windows.net;Database=$dbName;User ID=$appDbUser;Password=$appDbPwd;Trusted_Connection=False;Encrypt=True;" 
        }
}

#api settings
function Get-ApiFullSettings{
    Param( [string] $storageConnection)

    return @{
        "FileStoreConfig:UploadFolderName" = "uploads";
        "SiteConfig:AuthServer" = $identityServerBaseUrl;
        "SiteConfig:SiteBaseAddress" = $webApiBaseUrl;
        "SiteConfig:UploadFolderName" = "uploads";
        "SiteConfig:Scope" = "w2p";
        "BlobStoreConfig:Container" = "uploads";
        "BlobStoreConfig:ConnectionString" = $storageConnection;
        "SiteConfig:TokenAddress" = $identityServerBaseUrl + "/connect/authorize";
        "QueueConfig:QueueName" = "coreinput00";
        "QueueConfig:ConnectionString" = $storageConnection;
        "CalcQueueConfig:QueueName" = "calcin00"
        "CalcQueueConfig:ConnectionString" = $storageConnection;
        "ASPNETCORE_ENVIRONMENT" = $apiEnvironment;

        "UserIdentityRegistrationConfigKey:TokenURL" = $identityServerBaseUrl + "/connect/token";
        "UserIdentityRegistrationConfigKey:ClientId" = "W2PINTERNAL";
        "UserIdentityRegistrationConfigKey:Username" = "bob@contoso.com";
        "UserIdentityRegistrationConfigKey:UserPassword" = $workerUserPassword;
        "UserIdentityRegistrationConfigKey:ClientPassword" = $workerClientPassword;
        "UserIdentityRegistrationConfigKey:BaseURL" = $identityServerBaseUrl + "/";
        "CoreQueueConfigConfig:ConnectionString" = $storageConnection;
        "CoreQueueConfigConfig:QueueName" = "coreinput00";
        "GridQueueConfig:ConnectionString" = $storageConnection;
        "GridQueueConfig:QueueName" = "gridinput00";
        "DdcQueueConfig:ConnectionString" = $storageConnection;
        "DdcQueueConfig:QueueName" = "calcin00";
        "ApplicationInsights:InstrumentationKey" = $appInsightsKey;
    }
}

#is settings
function Get-IsFullSettings{

    return @{
        "SiteConfig:DemoAdminBaseAddress" = $demoUIBaseUrl;
        "SiteConfig:SwaggerApiBaseAddress" = $webApiBaseUrl;
        "SiteConfig:SiteBaseAddress" = $identityServerBaseUrl;
        "ASPNETCORE_ENVIRONMENT" = "production";
        "WEBSITE_LOAD_CERTIFICATES" = $certid
    }

}

#setup site
function Set-SiteSettings{
    Param( [string] $siteName, [hashtable] $extraSiteSettings, [hashtable] $connectionStrings)

    $site = Get-AzureRmWebApp -resourcegroupname $resourceGroup -name $siteName
    $siteSettings = $site.SiteConfig.AppSettings 

    $newSettings = @{}
    ForEach ($kvp in $siteSettings) {
        $newSettings[$kvp.Name] = $kvp.Value
    }

    ForEach ($kvp2 in $extraSiteSettings.Keys) {
        $newSettings[$kvp2] = $extraSiteSettings[$kvp2]
    }
    
    Set-AzureRMWebApp -ResourceGroupName $resourceGroup -Name $siteName -Use32BitWorkerProcess 1 -AppSettings $newSettings -ConnectionStrings $connectionStrings
}

# Basic site creation
function New-Site {
    Param( [string] $siteName, [hashtable] $extraSiteSettings, [hashtable] $connectionStrings)

    #create api site
    New-AzureRmWebApp -Name $siteName -Location $location -AppServicePlan $planName -ResourceGroupName $resourceGroup 

    Set-SiteSettings -siteName $siteName -extraSiteSettings $extraSiteSettings -connectionStrings $connectionStrings

    # Seem to need to do these as two separate calls to Set-AzureRmResource and cant put ClientAffinityEnabled in $WebAppPropertiesObject ...
    $webAppResource = Get-AzureRmResource -ResourceType 'microsoft.web/sites' -ResourceGroupName $resourceGroup -ResourceName $siteName
    $webAppResource.Properties.ClientAffinityEnabled = $false
    $webAppResource | Set-AzureRmResource -Force
    $WebAppPropertiesObject = @{"siteConfig" = @{"AlwaysOn" = $true}}
    $webAppResource | Set-AzureRmResource -PropertyObject $WebAppPropertiesObject -Force

    # Add deplyment slot
    New-AzureRmWebAppSlot -Name $siteName -ResourceGroupName $resourceGroup -Slot staging
    # Seem to need to fix up ARR Affinity - it isn't propogated in slot creation. AlwaysOn IS
    $webAppSlotResource = Get-AzureRmResource -ResourceType 'microsoft.web/sites/slots' -ResourceGroupName $resourceGroup -ResourceName "$siteName/staging"
    $webAppSlotResource.Properties.ClientAffinityEnabled = $false
    $webAppSlotResource | Set-AzureRmResource -Force
}

function Get-StorageConnectionString{
    Param( [string] $key)
    return "DefaultEndpointsProtocol=https;AccountName={0};AccountKey={1};EndpointSuffix=core.windows.net" -f $storage, $key
}

#============= Build Environment ==================================

#Login
Login-AzureRmAccount

Write-Host "Creating resource group $resourceGroup ..."
New-AzureRmResourceGroup -Name $resourceGroup -Location $location

Write-Host "Uploading certificate $certFile ..."
New-Cert -certName $standardCert -certFilename $certFile -certPfxPassword $certPassword

Write-Host "Creating storage $storage ..."
New-AzureRMStorageAccount -Name $storage -ResourceGroupName $resourceGroup -Location $location -SkuName Standard_LRS
$StorageKey=(Get-AzureRMStorageAccountKey -ResourceGroupName $resourceGroup -Name $storage).Value[0]

Write-Host "Creating database server $sqlServerName ..."
New-SqlServer -serverName $sqlServerName

Write-Host "Creating login database $isSqlDb ..."
New-Database -serverName $sqlServerName -dbName $isSqlDb 
$isConnection = Get-DbConnectionString -serverName $sqlServerName -dbName $isSqlDb

Write-Host "Creating UserData database $apiSqlDb ..."
New-Database -serverName $sqlServerName -dbName $apiSqlDb
$apiConnection = Get-DbConnectionString -serverName $sqlServerName -dbName $apiSqlDb

Write-Host "Creating an App Service plan $planName ..."
New-AzureRmAppServicePlan -Name $planName -Location $location -ResourceGroupName $resourceGroup -Tier Standard -WorkerSize Small

Write-Host "Creating api site $webApi ..."
$storageConnectionString = Get-StorageConnectionString -key $StorageKey
$settings = Get-ApiFullSettings -storageConnection $storageConnectionString
$connections = @{"Cashfac.Offline" = $apiConnection; "Cashfac.Core" = $coreConnection; "Cashfac.AkkaDb" = $apiConnection}
New-Site -siteName $webApi -extraSiteSettings $settings -connectionStrings $connections

Write-Host "Creating identity server site $identityServer ..."
$settings = Get-IsFullSettings
$connections = @{"Cashfac.IS" = $isConnection;}
New-Site -siteName $identityServer -extraSiteSettings $settings -connectionStrings $connections

```