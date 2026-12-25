在学习 PowerShell 的时候对这个名字有点印象。我在终端输入命令 `git commit` 之后就进入了 vim 的界面。当时一脸懵逼，所以我决定学习一下这个东东。 

正如上文所说，安装 git 时就已经安装了 vim 了，所以就用这个吧。我定义了一个函数，这样直接在终端键入  `vim` 就可以打开 vim 了。

```
## vim
function vim
{
    & "C:\Program Files\Git\usr\bin\vim.exe" @argus
}
```

>[!warning] 警告
>结尾加上 `@argus` 不然无法打开指定文件

写下这段话是在 `2026年12月25日 12:37 AM` 
