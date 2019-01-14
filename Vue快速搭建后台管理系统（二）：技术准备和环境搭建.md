**如果你只是想简单的使用，你可以不必要了解每一个技术点，可以直接按照要求修改模板就可以使用，大部分场景的案例，在demo中都有介绍。但每一种场景及用法我都会在其他地方做讲解，如果你想真正的吸收，那么一些基础的技术准备是需要的。不然暴露了一个问题，会让你找不到北。**
## 一、技术准备
1. vue、vuex、vue-router、element-ui
2. webpack、commonjs
3. nodejs、koa2、npm、pm2、winston
4. axios、request-promise

**如果这些都准备好了，那你可以去gitHub拉取代码，README.md里面有启动的介绍，如果还有欠缺，可以去对应的官网补充点能量，也可以查看我的博客，在github每个项目的wiki会陆续推出，个人网站正在搭建中，也可以通过qq群和大家一起进行讨论。**

## 二、环境搭建-开发环境搭建
1. 启动文件server.js通过实时编译进行es6语法解析。
2. 2、我不在累述项目结构和文件结构。首先，开发环境使用webpack进行编译打包。但是服务的启动并没有采用webpack-dev-server，而是通过koa的中间件koa-webpack-middleware，middleware，借助node服务进行的热重载。
3. webpack的配置项进行了拆分，根据src/layout/..的文件作为入口。分别读取打包，多入口多输出的形式。在一些大应用场景可以使用到。
4. 目前webpack还是采用的@3x，未升级到webpack@4x，升级会引起大量文件结构改造。后续会陆续补上。
5. webpack的基本构建可以去参考我的其他博客，后面我只会提及用到了哪些技术点。

