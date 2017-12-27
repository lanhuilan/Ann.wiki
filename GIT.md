## GIT
### 集中式版本控制和分布式版本控制
###  工作区（Working Directory）版本库（Repository）暂存区（stage、index）
* 工作区有一个隐藏目录.git，这个不算工作区，而是Git的版本库。
* Git的版本库里存了很多东西，其中最重要的就是称为stage（或者叫index）的暂存区，还有Git为我们自动创建的第一个分支master，以及指向master的一个指针叫HEAD。
![](https://cdn.liaoxuefeng.com/cdn/files/attachments/001384907702917346729e9afbf4127b6dfbae9207af016000/0)
![](https://cdn.liaoxuefeng.com/cdn/files/attachments/001384907720458e56751df1c474485b697575073c40ae9000/0)
![](https://cdn.liaoxuefeng.com/cdn/files/attachments/0013849077337835a877df2d26742b88dd7f56a6ace3ecf000/0)
###  远程仓库
* GitHub网站，这个网站就是提供Git仓库托管服务的，可以免费获得Git远程仓库