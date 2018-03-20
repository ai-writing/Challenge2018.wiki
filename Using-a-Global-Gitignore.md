## 简介

配置一个全局的 gitignore 文件，可以避免一些系统中的文件（如 Mac 下的 .DS_Store、Windows 下的 thumbs.db）被包含到 git 版本控制中。

GitHub 提供了适用 Linux、Windows、macOS 的 gitignore 文件，可以在 https://github.com/github/gitignore/tree/master/Global 找到。

## 配置

1. 检查全局 gitignore 是否已经被配置过：
```
git config --get core.excludesfile
```

2. 如果这里显示了一个文件路径，可以直接编辑。如果没有，请参考以下命令，`.gitignore_global` 文件会被建立在用户文件夹下：

   - Mac/Linux/Windows git bash:
   ```
   touch ~/.gitignore_global
   git config --global core.excludesfile '~/.gitignore_global'
   ```
   请编辑 `~/.gitignore_global` 文件，粘贴适合你的系统的 gitignore 文件，可以参考本页上方的链接。
   - Windows cmd:
   ```
   echo > %USERPROFILE%\.gitignore_global
   git config --global core.excludesfile "%USERPROFILE%\.gitignore_global"
   ```
   请编辑 `用户文件夹/.gitignore_global` 文件，粘贴适合你的系统的 gitignore 文件，可以参考本页上方的链接。