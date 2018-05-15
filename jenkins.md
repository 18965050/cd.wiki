# Jenkins

## 官方文档
[Jenkins官方文档](https://jenkins.io/doc/ "Jenkins官方文档")

[Jenkins中文文档](https://www.w3cschool.cn/jenkins/ "Jenkins中文文档")

[Pipeline官方语法](https://jenkins.io/doc/book/pipeline/syntax/ "Pipeline官方语法")

[Pipeline中文语法](https://www.w3cschool.cn/jenkins/jenkins-jg9528pb.html "Pipeline中文语法")

## 快速开发指南
1. 浏览器访问Jenkins平台(http://192.168.28.123) 创建一个Multibranch Pipeline任务
![pipeline-1](images/jenkins-create-pipeline-1.png)

2. 分别填写相关的配置信息, 并保存. 可参考metis任务.
  - 【必填】填写基本信息:
  ![pipeline-general](images/jenkins-create-pipeline-2.png)
  
  - 【必填】填写分支来源:
  ![pipeline-source](images/jenkins-create-pipeline-3.png)
  
  - 【必填】填写构建配置. 这里,我们使用Jenkinsfile方式:
  ![pipeline-build](images/jenkins-create-pipeline-4.png)

  - 【选填】填写`Scan Multibranch Pipeline Triggers(分支扫描触发)`和`Orphaned Item Strategy(删除分支保留)`配置:
  ![pipeline-build](images/jenkins-create-pipeline-5.png)
  
3. 修改应用,适配Jenkins持续交付. 要求:
  - 应用根路径的pom.xml文件中, 添加 `CD` profile(Continuous delivery). 目的是让打出的应用包包含所有的依赖.参考示例如下:
  
  ```xml
  <!--
    说明:
    1. profile名称必须为CD
    2. finalName修改为应用名称
    3. assembly.xml中`<id>dist</id>`不要修改
    4. assembly.xml文件目的是应用包只包含应用及其依赖包
    -->
  
  <profile>
      <id>CD</id>
      <build>
        <finalName>metis</finalName>
        <plugins>
          <plugin>
            <artifactId>maven-assembly-plugin</artifactId>
            <configuration>
              <descriptors>
                <descriptor>assembly.xml</descriptor>
              </descriptors>
            </configuration>
            <executions>
              <execution>
                <id>make-assembly</id>
                <phase>package</phase>
                <goals>
                  <goal>single</goal>
                </goals>
              </execution>
            </executions>
          </plugin>
        </plugins>
      </build>
    </profile>
    
    <assembly>
    	<id>dist</id>
    	<formats>
    		<format>dir</format>
    	</formats>
    	<includeBaseDirectory>false</includeBaseDirectory>
    	<baseDirectory>dist</baseDirectory>
      <fileSets>
        <fileSet>
          <outputDirectory>/</outputDirectory>
          <includes>
            <include>**/target/*.war</include>
            <include>**/target/*.tar</include>
            <include>support/shell/*.sh</include>
          </includes>
          <excludes>
            <exclude>/target/**</exclude>
            <exclude>/dist/**</exclude>
          </excludes>
          <fileMode>0755</fileMode>
        </fileSet>
      </fileSets>
    </assembly>
  ```
  
  - 在应用根路径下添加`Jenkinsfile`文件,文件内容为:
  
  ```groovy
  /**
  * 说明:
  * 1. 我们已提供了公共jenkins pipeline库, 可直接调用使用
  * 2. stdPipeline函数参数:
  *    agentLabel: 编译机器标签. java应用:maven; js应用: node
  *    appName: 应用名称
  *    buildType: 编译类型. java应用: java; js应用: node; 自定义编译脚本: script, 并在应用根路径下添加jenkinsBuild.sh文件,编写编译脚本
  */
  
  @Library('jenkins-share-lib@master') _
  stdPipeline(agentLabel:'maven',appName:'metis',buildType:'java')
  ```
  
4. 拷贝[settings.xml](http://git.xyz.cn/dream/metis/blob/feature/config_service/settings.xml "settings.xml")到应用根路面下
  
5. 手动或自动(push代码时)触发Jenkins持续交付, 可在控制台或`Blue Ocean`中查看构建信息
![查看构建信息](images/jenkins-create-pipeline-6.png)

6. 构建完成后, 可在rsync server中查看交付物
![rsync交付物](images/jenkins-create-pipeline-7.png)
  
  

