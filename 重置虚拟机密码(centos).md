编辑“e”
光标拉到最后两行需要加入一些文字

shgb后面加入下面这一行文字"rw"

LANG=\zh_CN.UTF-8（我安装的是中文版的，也有可能你的是\en_US.utf-8）后面加下面这一行文字

"init=/bin/sh"

执行 ctrl + x

进入到这个页面之后（一开始只有上面那一行），表示初始化成功，然后依次输入

mount -o remount,rw /

passwd root

输入两次新的密码（密码不会直接显示出来）

touch /.autorelabel

exec /sbin/init
