## 安装和配置相关依赖

```
sudo apt-get update
sudo apt-get install -y curl openssh-server ca-certificates


```

#### 安装smtp Servier

```

sudo apt-get install -y postfix


```

中间会弹出配置框，一路确定就可以.


## 下载gitlab安装配置

#### 下载gitlab包
[gitlab-ce_7.14.3-ce.1_amd64.deb](https://packages.gitlab.com/gitlab/gitlab-ce/packages/ubuntu/precise/gitlab-ce_7.14.3-ce.1_amd64.deb)
因为我们使用的是ubuntu14.04,使用最新的gitlab包安装会有兼容问题.


#### 安装

```
sudo dpkg -i gitlab-ce_7.14.3-ce.1_amd64.deb

```


#### gitlab配置

```
gitlab-ctl reconfigure

```
这个命令在每次修改完配置文件都需要调用一下上面的命令，配置完后服务会自动启动。


#### 修改发送邮件配置

打开配置文件

```
 vi /etc/gitlab/gitlab.rb

```
配置如下


```
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.exmail.qq.com"
gitlab_rails['smtp_port'] = 465
gitlab_rails['smtp_user_name'] = "xxxx@xx.com"
gitlab_rails['smtp_password'] = "password"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['smtp_tls'] = true
gitlab_rails['gitlab_email_from'] = 'xxxx@xx.com'
gitlab_rails['smtp_domain'] = "exmail.qq.com"

```

配置完成后执行下面的命令，配置就可以生效了

```
gitlab-ctl reconfigure

```

#### 查看日志

```
gitlab-ctl tail

```

## 启动

配置完就可以访问了，gitlab 默认监听的是80端口。打开页面后可以先注册个帐号。


> 如果自己装的话，建议使用ubuntu16.04的系统
