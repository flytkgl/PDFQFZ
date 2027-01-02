# PDFQFZ v1.4.0 更新说明

本文档记录 `feature/default-folder-stamp` 分支相对上游 `master`（提交 `54127cb`）的全部改动，以及 2027-01-02 的实机验证结果。本文把所有内容分为「可验证事实」与「个人推测与未验证部分」两类，便于核对。

## 一、可验证事实

### 1. 版本号

1. 程序集版本与文件版本均由 `1.33.0.0` 改为 `1.4.0.0` ("AssemblyInfo.cs" 35–36)。
2. 主窗口标题由「PDF加盖骑缝章(v1.33 AI加强版)」改为「PDF加盖骑缝章(v1.4.0 AI加强版)」 ("Form1.Designer.cs" 747)。

### 2. 输出命名与默认选项

1. 文件模式与目录模式（含勾选与未勾选「保存在源文件文件夹下」两条路径）统一输出「原名_已盖章.扩展名」，加密文件的基名沿用同一规则 ("Form1.cs" 569, 572, 627, 648)。
2. 无 `config.ini` 时，程序默认进入目录模式并勾选「保存在源文件文件夹下」；`wjType` 默认值与配置缺省值均为 0 ("Form1.cs" 67, 117, 157, 176–179)。
3. 无 `config.ini` 时，印章范围默认选择「所有页加印章」，对应 `comboYz` 索引 3；`yzType` 默认值与配置缺省值均为 3 ("Form1.cs" 70, 159, 181; "Form1.Designer.cs" 210–215)。
4. 无 `config.ini` 时，叠加方式默认选择「合并」，对应 `comboDJ` 索引 1；`djType` 默认值与配置缺省值均为 1 ("Form1.cs" 71, 160, 182; "Form1.Designer.cs" 522–524)。
5. 修复加密后缀默认值判断：上游版本第 139 行误用 `fixStr.Length` 判断 `fixStr2`，现改为 `fixStr2.Length == 0` 时回退为「加密」 ("Form1.cs" 148–150)。

### 3. 界面联动与状态保留

1. 启动阶段由 `wjType` 决定「保存在源文件文件夹下」的启用态与勾选态，消除了配置中 `wjType=0` 时复选框置灰的问题 ("Form1.cs" 176–179)。
2. `Form1_Load` 末尾按该复选框的勾选态同步输出路径输入框与「选择」按钮的启用态，保证命令行启动与常规启动两种方式一致 ("Form1.cs" 331–332)。
3. 新增内存字段 `saveSourcesChecked`，用于记录目录模式下用户最后一次的勾选偏好；切入文件模式时先禁用再取消勾选以免污染记忆值，切回目录模式时恢复该偏好 ("Form1.cs" 68, 1416–1421, 1868–1886)。
4. `SaveSources` 中文件模式下两条 `Path.GetDirectoryName(pathText.Text)` 分支已移除，因为文件模式的源路径是多选文件以逗号拼接的字符串 ("Form1.cs" 1416–1441)。
5. 目录模式下拖入 PDF 文件时，程序自动切换到文件模式并同步模式字段、复选框状态与路径，避免把逗号拼接的文件路径当作目录处理 ("Form1.cs" 2058–2065)。

### 4. 配置持久化

1. `config.ini` 新增 `saveSources` 键，盖章成功后写入记忆值 `saveSourcesChecked`，因此文件模式盖章不会把目录模式的勾选偏好改写成 false ("Form1.cs" 116, 136–139, 442)。
2. `config.ini` 新增 `sourceDir` 与 `outputDir` 两键，新增的 `RememberFolders` 方法在选择源文件夹、拖拽文件夹、选择保存目录以及盖章成功后写入这两键，并且仅在目录模式下写 `sourceDir` ("Form1.cs" 356–364, 442–443, 1580, 1632, 1764, 1781, 2043)。
3. `Form1_Load` 在目录模式下按配置恢复上次源路径、PDF 列表与输出路径；文件夹选择框的初始目录优先定位到上次已存在的路径，路径不存在时才退回桌面 ("Form1.cs" 141–142, 333–352, 1567, 1619, 1755, 1772–1776)。

### 5. 生成与依赖

1. 工程文件 `PDFQFZ.csproj` 与上游 `master` 保持一致，引用 `O2S.Components.PDFRender4NET`，`HintPath` 指向 `..\..\..\..\..\Downloads\O2S.Components.PDFRender4NET.dll` ("PDFQFZ.csproj" 78–80)。
2. 实测可用的渲染库为 966,656 字节的旧版 `O2S.Components.PDFRender4NET.dll`，其内部不含评估版水印字符串与 `Quadrifoglio` 字符串；Costura.Fody 将该库嵌入单个 `PDFQFZ.exe`，因此分发时无需附带 `x86` 与 `x64` 文件夹 ("O2S.Components.PDFRender4NET.dll"; "PDFQFZ.exe"; "FodyWeavers.xml" 2)。

### 6. 实机验证结果（2027-01-02）

1. 09:03:03 生成的 `bin\Release\PDFQFZ.exe` 晚于最新源码 `Form1.cs` 的 09:01:51，二进制内检出 `sourceDir`、`outputDir`、`saveSourcesChecked` 与 `costura.o2s.components.pdfrender4net.dll.compressed`，不含 `evaluation version` 与 `Quadrifoglio` 字符串 ("PDFQFZ.exe")。
2. 启动后的默认项为目录模式、所有页加印章、合并、勾选「保存在源文件文件夹下」，输出路径输入框与「选择」按钮呈灰色禁用，预览区没有评估版红色水印 ("PDFQFZ.exe")。
3. 在独立测试目录 `bin\Release\_目录模式验证` 放入 `测试甲.pdf` 与 `测试乙.pdf` 两份样本并导入测试印章图，点击盖章后在源目录生成 `测试甲_已盖章.pdf` 与 `测试乙_已盖章.pdf`，两份文件均由 146,227 字节变为 365,936 字节，日志显示两条「盖章完成」，全程没有弹窗或报错 ("测试甲_已盖章.pdf"; "测试乙_已盖章.pdf")。
4. 目录模式切到文件模式时复选框变为灰色未勾选，切回目录模式后恢复蓝色勾选且输出路径框重新禁用；关闭并重启程序后，界面从 `config.ini` 恢复了目录模式、勾选态、上次源目录、保存目录与印章图片 ("PDFQFZ.exe"; "config.ini")。

### 7. 已知问题（本轮未改动）

1. 目录模式加载文件后点击顶部空白 PDF 下拉框，程序弹出 `CancellationTokenSource 已释放` 异常，原因是加载完成后代码释放了该对象而后续事件仍会访问它 ("Form1.cs" 1603, 1712)。
2. 重启后第一行提示文字仍为「请选择需要盖章的PDF文件(支持多选)」，而不是目录模式文案，因为启动加载直接设置下拉框索引，没有触发切换事件来刷新提示 ("Form1.cs" 333–353)。
3. 目录模式批量处理不会过滤文件名中已含 `_已盖章` 的 PDF，源目录中若保留上次输出，再次盖章会重复处理这些文件 ("Form1.cs" 340–343)。
4. 上述默认选项仅在 `config.ini` 不存在时生效；已有旧配置文件时，程序沿用配置文件中的值 ("Form1.cs" 115–160)。

## 二、个人推测与未验证部分

1. 我推测第 7 节第 1 项属于上游既有缺陷，与本次功能分支的改动无关，但没有通过对照原版程序复现来确认。
2. 本次编译由用户在 Visual Studio 中完成；我调用 `MSBuild.exe` 时被本机安全校验拦截，因此运行结论来自桌面交互实测与二进制字符串核对，而非由我亲自执行编译命令。

## Works Cited

"AssemblyInfo.cs." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\Properties\AssemblyInfo.cs`.
"config.ini." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\bin\Release\config.ini`.
"Form1.Designer.cs." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\Form1.Designer.cs`.
"Form1.cs." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\Form1.cs`.
"FodyWeavers.xml." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\FodyWeavers.xml`.
"O2S.Components.PDFRender4NET.dll." `D:\Users\18227\Downloads\新建文件夹 (2)\O2S.Components.PDFRender4NET.dll`.
"PDFQFZ.csproj." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\PDFQFZ.csproj`.
"PDFQFZ.exe." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\bin\Release\PDFQFZ.exe`.
"测试甲_已盖章.pdf." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\bin\Release\_目录模式验证\测试甲_已盖章.pdf`.
"测试乙_已盖章.pdf." `D:\Users\18227\Downloads\新建文件夹 (2)\PDFQFZ\PDFQFZ\bin\Release\_目录模式验证\测试乙_已盖章.pdf`.
