# SQL Server vNext CTP 1.2 (14.0.200.24)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/0ff07909bcf44ac5a13254ba9c092b902/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/d832d90c05b249b78c1206db47f6a2e52/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/5a27b370447c4a858a6492c47326e4a32/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/ec14da7a13c44f8e889202e563805f3f2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/90a58466ac214929bba2bf0ea0486f2a2/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/fe0162408f3048c392a17b32eae510ad2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/d31f7be7a84f4da186b51e3898a684a91/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/939d0c1b6a124ff5a3d9df147f11fb581/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/9363b48837ed48f9905da15e647bf8fd1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/0f3df21e6c234faf90c9daa79020eef31/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/bd419f7dda114ccaab44c1a2e1d920a42/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2016.0140.0200.24 ((SQL_Main).170110-1825)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server vNext CTP 1.1 (14.0.100.187)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/b5059cd4cde24dd493fcd158980af5042/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/7817ada7ded34b3082407081dc0b7ebc2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/18b29ef3005b44b5b0c9eba2804ea8652/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/2a3fa4fd5eb54357bc81529db2c03b5c2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/47fab80e995b423db0cb021946661f602/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/c2fac2d093af4fe2b399ec22511008472/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/61604c85c69d4690b02973ee78ffeeac1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/65f0955cac564fe98692c1ee33b054a01/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/16280c423ee04ec58cec975cd20fbabc1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/5f025ae4ac6e4bf2b404067890602fdf1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/e963a47d7aed4057973aaeb3aa3b24242/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2016.0140.0100.187 ((SQL_Main).161210-0114)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted
