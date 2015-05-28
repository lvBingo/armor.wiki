  <div>
    <ul>
      <li>armor</li>
        <ul>
          <li>dist</li>
            <ul>
              <li>根据页面业务逻辑分割的文件夹</li>
            </ul>
          <li>html</li>
            <ul>
              <li>根据页面业务逻辑分割的文件夹</li>
            </ul>
          <li>static</li>
          <ul>
            <li>css</li>
            <ul>
              <li>fonts</li>
              <li>lib</li>
              <li>wapsite</li>
              <ul>
                <li>根据页面业务逻辑分割的文件夹</li>
                <li>base-css.css（armor全局css文件）</li>
                <li>*.css（其它的全局css文件）</li>
              </ul>
            </ul>
            <li>js</li>
            <ul>
              <li>lib</li>
              <ul>
                <li>jquery-1.11.1.min.js（armor全局javascript依赖库）</li>
                <li>各种第三方js组件</li>
              </ul>
              <li>wapsite</li>
              <ul>
                <li>angelcrunch.jq.c.js（armor全局javascript文件）</li>
                <li>各种根据业务逻辑分割的js组件</li>
              </ul>
            </ul>
            <li>images</li>
            <ul>
              <li>wapsite</li>
              <ul>
                <li>cssimage</li>
                <li>.image（各种在页面中直接被引用的image文件）</li>
              </ul>
            </ul>
          </ul>
        </ul>
    </ul>
</div>


# 文件夹及文件的规范说明<a id="sec-1" name="sec-1"></a>

html文件夹和dist文件夹
<div>
    <ul>
      <li>1. html文件夹和dist文件夹都存放.html的文件。</li>
      <li>2. html文件夹存放无需引用avalon javascript库的.html文件——如登录页面；和引用了avalon文件的.html文件的初稿——包含了其页面的所有样式及部分交互——没有上线的意义。</li>
      <li>3. dist文件夹存放需要引用avalon javascript库的.html文件——如列表页面。</li>
      <li>4. html与dist文件夹中的所有 命名 及 目录结构 重复的文件，皆以dist文件夹中的.html文件为准。</li>
    </ul>
</div>

static文件夹
<div>
    <ul>
      <li>1. static文件夹的子文件夹为js\css\images 三个以程序功能命名的文件夹。</li>
      <li>2. js\css\images 三个文件夹中，都包含有一级名为 wapsite 的文件夹。wapsite中存放WAP站使用的文件——与之相呼应的命名还有homesite（存放PC主站文件）、admin（存放admin站点的文件）。</li>
      <li>3. js文件命名规范为：angelcrunch(非第三方标示).app_downloadbar（模块名）.jq（文件有jquery库依赖）.c（技术团队可自定义的文件）.js</li>
    </ul>
</div>


