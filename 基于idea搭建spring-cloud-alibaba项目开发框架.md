# 基于idea搭建spring-cloud-alibaba项目开发框架

1. 新建maven项目，添加依赖

```
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>Greenwich.SR1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <dependency>
                <groupId>com.alibaba.cloud</groupId>
                <artifactId>spring-cloud-alibaba-dependencies</artifactId>
                <version>2.1.2.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

        </dependencies>
    </dependencyManagement>


```

#### 该节点中只是声明，并未真正的引用依赖，引用需要在子项目中中显示声明才可以，子项目引用时不需要添加版本号，由父项目统一管理，在父项目中声明spring-cloud和spring-cloud-alibaba的依赖，子项目依赖父项目即可，实现整个项目的依赖同意管理，并且在该项目中声明parent节点，设置该节点为spring-boot-starter-parent，以后的子项目只需依赖该项目即可完成对spring-boot的引用，并且在pom文件中加上

```
<packaging>pom</packaging>
```

2. 添加公共调用库即commo，右键父项目，添加一个名为common的module，该项目也为Maven项目，将该项目的parent节点改为上一步创建的项目，该模块主要是存放项目中用到的公共资源，如一些常用的工具类等，其他的子模块将会依赖该项目。

3. 添加服务模块，将parent节点改为第一步创建的父项目，并且添加对common的依赖引用，此时项目搭建完成。


## 注意：
+  dependencyManagement节点和parent只是声明，并未实际引用，子项目还需显示声明要引入的包。
+  打包顺序：父工程 ---> common ---> 服务模块。