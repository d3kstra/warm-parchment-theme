# Warm Parchment Theme

Two themes for IntelliJ IDEA and other JetBrains IDEs, with matching editor, Git diff and terminal colors.

**Warm Parchment** pairs an ivory page with dark ink, blue Java keywords and teal method declarations. **Warm Charcoal** uses a charcoal background, copper keywords and cool blue method declarations.

![Java color comparison. Warm Parchment on the left and Warm Charcoal on the right.](docs/colors.svg)

## Install

Requires IntelliJ Platform build **253** or later. Tested in IntelliJ IDEA 2026.3.2.

1. Download the `.jar` file under **Assets** in the [latest release](../../releases/latest).
2. Open **Settings → Plugins → ⚙ → Install Plugin from Disk…** and select the JAR. Restart the IDE if prompted.
3. In **Settings → Appearance & Behavior → Appearance**, choose **Warm Parchment** or **Warm Charcoal**. If you use a custom editor scheme, you can select the matching scheme in **Settings → Editor → Color Scheme**.

## 中文安装说明

一个插件包含浅色的 **Warm Parchment** 和深色的 **Warm Charcoal**。上图使用同一段 Java 代码展示两套编辑器配色。插件同时调整 IDE 界面、Git 差异视图和终端配色。

1. 在 [最新版本](../../releases/latest) 的 **Assets** 下下载 `.jar` 文件。
2. 打开 **设置 → 插件 → 齿轮菜单 → 从磁盘安装插件**，选择 JAR，按提示重启。
3. 在 **设置 → 外观与行为 → 外观** 中选择主题。如需单独切换编辑器配色，可在 **设置 → 编辑器 → 配色方案** 中选择同名方案。

## Build from source

The plugin contains only resources. The JSON files in [themes](themes) define the IDE interface. The XML files in [schemes](schemes) control syntax highlighting, editor and console colors. [plugin.xml](META-INF/plugin.xml) registers both pairs and lists the changes in each version.

Run the following from the repository root with `xmllint`, `zip` and `unzip` installed. The command stops if a JAR with the same name already exists.

```sh
(
  set -eu
  xmllint --noout META-INF/plugin.xml META-INF/pluginIcon.svg schemes/*.xml
  version=$(xmllint --xpath 'string(/idea-plugin/version)' META-INF/plugin.xml)
  mkdir -p dist
  target="dist/Warm-Parchment-Theme-${version}.jar"
  test ! -e "$target"
  zip -X -9 "$target" META-INF/plugin.xml \
    themes/warm-light.theme.json schemes/warm-light.xml \
    themes/warm-dark.theme.json schemes/warm-dark.xml META-INF/pluginIcon.svg
  unzip -t "$target"
)
```

## License

[MIT](LICENSE)
