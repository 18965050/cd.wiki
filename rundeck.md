# Rundeck

## 官方文档
[Rundeck官方文档](http://rundeck.org/docs/manual/index.html "Rundeck官方文档")

## 快速开发指南
- 先做资源规划(可查看[目前已分配的资源](http://doc.xyz.cn/technology/cd/resource.html#rundeck "目前已分配的资源")). 并在fcp平台上根据相应的镜像构建容器,作为部署服务器
![规划并创建容器](images/rundeck-create-1.png)

- 修改rundeck节点配置文件(`/home/admin/rundeck/projects/xyztest/etc/resources.xml`),添加配置的节点

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  
  <project>
    <node name="192.168.28.123" description="Rundeck server node" tags="" hostname="192.168.28.123" osArch="amd64" osFamily="unix" osName="Linux" osVersion="3.10.0-327.28.3.el7.x86_64" username="root"/>
    <node name="192.168.58.230" description="metis-mount-default-dev" tags="" hostname="192.168.58.230" osArch="amd64" osFamily="unix" osName="Linux" osVersion="3.10.0-327.28.3.el7.x86_64" username="root"/>
    <node name="192.168.58.231" description="metis-app-mount-dev" tags="" hostname="192.168.58.231" osArch="amd64" osFamily="unix" osName="Linux" osVersion="3.10.0-327.28.3.el7.x86_64" username="root"/>
    <node name="192.168.58.232" description="metis-app-vdisk-dev" tags="" hostname="192.168.58.232" osArch="amd64" osFamily="unix" osName="Linux" osVersion="3.10.0-327.28.3.el7.x86_64" username="root"/>
    ......
  </project>
  ```

- rundeck UI界面中创建应用job并进行配置(登录用户名/密码: admin/admin)

  - 创建应用job
    ![创建应用job](images/rundeck-create-2.png)
  
  - 配置job基本信息
    ![配置基本信息](images/rundeck-create-3.png)
  
  - 配置Option信息. 必须配置`APP_NAME(应用名称)`,`DELIVERY_FILE_URL(交付物路径)`,`OPER(操作)`三个Option
    ![配置Option信息](images/rundeck-create-4.png)
  
  - 配置workflow信息.注意step选择`Script file or URL`, step参数为上面已配置的Option
    ![配置workflow信息](images/rundeck-create-5.png)
  
  - 配置部署节点信息. 节点为上述规划的节点, 节点间以逗号分隔
    ![配置node信息](images/rundeck-create-6.png)
  
  - 配置其他信息. 基本上按默认配置即可
    ![配置其他信息](images/rundeck-create-7.png)
 
- 如果是服务化应用, 需要将dubbo的配置信息保存在一个临时文件中,便于RUNDECK读取并判断服务化应用是否启动成功. 一段可参考的代码如下:
  ```java
  private static final String APP_NAME="metis-mount-default";
  private static final String TEMP_PROP_NAME="app-properties.properties";
  
  try {
      Properties properties = ConfigUtils.getProperties();
      LOGGER.info("dubbo Properties ::: {}", properties);
      String fileName = "/tmp/conf/"+APP_NAME + File.separator +TEMP_PROP_NAME;
      try(FileOutputStream fileOutputStream = FileUtils.openOutputStream(new File(fileName));) {
          properties.store(fileOutputStream, APP_NAME+" 临时 properties !");
      }
      LOGGER.info("properties 信息已写入临时文件： {}", fileName);
  } catch (Exception e) {
      LOGGER.error("写 properties 失败！", e);
  }  
  ```   

- 在应用根路径下创建`support/shell/`目录, 并在此目录下创建四个脚本文件: 

  - const.sh: 参数定义脚本. 可参考: [const.sh](http://git.xyz.cn/dream/metis/blob/feature/config_service/support/shell/const.sh "const.sh")
  - deploy.sh: 应用部署脚本. 如果是单项目多应用(比如metis), 注意区分不同的应用发布流程. 可参考: [deploy.sh](http://git.xyz.cn/dream/metis/blob/feature/config_service/support/shell/deploy.sh "deploy.sh")
  - start.sh: 应用启动脚本. 可参考: [start.sh](http://git.xyz.cn/dream/metis/blob/feature/config_service/support/shell/start.sh "start.sh")
  - stop.sh: 应用停止脚本. 可参考: [stop.sh](http://git.xyz.cn/dream/metis/blob/feature/config_service/support/shell/stop.sh "stop.sh")

  我们已尽可能将发布脚本公共化, 并存放在git仓储中. 如有兴趣,可查看 [run.sh](http://git.xyz.cn/dream/xyzdeploy/blob/master/rundeck/run.sh "run.sh"), [utils.sh](http://git.xyz.cn/dream/xyzdeploy/blob/master/rundeck/utils.sh "utils.sh")
  
  公共脚本参数说明如下:
  
| 参数 | 默认值 | 应用是否更改 | 说明 |
| --- | --- | --- | --- |
| DELIVERY_FILE_URL |  | 是 | 交付包路径. Option中定义 |
| APP_ROOT | /app | 否 | 项目发布根路径 |
| APP_NAME |  | 是 | 应用名称. Option中定义 |
| OPER |  | 是 | 操作. Option中定义.目前支持的操作只有: deploy,start,stop,restart |
| DELIVERY_FILE_NAME | dist.tar.gz | 否 | 交付包发布时的文件名. 文件名一致, 便于统一处理 |
| APP_TARGET_ROOT |  | 是 | 应用发布路径. 由于存在一个项目对应多个应用的情况,因此需要明确应用的路径 |
| APP_TARGET_NAME |  | 是 | 项目包中的应用包名称 |
| APP_RUN_LIB |  | 是 | 应用运行lib路径.应该包含应用包和依赖包 |
| APP_MAIN_CLASS |  | 是 | 应用启动类 |
| APP_PROP_FILE | /tmp/conf/${APP_NAME}/app-properties.properties | 否 | 应用动态生成的属性文件路径,一般对应dubbo动态属性 |
| JAVA_JMX_OPTS | -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=9009 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false | 否 | Java JMX配置 |
| JAVA_DEBUG_OPTS | -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=2234,server=y,suspend=n | 否 | Java 远程debug配置 |
| JAVA_MEM_OPTS |  | 是 | Java 内存配置 |
| JAVA_OPTS |  | 是 | Java 其他配置 |
| PID |  | 是 | 应用进程ID |
| MIN_SERVER_PROVIDER_NUM | 2 | 是 | 服务化应用中最少服务个数,用于判断服务是否启动好 |
| COMMON_UTILS_PATH | [http://git.xyz.cn/dream/xyzdeploy/raw/master/rundeck/utils.sh](http://git.xyz.cn/dream/xyzdeploy/raw/master/rundeck/utils.sh) | 否 | 公共utils脚本路径.业务应用不需要改 |
| WEB_MONITOR_URL |  | 是 | Web监控页面URL.用于判断web应用是否启动好 |
| WEB_MONITOR_SUC_CONTENT |  | 是 | Web监控成功内容.用于判断web应用是否启动好 |
| WEB_START_MAXNUM | 300 | 否 | Web应用是否启动成功最多验证次数 |
| DEPLOY_ROOT | `${APP_ROOT}/${APP_NAME}` | 否 | 应用部署根路径 |
| LOG_DIR | `${DEPLOY_ROOT}/logs` | 否 | 应用启动日志路径 |
| STDOUT_FILE | `${LOG_DIR}/${APP_NAME}-stdout.log` |


  
  公共脚本函数说明如下:
  
  |函数    |参数    |说明    |
  | ------------ |:------------ |:------------ |
  |checkRunning |${MAIN_CLASS} |ps命令根据关键词检测Java进程是否存在 |
  |readPropAsEnv |配置文件 |读取属性文件并放入环境变量中 |
  |serviceDeploy | |服务化应用部署 |
  |serviceStart | |服务化应用启动 |
  |webDeploy | |web应用部署 |
  |webStart | |web应用部署 |
  |javaStop | |java应用停止 | 

- 填写Rundeck job参数并选定发布节点, 进行应用发布
    ![发布job](images/rundeck-create-8.png)

- 发布过程可通过job日志查看
    ![发布日志查看](images/rundeck-create-9.png)
