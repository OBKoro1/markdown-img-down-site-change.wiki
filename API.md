### 脚本引入

下载`npm`包，引入它。

```js
const markdownImageDown = require('markdown-img-down-site-change');
```
### 初始化：`new markdownImageDown(option)`

* 参数： 

   * { Object } option

```js
const markdownImage = new markdownImageDown(option)
```
### option:

> **注意：仔细阅读，以免操作失误导致数据丢失**

初始化参数`option`包括这些属性：

* `replace_image_url`:   失效图片地址，被替换的图片地址
    * 类型：`String`
    * 默认值： `'http://ww1.sinaimg.cn/large/'`
    * 说明：脚本会搜索/替换`replace_image_url`的值，比如`a/图片名字`,`replace_image_url`：`a/`
* `new_image_url`：图片上传后的新地址
    * 类型：`String`
    *  默认值：`'https://xxx.com/目录地址/'`
    * 说明：用以替换`replace_image_url`的值，比如`b/图片名字`，`new_image_url`: `b/`
* `add_end`：在图片名字后面添加后缀添加后缀
    * 类型：`String`
    * 默认值: `''`，默认不添加后缀
    * 说明：比如github图片：`b/名字?raw=true`，`add_end`: `?raw=true`

这几个参数的使用栗子：

```js
![](http://ww1.sinaimg.cn/large/图片名字) // 失效图片
// 要替换成：
![](https://github.com/仓库名字/blob/master/weibo_img_move/图片名字?raw=true)

let option = {
  replace_image_url: 'http://ww1.sinaimg.cn/large/' // 失效地址
  new_image_url: 'https://github.com/仓库名字/blob/master/weibo_img_move/', // 图片上传的地址
  add_end: '?raw=true' // github图片地址有后缀 直接进去是仓库
}
```

* `read_markdown_src`: 要查找markdown文件的文件夹地址
    * 类型：`String`
    *  默认值：`'./source'`，查找项目下的`source`文件夹
    *  查找整个项目，`read_markdown_src`: `'./'`

* `down_img_src`: 图片下载到这个文件夹下面
    * 类型：`String`
    * 默认值: `'./markdown_img_src''`
    * 说明：没有该文件夹，会新建，有该文件夹，直接下载到该文件夹下面。

* `filter_item`: 过滤文件夹，不查找`.md`
    * 类型：`Array`
    * 默认值: `['.git']`,默认过滤`.git`文件夹。
    * 建议替换整个值。


* `copy_item_data`：备份项目的地址
    * 类型：`String`
    * 默认值：`copy_item_obkoro`，更改这个值即更换存储文件夹
    * 执行时机：在初始化(`new`)的时候即备份`read_markdown_src`的文件
    * 关闭备份: `copy_item_data`: `''`

## API:

### `markdownImage.begin(type)`: 

* 参数： 

   * { String } type
 
* 用法：

  * `markdownImage.begin(down)`下载查找到的失效图片
  * `markdownImage.begin(replace)`修复失效图片链接(`replace_image_url`)为图片的新地址(`new_image_url`)

### `markdownImage.updateOption(option)` 

option参数跟初始化(`new`)的时候一样，用于更新配置。

```js
markdownImage.updateOption({
    new_image_url: 'https://xxx.com',
})
```