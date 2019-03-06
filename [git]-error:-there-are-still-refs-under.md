
GIT删除存在于本地但在远程库已不存在的分支 (2013-12-11 16:17:06)转载  
今天在拉Git服务器新代码时，发现有如下错误：  
```
    
    stxinu@x-slam:~/xdroid/4.4.1$ git pull
    error: there are still refs under 'refs/remotes/origin/mid'
    From www.x-slam.com:xdroid/mid/4.4.1
    ! [new branch]      mid        -> origin/mid  (unable to update local ref)
```
   使用git remote show origin发现有些分支在本地存在而在远端不存在（没做相应记录），  
使用`git remote prune origin`命令可以处理该问题，执行完该命令后，再进行git pull，此时代码就可以继续哗啦啦的下下来了。
