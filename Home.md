Welcome to the sample wiki!


## Nexus安装

#### 获取nexus

```
$cd ~

$wget https://sonatype-download.global.ssl.fastly.net/nexus/oss/nexus-2.12.0-01-bundle.tar.gz

$sudo mkdir /var/opt/nexus-2.12.0-01

$sudo tar -zxvf nexus-latest-bundle.tar.gz -C /var/opt/nexus-2.12.0-01

$sudo ln -s /var/opt/nexus-2.12.0-01/nexus-2.12.0-01/ /var/opt/nexus


```

#### 设置目录的权限


```

$chmod -R 777 /var/opt/nexus-2.12.0-01/sonatype-work

$chmod -R 777 /var/opt/nexus/logs

$chmod -R 777 /var/opt/nexus/tmp

$chmod -R 777 /var/opt/nexus/bin/jsw/linux-x86-64

$chmod -R 777 /var/opt/nexus/bin/jsw/linux-x86-32


```

#### 配置

1. Nexus依赖java环境

在/var/opt/nexus/bin/jsw/conf/wrapper.conf 中配置java路径

```
# Set the JVM executable
# (modify this to absolute path if you need a Java that is not on the OS path)
wrapper.java.command=java

```

2. 设置端口

在/var/opt/nexus/conf/nexus.properties 中设置端口

```
# Jetty section
application-port=8081
application-host=0.0.0.0
nexus-webapp=${bundleBasedir}/nexus
nexus-webapp-context-path=/nexus

```


#### 启动服务

```
$/var/opt/nexus/bin/nexus start
Starting Nexus OSS...
Started Nexus OSS.

```


## libary发布

将一个library发布到远程的maven仓库，按下面的需求配置

#### 根目录build.gradle配置

```
buildscript {

    repositories {
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/releases/'}
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/snapshots/'}
        google()
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.4'


        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/releases/'}
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/snapshots/'}
        google()
        jcenter()
    }
}

```

#### 在library目录添加maven_push.gradle文件

文件内容如下:

```

// The Maven plugin adds support for deploying artifacts to Maven repositories.
// 一个可以让你把库上传到maven仓库的插件
apply plugin: 'maven'
// The signing plugin adds the ability to digitally sign built files and artifacts. These digital signatures can then be used to prove who built the artifact the signature is attached to as well as other information such as when the signature was generated.
// 对库文件进行数字签名的插件,可以通过签名知道谁创建了这个库文件,签名的时间等等信息
apply plugin: 'signing'

// 声明变量记录maven库地址
def mavenRepositoryUrl
// 判断是发布到正式库,还是snapshots库
if (isReleaseBuild()) {
    println 'RELEASE BUILD'
    // 下面的库地址指向的是我们私有仓库的Releases 仓库
    mavenRepositoryUrl = hasProperty('RELEASE_REPOSITORY_URL') ? RELEASE_REPOSITORY_URL
            : "http://10.2.53.247:8081/nexus/content/repositories/releases/"
} else {
    println 'SNAPSHOTS BUILD'
    // 下面的库地址指向的是我们私有仓库的snapshots 仓库
    mavenRepositoryUrl = hasProperty('SNAPSHOT_REPOSITORY_URL') ? SNAPSHOT_REPOSITORY_URL
            : "http://10.2.53.247:8081/nexus/content/repositories/snapshots/"
}
// NEXUS_USERNAME等变量在我们主项目的gradle.properties中可以找到
def getRepositoryUsername() {
    return hasProperty('NEXUS_USERNAME') ? NEXUS_USERNAME : ""
}

def getRepositoryPassword() {
    return hasProperty('NEXUS_PASSWORD') ? NEXUS_PASSWORD : ""
}
// 根据我们在likelib下gradle.properties中声明的版本名称,来分辨是Release版本还是 snapshots版本
def isReleaseBuild() {
    return !VERSION_NAME.contains("SNAPSHOT")
}

//"afterEvaluate是什么鸟？你可以理解为在配置阶段要结束，项目评估完会走到这一步。" 引用自http://jiajixin.cn/2015/08/07/gradle-android/
afterEvaluate { project ->
    // 我们声明我们要执行的上传到maven的task
    uploadArchives {
        repositories {
            mavenDeployer {
                beforeDeployment { MavenDeployment deployment -> signing.signPom(deployment) }
                // 我们类比下compile com.squareup.okhttp:okhttp:2.7.0
                // artifactId 对应com.squareup.okhttp; groupId 对应okhttp;version对应2.7.0
                // 这样就类似坐标的方式定位到了制定的库文件
                pom.artifactId = POM_ARTIFACT_ID
                pom.groupId = POM_GROUP_ID
                pom.version = VERSION_NAME

                // 授权验证,这里也就是你登陆搭建的私服服务器时候的用户名\密码
                repository(url: mavenRepositoryUrl) {
                    authentication(userName: getRepositoryUsername(), password: getRepositoryPassword())
                }

            }
        }
    }

    // 进行数字签名
    signing {
        required { isReleaseBuild() && gradle.taskGraph.hasTask("uploadArchives") }
        sign configurations.archives
    }

    // type显示指定任务类型或任务, 这里指定要执行Javadoc这个task,这个task在gradle中已经定义
    task androidJavadocs(type: Javadoc) {
        // 设置源码所在的位置
        source = android.sourceSets.main.java.sourceFiles
    }

    // 生成javadoc.jar
    task androidJavadocsJar(type: Jar) {
        // 指定文档名称
        classifier = 'javadoc'
        from androidJavadocs.destinationDir
    }

    // 生成sources.jar
    task androidSourcesJar(type: Jar) {
        classifier = 'sources'
        from android.sourceSets.main.java.sourceFiles
    }

    // 产生相关配置文件的任务
    artifacts {
        archives androidSourcesJar
        archives androidJavadocsJar
    }
}


```
#### 在library目录添加gradle.properties文件

文件内容如下：

```

# properties for maven2 repository
# nexus服务器登陆时候的用户名/密码
NEXUS_USERNAME=admin
NEXUS_PASSWORD=admin123
# 在POM文件中使用的group ID
POM_GROUP_ID=com.gtv.library


#Maven仓库的URL
RELEASE_REPOSITORY_URL=http://10.2.53.247:8081/nexus/content/repositories/releases/
SNAPSHOT_REPOSITORY_URL=http://10.2.53.247:8081/nexus/content/repositories/snapshots/

# 库名称
POM_NAME=gtv-lib-paging
# artifactId
POM_ARTIFACT_ID=paging
# 库的打包格式为aar, 常见的还有jar
POM_PACKAGING=aar
# 库的描述,说明他是干啥的
POM_DESCRIPTION=paging
# 要发布的版本好,snapshots 版本可以使用格式 1.0.0-SNAPSHOT
VERSION_NAME=1.0.1

```

## 使用library

#### 根目录build.gradle 配置

```
buildscript {

    repositories {
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/releases/'}
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/snapshots/'}
        google()
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.4'


        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/releases/'}
        maven{ url 'http://10.2.53.247:8081/nexus/content/repositories/snapshots/'}
        google()
        jcenter()
    }
}

```


#### 以上面例子中的paging库为例，在app build.gradle中配置

```
implementation 'com.gtv.library:paging:1.0.1'

```


## 总结

有关一些细致的配置可以看上面的各个配置文件，注释还是写的比较详细的。
