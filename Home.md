Welcome to the webappsdailycheck wiki!
##############################################################################
## Created by Ajeetesh Parasar 
## Date : 02 Jul 2020
## Email: Aparasar@cofcointernational.com 
##############################################################################


## The URI list to test
$URLListFile = "C:\Users\svc_biztalkuat\Desktop\list.txt" 
$URLList = Get-Content $URLListFile -ErrorAction SilentlyContinue

##$creds = Get-Credential
##$basicCreds = [pscredential]::new($Creds.'AParasar',$Creds.'Anjan20@1008')

$user = ""
$pass= ""
$secpasswd = ConvertTo-SecureString $pass -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential($user, $secpasswd)


  $Result = @()
  
  Foreach($Uri in $URLList) {
  $time = try{
  $request = $null
   ## Request the URI, and measure how long the response took.
  
  $result1 = Measure-Command { $request = Invoke-WebRequest -Uri $uri -Credential $credential}
  $result1.TotalMilliseconds
  } 
  catch
  {
   <# If the request generated an exception (i.e.: 500 server
   error or 404 not found), we can pull the status code from the
   Exception.Response property #>
   $request = $_.Exception.Response
   $time = -1
  }  
  $result += [PSCustomObject] @{
  Time = Get-Date;
  Uri = $uri;
  StatusCode = [int] $request.StatusCode;
  StatusDescription = $request.StatusDescription;
  ResponseLength = $request.RawContentLength;
  TimeTaken =  $time; 
  }

}
    #Prepare email body in HTML format
if($result -ne $null)
{
    $Outputreport = "<HTML><TITLE>Daily Applications Proving Report</TITLE><BODY background-color:peachpuff><font color =""#99000"" face=""Microsoft Tai le""><H2>COFCO Daily Applications Proving Report </H2></font><Table border=1 cellpadding=0 cellspacing=0><TR bgcolor=gray align=center><TD><B>Application URLs</B></TD><TD><B>StatusCode</B></TD> <TD><B>StatusDescription</B></TD><!--<TD><TD><B>ResponseLength</B></TD><TD><B>TimeTaken</B></TD</TR>-->"
    Foreach($Entry in $Result)
    {
        if ($Entry.StatusCode -eq "200") #-and (Entry.StatusCode -ne "0" ))
        {
            $Outputreport += "<TR bgcolor=lightgreen>"
        }
	elseif ($Entry.StatusCode -eq "401" )
	{
	    $Outputreport += "<TR bgcolor=darkmagenta>"
	}
        else
        {
            $Outputreport += "<TR bgcolor = red>"
        }
        $Outputreport += "<TD>$($Entry.uri)</TD><TD align=center>$($Entry.StatusCode)</TD><TD align=center>$($Entry.StatusDescription)</TD><!--<TD align=center>$($Entry.ResponseLength)</TD><TD align=center>$($Entry.timetaken)</TD></TR>-->"
    }
    $Outputreport += "</Table></BODY></HTML>"
}

$Outputreport | out-file C:\Scripts\Test.htm
Invoke-Expression C:\Scripts\Test.htm  

## Sending Notification mail in the morning##

$smtpServer = ""
$smtpFrom = ""
$smtpTo = ""
##$smtpcc =""
$messageSubject = "$(get-date): Daily Applications Proving"
 
$message = New-Object System.Net.Mail.MailMessage $smtpfrom, $smtpto
$message.Subject = $messageSubject
$message.IsBodyHTML = $true
 
$message.Body = $Outputreport
 
$smtp = New-Object Net.Mail.SmtpClient($smtpServer)
$smtp.Send($message)


###################################################
