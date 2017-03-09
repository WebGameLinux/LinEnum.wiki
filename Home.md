#### inEnum
> 脚本化的linux本地枚举和权限提升检测

隐私访问：判断当前用户是否能不使用密码执行sudo访问;能否访问root用户的home目录。
系统信息：主机名，网络信息，当前IP等。
用户信息：当前用户，列出所有用户的uid/gid信息，列出root用户，检查密码hash是否保存在/etc/passwd。
内核和发行版详细信息
Git clone https://github.com/rebootuser/LinEnum.git

> 完成下载之后，你就可以在终端中通过键入./LinEnum.sh来运行它。之后它将转储所有获取的数据和系统详细信息.
