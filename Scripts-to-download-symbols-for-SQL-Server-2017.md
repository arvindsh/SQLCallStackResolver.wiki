# SQL Server 2017 RTM (14.0.1000.169)
	New-Item -Type Directory -Path e:\temp\sqlpublicpdbs\2017.0140.1000.169 -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/3cbcf6039e774ef7b3216ad46ed66e162/SqlDK.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\SqlDK.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/f188529c1026441ea07ad838452c34832/sqlmin.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\sqlmin.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/a93a74f3276b4f14a8a57d6b42bf8ae22/sqllang.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\sqllang.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/e0a351d14abe45afbaef64d1f88cc9fa2/SqlTsEs.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\SqlTsEs.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/7db97580232143a99f64077925f11a9d3/sqlaccess.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\sqlaccess.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/7be72e22126e41a0ba4a1589d22db4ef2/qds.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\qds.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/a042792795f74ae093210433b2ef4f5c1/hkruntime.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\hkruntime.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/79032174ef0b4f9eac01826df8f5334f1/hkengine.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\hkengine.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/2cf7210d69f34a5484c0aa7010921c501/hkcompile.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\hkcompile.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/e1b7563a29b445e6aec1dc8739824fa61/SQLOS.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\SQLOS.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/2270ab48523147ce8c3aa44993fb31bb2/sqlservr.pd_' -OutFile 'e:\temp\sqlpublicpdbs\2017.0140.1000.169\sqlservr.cab' # File version 2017.0140.1000.169 ((SQLServer).170822-2340)
	New-Item -Type Directory -Path e:\temp\sqlpublicpdbs\2017.0140.1000.169\extracted -ErrorAction SilentlyContinue
	expand.exe -r e:\temp\sqlpublicpdbs\2017.0140.1000.169\*.cab e:\temp\sqlpublicpdbs\2017.0140.1000.169\extracted

# SQL Server 2017 RC2 (14.0.900.75)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/a00f021a4f2645bc9674bedc706d0e152/SqlDK.pd_' -OutFile '<somepath>\SqlDK.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/61a7edbf84c24da9976406e3f0d47add2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/16d19259bd8942d49a4af7458df8ba872/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/7c991963341c4491a7c40cc59754462a2/SqlTsEs.pd_' -OutFile '<somepath>\SqlTsEs.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/ecc1f94db566430db26f7c540ff734053/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/fc073efb81e1446da44f020cb68d08902/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/89a2de32af2b4bf8849316a7757eb5831/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/24114a944ab243c48ce544d5d82ece4d1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/cd1521b8e0e240beb70e6c343bfe0afc1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/37dba2649ffc4929b31364e391d9d3ed1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/d9f6eeadf6cb4e4ba0ab7d038b35df8d2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2017.0140.0900.75 ((SQL_Main).170727-1527)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2017 RC1 (14.0.800.90)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/b8bcf96c010c46fdbd4796f9620c113a2/SqlDK.pd_' -OutFile '<somepath>\SqlDK.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/d43d26fdd5a041b9afa447c93ca4f46f2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/9f5df85a2268437c9a9a1e0cc5a4d41d2/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/77571f200e26411bb40c92cff45f9b322/SqlTsEs.pd_' -OutFile '<somepath>\SqlTsEs.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/ed676a736a864309bc073d17cf1738cc3/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/030c9d927c064dc2b9f6a07b5f7ab7492/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/7340c1bb4c0b49929d2b14a00fa2b7531/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/c580ade0664a40f6b602653eb57566c81/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/74f2a9618a0c44169936f7ae1ab982321/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/b48a679614264d7f8cb063d24e9be4361/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/1803e3aec3fd49e2a86ce93b23db43ff2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2017.0140.0800.90 ((SQL_Main).170711-1339)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2017 CTP 2.1 (14.0.600.250)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/87c6a59a7515429d80a5e1b423c072902/SqlDK.pd_' -OutFile '<somepath>\SqlDK.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/e1b4513c49524297beafbd7455fadfbd2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/5f503ae9e3d14dcb9134a4a1c365f1182/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/5ff6e21c9efd421b8032f13d03ea4eb72/SqlTsEs.pd_' -OutFile '<somepath>\SqlTsEs.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/899368f1c59b4a7b8046b31ba4bfd1003/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/231c66ac9a314c7ea367f571a0276c5a2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/08cac33d46a8484dafd1fdc3f754eb1d1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/e8b1f653f2914b83a30b5490acf0d3131/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/1d26dec6f33a461f9a735144a0c927501/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/dfd98cfa0ac545ef9d134de55f825fe71/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/1c156fde826f48eda250ca881e499b642/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2017.0140.0600.250 ((SQL_Main).170510-1844)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2017 CTP 2.0 (14.0.500.272)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/286b07dc8b0043b5bbabd8ce27c4fa7d2/SqlDK.pd_' -OutFile '<somepath>\SqlDK.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/38bae1a175c942d6814c4267686618022/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/a3e9b40821454dec8332702d32527db12/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/0111e192221e4a99b840cadbdd614fb02/SqlTsEs.pd_' -OutFile '<somepath>\SqlTsEs.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/f785865428364f86a3cc3d90b6a8514a3/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/3975953257ec4962bcce5a93a306a0272/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/a0335ff4e3a04a9da03d443c1d4cf0f71/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/d454c0d4548040008397b77586c38c361/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/4dbe00b1c5254cd08c674391195af1911/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/0ba6734397944bb5939626a5393707ed1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/31be187ffcc44270bc1a2aa104c805642/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2017.0140.0500.272 ((SQL_Main).170413-1809)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server vNext CTP 1.4 (14.0.405.198)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlDK.pdb/c4002a9ce39a485b89dd57cb883d5fb92/SqlDK.pd_' -OutFile '<somepath>\SqlDK.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/fb71d69001314daaa1be169fcb4026c52/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/184ca93a5f2f4248a014b51ebb15e2682/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SqlTsEs.pdb/3d4275c64fa14a19a88f5a27ee8cd7f02/SqlTsEs.pd_' -OutFile '<somepath>\SqlTsEs.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/500bef7bf0cf44eea362f05cb87f34ef3/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/1e463ebc69f2497ca28a947e6c35f7482/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/3c3af5de37b0450780980e2030cdd8b11/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/f596cc16240a4f3abfa5004a0a7d8fff1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/a4b33e42ec7a460c8d505a166af20cc81/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/95136493628c44cfabcad0f7c4a3b6a41/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/b10bba839a5e4bc4ad1f15de9e7a0fe92/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2017.0140.0405.198 ((SQL_Main).170311-0500)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted


# SQL Server vNext CTP 1.3 (14.0.304.138)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/e05b004fd4ca4da7a908173380354b7c2/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/5b00d2cc5e194baea0aa46cfb7dc77b02/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/8af7cab260c042ceb6c40c3620db32612/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/5effeec4100a4a58bf0bde0f2b760df12/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/cc8e65acd3fd4783b6591c20aa3ee7322/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/a90ea8a3ce574f3da10515c9c4e7309a2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/a66b4db492ca4e839561c1448face5c31/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/9ca147a01eea47ebbe6ac90026d671c01/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/b286a087b7024a889e9ce40ec27d9f6b1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/66c1923a3a6b466e9b5b608c171cff271/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/d0e2a8b8ef764e739b0fe5c55fdff3352/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2016.0140.0304.138 ((SQL_Main).170213-1615)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted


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
