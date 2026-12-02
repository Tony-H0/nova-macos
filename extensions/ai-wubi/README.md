# Nova AI 五笔（macOS 实验方案）

以极点五笔 86 编码连续组句。分号指定短码边界，空格或标点提交。Tab 定位词块，数字选词。F4 可切换词频与本地 GPT-2 排序。大写英文缩写可直接混输，小写英文用反引号包围。

## 构建与测试

已在已安装 Nova 1.0.4 的 Apple Silicon Mac 上测试。当前原生打分模块使用 Nova 的 M4 CPU 后端，其他芯片尚需适配。需要 Xcode Command Line Tools、Python 3 和已安装到系统输入法目录的 Nova。该扩展是可选方案。

首次构建会下载固定版本的公开字典，并校验 SHA-256。日常输入在本机运行。

在本目录执行：

```sh
./build.sh
./tests/run.sh
bash installer/enable.sh "$PWD"
```

在 Nova 菜单中重新部署，按 F4 选择「Nova AI 五笔」。输入 `q;shsvny;gkqklwtynyghp;wdm;ytd,ltif;s;thtcwhnt.`，预期得到「我想要以整句输入以下这段话，输入法要怎么修改。」。单独输入 `udng` 可在「关怀」和「翔」之间选择。

程序读取 Nova 应用自带的 GPT-2 模型。构建时从本仓库的 `nova-schema/nova_lexicon.txt` 生成词频与字对统计。局部选词记录仅写入用户的 Nova 数据目录。空码修复为实验功能。

字典及拼音反查配置取自 [KyleBing/rime-wubi86-jidian](https://github.com/KyleBing/rime-wubi86-jidian/tree/84a20e47ea0f5844090a36713526dc927a6b6b82)，附该版本的 LICENSE-dictionary。用户词库模板为空。
