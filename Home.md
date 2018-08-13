# 实习期所用指令及其含义
### git clone                                                 # clone远程仓库
### git init                                                  # 初始化本地git仓库（创建新仓库）
### git config --global user.name "xxx"                       # 配置用户名
### git config --global user.email "xxx@xxx.com"              # 配置邮件
### git commit -m 'xxx'                                       # 提交
### git commit --amend -m 'xxx'                               # 合并上一次提交（用于反复修改）
### git log                                                   # 显示提交日志
### git diff HEAD^                                            # 比较与上一个版本的差异
### git push origin master                                    # 将当前分支push到远程master分支
### git pull origin master                                    # 获取远程分支master并merge到当前分支
# 所遇问题
###在提交代码时发生冲突，原因是本地的代码库更新落后于提交，在你提交前，已经有人提交过，这个时候应该将自己的代码保存一个副本，并将本地库pull，再比较然后提交