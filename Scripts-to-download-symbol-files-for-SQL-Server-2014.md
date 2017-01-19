# SQL Server 2014 SP2 (12.0.5000.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/9b03bed67fb8409cb0790cc7b223dad92/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/d06bb22769e2403894634bf47dced50d2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/4505a8d6fda14645ba80e4c411ed63512/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/421f256c2b694c9f997cc27b691db8e82/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/581e38dca5b2499ea574ffc0173d6bb12/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/ca529b22f161423c9266aa03928136612/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/16d952f37ecc4c839f06fc3f0a8e858b1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/49e9ae321a004d859a4844a1881682fd1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/e2bbf32382d24e16a4567c49dffedc1a1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/bdcaa196c0824ba38ddec076b5fd89521/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/cc3cd23e34174332ae8778d4e4b7991f2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2014.0120.5000.00 ((SQL14_PCU_main).160617-1804)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

