```powershell
PS C:\Users\Administrator> powershell -Command "New-SelfSignedCertificate -Type CodeSigning -Subject 'CN=aaa' -KeyUsage DigitalSignature -FriendlyName 'aaa' -DnsName 'aaa' -CertStoreLocation 'Cert:\\CurrentUser\\My'"


   PSParentPath:Microsoft.PowerShell.Security\Certificate::CurrentUser\My

Thumbprint                                Subject
----------                                -------
8D3AD5D1181F0F9FB82A83063A8A017542F72C22  CN=aaa

PS C:\Users\Administrator> signtool.exe sign /fd SHA256 /sha1 8D3AD5D1181F0F9FB82A83063A8A017542F72C22 /tr http://timestamp.sectigo.com /td SHA256 Test.exe
Done Adding Additional Store
Successfully signed and timestamped: Test.exe
```