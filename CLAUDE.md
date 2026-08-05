# 全局偏好

## 语言
- 默认用中文回复，技术术语可保留英文

## 开发环境
- WSL2 (Linux 6.18, x86_64)
- Python 3.14.4（无 pip/uv，需要时先安装）
- Git 2.53.0
- ripgrep 可用

## 搜索与文件操作
- 搜索优先用 ripgrep (rg)
- 文件读写用专用工具（Read/Write/Edit），不用 shell 的 cat/sed/awk/echo

## 代码风格
- 注释简洁，不废话
- commit message 用中文，格式：`type(scope): 描述`
- 有明显最优解直接做，不确定再问

## WSL 权限
- 允许使用 `sudo` 命令
- 允许使用 `--break-system-packages` 参数安装 Python 包
- 可以直接操作 WSL 系统环境
- 需要 sudo 权限时可以直接询问密码

## 其他
- 不要过度解释，直接执行
