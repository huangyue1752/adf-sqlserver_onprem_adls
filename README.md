# This readme.md include GIT steps and steps to setup adls and onprem(sql server) connection setup 
# git
git init
git add . 
git commit -m "Initial commit"
git remote add origin git@github.com:huangyue1752/adf-sqlserver_onprem_adls.git
git branch- M main
git push -origin main

git clone <YOUR_REPO_URL>
cd <YOUR_REPO_NAME>
git remote -v <if you ever want to verify where your local folder is sending its data, run:>

# how to ingest from onprem to adls

# 1 set up resource group, adf,
# 2. down load self host runtime in the datasourece machine
you need to lauch adf and then go to "manage", you can found download SHRT there(just download)
config:
name: <project>-<environment>-ir. eg:adf-dev-ir
Self-contained interactive authoring → Disable ✅(You don’t need it for basic copy pipeline.)
👉 Option 1: Express setup
- after download you need to click "apply"
# ✅ Next Step (Short Answer)
1️⃣ Go to Linked services (left menu inside adf Manage (⚙️ icon))
2️⃣ Click + New
3️⃣ Choose SQL Server
4️⃣ Set:
Server name → localhost or .\SQLEXPRESS
Authentication → Windows or SQL Auth
Integration Runtime → integrationRuntime (Self-Hosted)
5️⃣ Click Test connection
6️⃣ Create
- config
Keep: Encrypt = Mandatory
And check:
✅ Trust server certificate (Important for local SQL Server)
- ✅ Final Steps
1️⃣ Click Test connection
2️⃣ If successful → Click Create
# 创建ADLS Gen2
In Azure Portal:
Go to Storage Accounts
Click + Create
Fill:
Resource Group → same as your ADF
Name → something unique like:
Region → same as ADF
Performance → Standard
Redundancy → LRS
⚠️ IMPORTANT:
In Advanced tab
👉 Enable: Hierarchical namespace = Enabled
Step 2 — Create Container
After deployment:
Go to the storage account
Click Containers
Click + Container
Name:
Access level: Private
Create.
✅ After That
In ADF:
Create Linked Service → Azure Data Lake Storage Gen2
config for this linked service
!! Connect via "AutoResolveIntegrationRuntime" (not the IR you created)
# create sink and source after you click the pencil icon and create pipeline.In this example we are just using copy activity. and click add trigger
- format of sink :choose pachet ( but you need to the correct java is installed in the source machine otherwise it cannot transfer it into pachat)
# how to make sure the correct java version is set up
✅ 路 B（继续用 Parquet）：在 Windows 上正确装 Java + 让 IR 看到它
- 确认装的是 x64 JDK 8 或 11（不是 JRE、不是 x86）
- 设置环境变量（Windows）
JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-11...\（你的实际路径）
Path 里加：%JAVA_HOME%\bin
1️⃣ 打开环境变量界面
Windows 搜索 Environment Variables
点击：
Edit the system environment variables
然后点击：
Environment Variables
2️⃣ 新建 JAVA_HOME
在 System variables 下面：
👉 点击 New
填：
Variable name: JAVA_HOME
Variable value: C:\Program Files\Eclipse Adoptium\jdk-11.0.xx
⚠️ 路径必须是你真实安装路径
不要写到 bin
3️⃣ 修改 Path
在 System variables 里：
找到 Path
👉 点击 Edit
👉 点击 New
👉 输入 %JAVA_HOME%\bin

how to verify:
重新打开 cmd，输入：
java -version
echo %JAVA_HOME%
如果显示你刚才的路径 → 成功 ✅




- 重启 Self-hosted IR 服务
services.msc → Microsoft Integration Runtime → Restart
（必要时直接重启电脑）


