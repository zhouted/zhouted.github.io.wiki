## 安装node&npm&yarn
参考：[yarn和npm的对比](https://www.cnblogs.com/yanghj/p/11526022.html) [npm安装源淘宝镜像](https://www.jianshu.com/p/3ac0ffb36f81)
* 安装包：[node-v12.16.3-x64.msi](https://nodejs.org/dist/v12.16.3/node-v12.16.3-x64.msi)
* 安装成功打开“Node.js command prompt”执行命令行继续安装和配置：
```sh
#npm默认的安装源太慢，设为淘宝镜像
npm config set registry http://registry.npm.taobao.org/
#安装yarn
npm install yarn -g
yarn config set registry http://registry.npm.taobao.org/
#把如下命令的输出加入系统环境变量path里
yarn global bin
```
