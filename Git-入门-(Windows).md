### 1.下载并安装 Git for Windows
* 在[Git for Windows 官网](https://git-for-windows.github.io/)下载安装包安装，默认安装即可

### 2.Git 配置
1. 设置用户名和邮箱 
    打开 Git Bash (开始菜单->所有应用->Git->Git Bash) ，输入：  
    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "email@example.com"
    git config --global push.default simple
    ```
    注意：命令中 ```Your Name``` 和 ```email@example.com``` 用你的 GitHub 用户名和邮箱代替

2. 创建 SSH Key 并添加到 GitHub  
   查考[远程仓库 - 廖雪峰的官方网站](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000/001374385852170d9c7adf13c30429b9660d0eb689dd43a000)  
    这一步很重要，不要忽略

### 3.在GitHub上创建仓库并克隆到本地
* 查考[从远程库克隆 - 廖雪峰的官方网站](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000/001375233990231ac8cf32ef1b24887a5209f83e01cb94b000)

1. 登录 GitHub，新建一个仓库  
<img src="https://raw.githubusercontent.com/Doanythings/helloguide/master/images/1.3.1.png" width=500>

2. 填写仓库的名称  
<img src="https://raw.githubusercontent.com/Doanythings/helloguide/master/images/1.3.2.png" width=500>

3. 如下图，新仓库已经创建好了。同时GitHub给出了仓库地址 (图中为：```git@github.com:gitlearn/helloworld.git```)  
<img src="https://raw.githubusercontent.com/Doanythings/helloguide/master/images/1.3.3.png" width=500>

4. 把仓库克隆到本地  
    切换bash工作目录到你要存放仓库的文件夹，如桌面
    ```bash
    cd ~/Desktop
    ```
    用 git clone 命令克隆仓库 (以下仓库地址换成你的仓库)
    ```bash
    git clone git@github.com:gitlearn/helloworld.git
    ```

### 4.修改仓库并提交


***

#### 参考资料
> [Git教程 - 廖雪峰的官方网站](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)
