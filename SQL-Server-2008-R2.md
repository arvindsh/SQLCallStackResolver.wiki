# SQL Server 2008 R2 SP1 (10.50.2500.0) - Don't ask why! :-) 
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlAccess.pdb/10a33085707841308a40c59fd78ad08b1/SqlAccess.pdb' -OutFile '<somepath>\SqlAccess.pdb' # File version 2009.0100.2500.00 ((KJ_PCU_Main).110617-0038 )
	Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SQLOS.pdb/c4aacd30c5e743628501b2350555298f1/SQLOS.pdb' -OutFile '<somepath>\SQLOS.pdb' # File version 2009.0100.2500.00 ((KJ_PCU_Main).110617-0038 )
	Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlservr.pdb/13165a9929e847d997e11887f2f963ae2/sqlservr.pdb' -OutFile '<somepath>\sqlservr.pdb' # File version 2009.0100.2500.00 ((KJ_PCU_Main).110617-0038 )
