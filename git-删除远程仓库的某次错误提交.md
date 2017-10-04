假设你有3个commit如下：

commit 3
commit 2
commit 1
其中最后一次提交commit 3是错误的，那么可以执行：

git reset --hard HEAD~1
你会发现，HEAD is now at commit 2。

然后再使用git push --force将本次变更强行推送至服务器。这样在服务器上的最后一次错误提交也彻底消失了。

值得注意的是，这类操作比较比较危险，例如：在你的commit 3之后别人又提交了新的commit 4，那在你强制推送之后，那位仁兄的commit 4也跟着一起消失了。

----------------------------------------------------

暴力方法：
在本地把远程的master分支删除，再把reset后的分支内容给push上去

本地仓库　彻底回退到某一个版本
git reset –hard

删除远程的master分支 (注意master前有个:)
git push origin :master

重新创建远程master分支(这跟我们第１次提交本地代码库给远程仓库的命令一样吧)
git push origin master