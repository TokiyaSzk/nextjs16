# 后续步骤

恭喜您成功生成了模板！

## 完善您的模板

完善模板的后续步骤如下：

1. 填写 `template.json` 文件中的字段。
   - 确保 `helpurl` 有效非常重要，因为这是引导模板用户获取帮助的地方。
2. 更新 `README.md`。
3. 编辑 `wails.json` 并确保所有字段正确，特别是：
   - `wailsjsdir` - 生成 wailsjs 模块的路径
   - `frontend:install` - 安装前端依赖的命令
   - `frontend:build` - 构建前端的命令
4. 移除任何 `public` 或 `dist` 目录。
5. 删除此文件。

## 测试您的模板

您可以通过运行以下命令来测试您的模板：

`wails init -n test -t E:\Program\nextjs16`

### 检查清单

生成后，请执行以下测试：

- 进入新项目目录并运行 `wails build`。应该会在项目的 `build/bin` 目录中生成一个可用的二进制文件。
- 运行 `wails dev`。这会编译并运行您的应用。
  - 您应该能够看到您的应用程序在 http://localhost:34115/ 上运行

## 发布您的模板

您可以将模板发布到 Git 仓库并按如下方式使用：

`wails init -name test -t https://your/git/url`

例如：

`wails init -name test -t https://github.com/leaanthony/testtemplate`
