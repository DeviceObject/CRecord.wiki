### win11激活
以管理员权限打开cmd输入下列命令:  
`1.slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX`  
`2.slmgr /skms kms.03k.org`  
`3.slmgr /ato`  
### win11恢复经典右键菜单  
`reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f`  
`taskkill /F /IM explorer.exe`  
`explorer.exe`  
