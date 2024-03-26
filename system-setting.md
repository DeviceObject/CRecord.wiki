### win11激活
以管理员权限打开cmd输入下列命令:  
`slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX`  
`slmgr /skms kms.03k.org`  
`slmgr /ato`  
### win11恢复经典右键菜单  
`reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f`  
`taskkill /F /IM explorer.exe`  
`explorer.exe` 

### 禁止自动转换换行符  
`git config --global core.autocrlf false`  
`git config --global core.saftcrlf true`  

### git server certificate verification failed. CAfile: none CRLfile: none
`git config --global http.sslverify false`  
`git config --global https.sslverify false`  

### VS2015激活密钥
专业版：`HMGNV-WCYXV-X7G9W-YCX63-B98R2`  
企业版：`HM6NR-QXX7C-DFW2Y-8B82K-WTYJV`  


