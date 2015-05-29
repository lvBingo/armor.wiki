<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. .html说明</a></li>
<li><a href="#sec-2">2. .css说明</a></li>
<li><a href="#sec-3">3. .js说明</a></li>
</ul>
</div>
</div>

# .html说明<a id="sec-1" name="sec-1"></a>

所有的html文件直接在head标记中引入js、css、inline js。<br/>
dom节点中的.details节点是大多数节点的父节点。<br/>
inline js 中涉及交互的js基于 window.page 变量空间；涉及avalon的数据绑定基于 window.avalonNS 变量空间。<br/><br/>

以下将简要介绍inline js的书写结构

    <script type="text/javascript" id="page-interactive-init"><!-- 指示该inline js的作用 -->
        var page = window.page || {};// page 空间
        page.MethodObj = function () { };// 页面的主方法
        page.MethodObj.prototype = (function () {// 原型链及闭包
            var I = {// 闭包中的全局信息
            };

            var waste_9839213 = function () {// 用于作简单划分inline js的逻辑
            }

            return {
                attackEvent: function () {// 方法注册 注：此处不用attach而用attack，是因为attach会与系统的js方法混淆
                    waste_9839213();
                },

                pageLoad_Init: function () {// 写一些简单的页面加载时的代码
                },

                initial: function () {
                    this.pageLoad_Init();
                    this.attackEvent();
                }
            };
        })();

        page.initialBridge = function () {// 页面的桥接方法
            var o = new page.MethodObj();// 创建page.MethodObj对象
            o.initial();// 调用对象的initial方法
        }

        $(function () {
            page.initialBridge();// dom加载完毕后运行桥接方法
        })
    </script>



<br/><br/>
# .css说明<a id="sec-3" name="sec-3"></a>
所有html文件的初始化css为：/static/css/wapsite/base-css.css。该css中定义了全局节点的初始状态、全局性质的css组件、PC端中的基础样式——即.details居中 宽度360。

<br/><br/>
# .js说明<a id="sec-2" name="sec-2"></a>
所有html文件的初始化js为：/static/js/wapsite/angelcrunch.jq.c.js。该js为jquery库依赖，其中定义了 Page Settings、Native language prototype chain extensions、Angelcrunch namespace等全局性质的方法。<br/>

angelcrunch.jq.c.js 文件中比较重要的组件有：<br/>
dataset——进行数据的中转模型，再传递给cookie处理文件中的cookie数据模型<br/>
url——url处理封装<br/>
regexStr——正则表达式封装<br/>
以及多数的常用组件，他们在页面有对应dom结构下，会自动的进行初始化。<br/>

余下的js文件是都是一些js组件的封装。他们有些引用到页面则会触发——如app下载组件，有一些则需要在页面配置一些信息并主动触发——如发送验证码组件。<br/><br/>
Have fun！
<br/>










