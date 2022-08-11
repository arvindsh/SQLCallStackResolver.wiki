# SQL Server 2022 CTP CTP2.1 - 16.0.700.4 - x64 (Date - 2022-07-27)
Legal notice: Usage of the microsoft symbol server is covered by the license terms published at https://docs.microsoft.com/legal/windows-sdk/microsoft-symbol-server-license-terms
``` powershell
# SQL Server 2022 CTP CTP2.1 - 16.0.700.4 - x64 (Date - 2022-07-27)
$outputFolder = 'c:\sqlsyms\16.0.700.4\x64' # <<change this output folder if needed>>'
mkdir -f $outputFolder
if (-not (Test-Path "$outputFolder\SqlDK.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlDK.pdb/1be03303dfd8455d95f68fde415f40332/SqlDK.pdb' -OutFile "$outputFolder\SqlDK.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\sqlmin.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlmin.pdb/31c10d159ff643e196fbf07537a18e5c2/sqlmin.pdb' -OutFile "$outputFolder\sqlmin.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\sqllang.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqllang.pdb/6b55f2b3de2940df89a3e3efdc73c1702/sqllang.pdb' -OutFile "$outputFolder\sqllang.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\SqlTsEs.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/9ac3bf8e08c141fd95d046c735f5c0652/SqlTsEs.pdb' -OutFile "$outputFolder\SqlTsEs.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\sqlaccess.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlaccess.pdb/716fc4cad17c4f0fa3d5798db765216a1/sqlaccess.pdb' -OutFile "$outputFolder\sqlaccess.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\qds.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/qds.pdb/b40ee0094c624ffd85c858179202c7d82/qds.pdb' -OutFile "$outputFolder\qds.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\hkruntime.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkruntime.pdb/dabba55d10814497a0c578ed780314df1/hkruntime.pdb' -OutFile "$outputFolder\hkruntime.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\hkengine.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkengine.pdb/ef1cfd9df88c46519f2cb86c8dd0a4ca1/hkengine.pdb' -OutFile "$outputFolder\hkengine.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\hkcompile.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkcompile.pdb/0aeec3d3a8ba4c72b2daad115494f3861/hkcompile.pdb' -OutFile "$outputFolder\hkcompile.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\SQLOS.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SQLOS.pdb/f64a3f2a42164d1e9c2a5cf712b730721/SQLOS.pdb' -OutFile "$outputFolder\SQLOS.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\sqlservr.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlservr.pdb/e787cb3a82184b6fa71f995dd6525d592/sqlservr.pdb' -OutFile "$outputFolder\sqlservr.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
if (-not (Test-Path "$outputFolder\SqlServerSpatial160.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlServerSpatial160.pdb/d59a28fd76664fdb9d16f3f7f7f1e5d41/SqlServerSpatial160.pdb' -OutFile "$outputFolder\SqlServerSpatial160.pdb" } # File version 2022.0160.0700.04 ((SQL22_CTP2_1b).220722-2233)
```

# SQL Server 2022 CTP CTP2.0 - 16.0.600.9 - x64 (Date - 5/24/2022)
Legal notice: Usage of the microsoft symbol server is covered by the license terms published at https://docs.microsoft.com/legal/windows-sdk/microsoft-symbol-server-license-terms
``` powershell
# SQL Server 2022 CTP CTP2.0 - 16.0.600.9 - x64 (Date - 5/24/2022)
$outputFolder = 'c:\sqlsyms\16.0.600.9\x64' # <<change this output folder if needed>>'
mkdir -f $outputFolder
if (-not (Test-Path "$outputFolder\SqlDK.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlDK.pdb/9ca7910a30904ef3b34f8f74b6f0736f2/SqlDK.pdb' -OutFile "$outputFolder\SqlDK.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\sqlmin.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlmin.pdb/a85bd4fbbc5440658a4f063b6cde3afd2/sqlmin.pdb' -OutFile "$outputFolder\sqlmin.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\sqllang.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqllang.pdb/c97ccdf6bcde4eea88ab30167ea5105c2/sqllang.pdb' -OutFile "$outputFolder\sqllang.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\SqlTsEs.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/dcaff09ef15d4d3fb35a90d3943caa6f2/SqlTsEs.pdb' -OutFile "$outputFolder\SqlTsEs.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\sqlaccess.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlaccess.pdb/898f5e2f9668491dbdcc7aee8757791b3/sqlaccess.pdb' -OutFile "$outputFolder\sqlaccess.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\qds.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/qds.pdb/cb55cf33c3e74701af97ed7497b2c8442/qds.pdb' -OutFile "$outputFolder\qds.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\hkruntime.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkruntime.pdb/7c8869e2b67245cabc61f3317f83ad561/hkruntime.pdb' -OutFile "$outputFolder\hkruntime.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\hkengine.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkengine.pdb/6028014cd75243ef84a7e33b88eef34b1/hkengine.pdb' -OutFile "$outputFolder\hkengine.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\hkcompile.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/hkcompile.pdb/320c75200f9e47cebeaab8e056e053e31/hkcompile.pdb' -OutFile "$outputFolder\hkcompile.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\SQLOS.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SQLOS.pdb/c23ef1d544cb40779de790ec868a6d171/SQLOS.pdb' -OutFile "$outputFolder\SQLOS.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\sqlservr.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/sqlservr.pdb/37516db826cd4e0bbe7ae4d50f89bac82/sqlservr.pdb' -OutFile "$outputFolder\sqlservr.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
if (-not (Test-Path "$outputFolder\SqlServerSpatial160.pdb")) { Invoke-WebRequest -uri 'https://msdl.microsoft.com/download/symbols/SqlServerSpatial160.pdb/d1c69696b6f041dc960e801f7f1138e31/SqlServerSpatial160.pdb' -OutFile "$outputFolder\SqlServerSpatial160.pdb" } # File version 2022.0160.0600.09 ((SQL22_CTP2_0).220520-1953)
```

