<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. 说明</a></li>
<li><a href="#sec-2">2. 系统介绍</a></li>
<li><a href="#sec-3">2. armor的暗黑知识</a></li>
</ul>
</div>
</div>

# 说明<a id="sec-1" name="sec-1"></a>

**Welcome!**

本WIKI用于对armor库及TIPS进行说明。

# 系统介绍<a id="sec-2" name="sec-2"></a>

-   [armor目录结构](./folder)
-   [armor的通讯思路](./communications)
-   [armor库的MSS简述](./SA-and-QA)

若有新加入的Tips会继续补充。
# armor的暗黑知识<a id="sec-3" name="sec-3"></a>

*  armor的通讯思路及信息存贮简述<a id="sec-1" name="sec-1"></a>
<p>armor中的文件完全不涉及后端的模版代码，其数据来源全部通过ajax和后端交互。重要信息存贮则基于cookie，操作cookie的js为static／js/wapsite/angelcrunch.cookie.jq.c.js 文件。</p>
<p>该js文件中封装了与cookie相关的操作——例如cookie名的存储、cookie值的批量写入、cookie文件的全局配置；与业务逻辑相关的cookie操作——如判断是否登录则是去cookie中查找是否有相应记录并返回结果。</p>



