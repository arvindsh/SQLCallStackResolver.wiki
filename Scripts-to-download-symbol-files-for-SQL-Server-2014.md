# SQL Server 2014 SP2 CU6 (12.0.5553.0)
# Note that symbols for this build are archived as uncompressed .PDB files on the Microsoft Symbol Server.

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/a4036c574e6b46ae9ab9b1e929c6f3502/sqldk.pdb' -OutFile '<somepath>\exsqldk.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/0b507c7a317946669cf696309a0e45132/sqlmin.pdb' -OutFile '<somepath>\sqlmin.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/b347659403834dd3ad062a461ee04e802/sqllang.pdb' -OutFile '<somepath>\sqllang.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/9fa7454734ec42bf8b7884d9aa12ad1d2/sqltses.pdb' -OutFile '<somepath>\sqltses.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/9d71438714da4617b1019dee8d06b6cc2/sqlaccess.pdb' -OutFile '<somepath>\sqlaccess.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/ec37139fc00a4ae1bcd718ff795018892/qds.pdb' -OutFile '<somepath>\qds.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/eb036652c96448e3a29c35533b5b95fe1/hkruntime.pdb' -OutFile '<somepath>\hkruntime.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/19756a4c39974ebebc70b22a6dca7eed1/hkengine.pdb' -OutFile '<somepath>\hkengine.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/368f403e1e42450394adb359212776ab1/hkcompile.pdb' -OutFile '<somepath>\hkcompile.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/7da4eb131fcd4ec48206f8a1e2cd7d321/SQLOS.pdb' -OutFile '<somepath>\SQLOS.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/2cbe3c6170014a8aa0bd5a2f76fd10052/sqlservr.pdb' -OutFile '<somepath>\sqlservr.pdb' # File version 2014.0120.5553.00 ((SQL14_SP2_QFE-CU).170628-1248)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.pdb <somepath>\extracted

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

# SQL Server 2014 SP1 CU7 (12.0.4459.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/9e6af119e0f34e8284af02aeb6c2aed32/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/2be68cda7aca40769bedc7911c47199e2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/51a3a33ea06c4b6fa7ba5f3a872f475b2/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/e90c807a4c35455a820c37c0d50b4b232/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/b61b9c7dcab24b45922994aca824ef672/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/619dd10c6677476c9b9d849815196fa32/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/433c6e1e9a8945498db235a0b52cde5e1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/fa3d2944dc8846d3bcc61c2e7ee065281/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/58c10d6cf94142c985df4771e46cb2371/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/a27d505e013f4048877030aa5e518ea51/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/f27d6b48d60d41b685ab306cdd9a51ac2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2014.0120.4459.00 ((SQL14_SP1_QFE-CU).160527-1445)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted
