https://www.jianshu.com/p/15fe1ff99bd2

删掉node_modules后，再重新 npm install。

还是失败的话，同时删掉 node_modules 和 package-lock.json，再重新 npm install。

还是失败的话，同时删掉 node_modules 和 package-lock.json 后，并删除缓存： **npm cache clean --force**。
