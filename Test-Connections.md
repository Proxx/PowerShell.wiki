### .NAME     
>    Test-Connections
        
        
### .SYNOPSIS     
>    Sends ICMP echo request packets ("pings") to one or more computers in a multithreaded way.       
        
        
### .PARAMETERS      
      
      
     
     -Authentication 
         
         Required?                    false
         Position?                    named
         Default value                4
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -BufferSize <Int32>
         
         Required?                    false
         Position?                    named
         Default value                32
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -ComputerName <String[]>
         
         Required?                    false
         Position?                    2
         Default value                
         Accept pipeline input?       true (ByValue)
         Accept wildcard characters?  false
         
     
     -Count <Int32>
         
         Required?                    false
         Position?                    named
         Default value                4
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Credential <PSCredential>
         
         Required?                    false
         Position?                    named
         Default value                
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Delay <Int32>
         
         Required?                    false
         Position?                    named
         Default value                1
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Impersonation 
         
         Required?                    false
         Position?                    named
         Default value                3
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Progress [<SwitchParameter>]
         
         Required?                    false
         Position?                    named
         Default value                False
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Quiet [<SwitchParameter>]
         
         Required?                    false
         Position?                    named
         Default value                False
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Source <String[]>
         
         Required?                    false
         Position?                    3
         Default value                
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -Sweep [<SwitchParameter>]
         
         Required?                    false
         Position?                    named
         Default value                False
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -ThrottleLimit <Int32>
         
         Required?                    false
         Position?                    named
         Default value                32
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     -TimeToLive <Int32>
         
         Required?                    false
         Position?                    named
         Default value                80
         Accept pipeline input?       false
         Accept wildcard characters?  false
         
     
     
     
     
      
       

### .INPUTS        
>    System.Sting       
         
### .OUTPUTS      

### .EXAMPLES      
     
     
     -------------------------- EXAMPLE 1 --------------------------
     
     PS C:\>Test-Connections -ComputerName "192.168.1.1", "192.168.1.5", "192.168.1.7", "192.168.1.10" -Progress -Sweep
     
     
     Source    Destination IPV4Address IPV6Address Bytes Time(ms)
     ------    ----------- ----------- ----------- ----- --------
     Marco-PC1 192.168.1.1                             32        0
     Marco-PC1 192.168.1.5                             32        0
     Marco-PC1 192.168.1.7                             32        0
     Marco-PC1 192.168.1.10                            32        2
     
     
     
     
     -------------------------- EXAMPLE 2 --------------------------
     
     PS C:\>"192.168.1.1", "192.168.1.5", "192.168.1.7", "192.168.1.10" | Test-Connections
     
     
     
     
     
     
     
     
     
     
     
     
         
### .RELATED LINKS        
>     http://www.proxx.nl/
         
