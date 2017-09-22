# SQL Server 2016 SP1 CU5 (13.0.4451.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/0adf0efaa0674d52b42ede2653b2bc792/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/9c9bc2d7227d4a44826cc162dc9364782/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/00a5c9de969c45918756df4cfd8c6f682/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/01e048da3e0c4ca4bdf473066c7cf6c62/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/bc8c89cf69be4fd3a3364dcb0a72dca52/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/360009d4947e4ac08be932e3f16b2ccb2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/27247a0e04994c6884b8ea953c1ba5b91/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/f2c0150182774e97b441ed0a3eef7c931/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/f48e11807fdf42edba5510ecd74c74e21/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/8a5bedd54909459eb41b76521723683b1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/57c8fa0d82c643d290ab9530b788e4d42/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4451.00 ((SQL16_SP1_QFE-CU).170905-1437)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 SP1 CU4 (13.0.4446.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/c880090278d9483faab63d7472a628ba2/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/ea6d107876b848c990276c5164f78e222/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/d41f27d7505149d2a9d14483961593b92/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/92e8bee376394dcb8a2a52800b39f5092/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/149150e4cdbf4baf80620e32ef97fc012/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/6cd22e703a544fac840bae7b3ab83c132/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/76b434a7b537413da49b849be7bbd2b91/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/eaaa9a9973f6411495bf3d00bb06f8f11/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/b8813f5978cf4a3dba90881436bb77f71/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/0a7f20ebf1024eaf8a1ffd2b239bfa4e1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/eab3cf5200994d3eb10eaa1a884a3ef12/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4446.00 ((SQL16_SP1_QFE-CU).170716-1734)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 SP1 CU3 (13.0.4435.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/8fe09624812049058da82aa8f1dd66f22/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/558322e65c7e4b328939747b49d560902/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/470aff4a91ac4921b55a2172551f7bf12/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/3149ea1cf3e144a595628fffafeb88fd2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/0d9fe1a60fe342c1a1ce09de7ccdbd2a2/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/225b08e74e474943bc4e1122946cbf532/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/de75b23f05c440f9a563565af615e1391/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/08b0902123f545b6bbbcd419f6f8cb5b1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/cc9c2fb0544943e48eb8e300255313191/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/320d5955652048e78f2fc910d1eef2d51/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/ded87b2c33dd49fd93d4daed66d9092f2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4435.00 ((SQL16_SP1_QFE-CU).170427-1707)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 SP1 CU2 (13.0.4422.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/cb638c12b4674d87ac7357f16e8ad0c32/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/6cf52c50743545e3b6a49ff43d1379152/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/bc808d257868486f8231cded7542228e2/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/be2f8736bbab4e6d9dddd5e2ee23c5ce2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/7a42c58c49904f169a5aff489be7369b2/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/997d7a6a523843b08a2ae10c5d75534d2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/c2b0f4c16c5a4e509441c8338aa5ec1c1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/28f240977ff44072aa8e8b2a7d60ba641/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/270d0aa365954e83ae7d1df1408d6d9a1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/3b16a7b538974a81bf76596ef78cb3381/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/65b28e59df5346238c2bb00123ee4d2b2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4422.00 ((SQL16_SP1_QFE-CU).170306-1319)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 SP1 GDR (13.0.4202.2)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/e9ce97334e164233802b8a7031584ba82/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/3367d5d276dc4bf8a46d68df995c1b662/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/abacba7963c34eb1ab04f667438efb4f2/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/3f42c5a751ad4a6ab29c70ff9f38c9ce2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/0161de46d8a547eabf2a80654a716b0a2/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/14ad17149c604fb0960e405182e306f32/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/4344be8c97834e62baacf8ec6b8c0e771/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/c9d9ed9b9d894f40b3506ab11c64fb1d1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/bfc89ecb13d844f48a0d92e7ee14e6b51/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/db48a0e6e08c4b43b37ed8aac8c2fcfc1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/bf7ec1c675ad41c2b7437785ea88d1602/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4202.02 ((SQL16_SP1_GDR).161213-0345)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 SP1 (13.0.4001.0)
    New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/1d3fa75eb35540e287b2e012d69785df2/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/d38058f49e7c4d62970677e4315f1f1c2/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/cb9e5b8e0483423cb122da4ad87534d52/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/13cb00e6ed4d46789fadceb55abddfe92/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/c6d08b108b154f8b8431f090dbaab1c92/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/c1220065fb9e4e61919175ac9792a2bc2/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/f0fd3061c4be4486b3308828ea99276e1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/f53682311a4e427ba43cc7908850cf9d1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/f42433ff7c4b4c52b53875da10d4684e1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/961e76a609b04a7c935cd8ad827f23381/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/e6e24f9a081b42e3b9e22e1f6414b9b22/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.4001.00 ((SQL16_PCU_Main).161028-1734)
    New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
    expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 RTM CU5 (13.0.2197.0)

	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/f252387852b144e492725a11935c56352/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/bb42d716b0ef4c9db77d633304f90cf02/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/ae0b2166084847d19273414e22f2f3982/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/26dc041ab72c467f828641c23e60c7092/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/e0241f9e46a54635af497ce83c12f56a2/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/8fda7264e80c4c5bb0a86aa8de665a182/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/871cf668ba8d4b13a252dc8b7f9335891/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/3532327ba1294f96ba30bcb4d684b94f1/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/55e4ba219cd34778a7cb1dda76536abc1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/d3f1a19b9fe1460dbb5fb5fc3e0e91c21/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/2012b0c88510475fabfd7e4bf38da6ef2/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.2197.00 ((SQL16_RTM_QFE-CU).170225-1108)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 RTM CU3 (13.0.2186.6)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/2ff2ffcd1aec4430a320031a5b39932a2/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/7a54654444b3498ea417d266f13be4852/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/9554edfa9c98497691f273323bcb95cc2/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/c8625b8816e14ab5b1ff2831407f971f2/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/3293fd4acafd48539b54f36145afa5a62/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/2581ec9c9a2d477fb3e3b1d87b7a7db42/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/dcb6d2efe1284ce697e4291b198fccce1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/38d5d0c4e3e94a128f0e8e61535485481/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/f198f8dfc2304e189df71ef4b47851fb1/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/9535038ce47847eca6d1a33db6a7497b1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/f4a805d2b05c4cf0ac5538e5c9d3ef122/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.2186.06 ((SQL16_RTM_QFE-CU).161031-1738)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

# SQL Server 2016 RTM CU2 (13.0.2164.0)
	New-Item -Type Directory -Path <somepath> -ErrorAction SilentlyContinue
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqldk.pdb/940eac419c934059b710be37641e39112/sqldk.pd_' -OutFile '<somepath>\sqldk.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlmin.pdb/61e79d07815549199699608cf3ebd8a22/sqlmin.pd_' -OutFile '<somepath>\sqlmin.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqllang.pdb/0b0fe3a447d74fec8396a46cbcf4ade42/sqllang.pd_' -OutFile '<somepath>\sqllang.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqltses.pdb/7aee76c9772241c4abab13ba1d825bc02/sqltses.pd_' -OutFile '<somepath>\sqltses.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlaccess.pdb/fc8265399db44d05bb66cf0c53d3a9132/sqlaccess.pd_' -OutFile '<somepath>\sqlaccess.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/qds.pdb/43431b47b3c242f2a76e2d5ca301d0372/qds.pd_' -OutFile '<somepath>\qds.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkruntime.pdb/956fcfce5bc348a9abe7db682dc7a85e1/hkruntime.pd_' -OutFile '<somepath>\hkruntime.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkengine.pdb/6dc828b4ac564e199c26106da4394a591/hkengine.pd_' -OutFile '<somepath>\hkengine.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/hkcompile.pdb/6e06587843f44870abfb873c263bdd581/hkcompile.pd_' -OutFile '<somepath>\hkcompile.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/SQLOS.pdb/3717f27071594c5e976040c9e18032df1/SQLOS.pd_' -OutFile '<somepath>\SQLOS.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	Invoke-WebRequest -uri 'http://msdl.microsoft.com/download/symbols/sqlservr.pdb/8c33d4ecd80a4de683073c4e36fe87242/sqlservr.pd_' -OutFile '<somepath>\sqlservr.cab' # File version 2015.0130.2164.00 ((SQL16_RTM_QFE-CU).160909-1949)
	New-Item -Type Directory -Path <somepath>\extracted -ErrorAction SilentlyContinue
	expand.exe -r <somepath>\*.cab <somepath>\extracted

