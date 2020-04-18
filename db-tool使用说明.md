# 安装和配置
1. 解压cvicse-db-tool.zip
2. 打开./config/appli cation.yml文件，配置templateDbs和comparedDbs
   * templateDbs配置标准的数据库，每一类数据库只能配置一个
   * comparedDbs配置被比较的数据库
# 使用
1. 进入db-tool-0.0.1-SNAPSHOT.jar所在目录
2. 执行java -jar db-tool-0.0.1-SNAPSHOT.jar，出现 >>> 来输入命令
3. 命令包括 template和compare
  * template：生成表和触发器的标准模板配置，配置文件的目录:./template
  * compare: 比较表和触发器，生成结果文件的目录：./result