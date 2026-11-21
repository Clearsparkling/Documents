## VitePlus Conf

[VitePlus offcialDocument Setup](https://viteplus.dev/guide/env?utm_source=chatgpt.com#setup)

将该行添加到您的 PowerShell `$PROFILE` 末尾，即可在新的 shell 中自动应用。此操作不需要提升的权限。

```powershell
. "$env:APPDATA\vite-plus\env.ps1"
```

如果配置文件尚不存在，请创建该配置文件：

```powershell
if (-not (Test-Path $PROFILE)) { New-Item $PROFILE -Force }
```

打开配置文件以进行编辑：

```powershell
Invoke-Item $PROFILE
```



## Fnm Conf

[Fnm offcialDocument Shell-setup](https://github.com/Schniz/fnm?tab=readme-ov-file#shell-setup)

使用winget获取fnm

```powershell
winget install Schniz.fnm
```

Shell setup

将以下内容添加到您的配置文件末尾：

```powershell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
```

> [!NOTE]
>
> 如配置文件路径中有中文 请将以上内容更改为如下内容

```powershell
$previousEncoding = [Console]::OutputEncoding
try {
    [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
    fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
} finally {
    [Console]::OutputEncoding = $previousEncoding
}
```

要创建配置文件，可以在 PowerShell 中运行以下命令：

```powershell
if (-not (Test-Path $profile)) { New-Item $profile -Force }
```

要编辑配置文件，请在 PowerShell 中运行以下命令：

```powershell
Invoke-Item $profile
```

