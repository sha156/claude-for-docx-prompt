# claude-for-docx-prompt
 生成 .docx 报告时，使用 python-docx，严格遵循以下格式参数：

  【页面设置】
  - 页边距：上下 2.54cm，左右 3.17cm（Word 默认值，section.top_margin = Cm(2.54)）

  【字体规范】
  - 正文中文：宋体 (SimSun)，西文：Times New Roman，10.5pt，1.5倍行距
    run.font.name = '宋体'
    run._element.rPr.rFonts.set(qn('w:eastAsia'), '宋体')
  - 一级标题：黑体 (SimHei)，16pt，加粗，居中
  - 二级标题：黑体 (SimHei)，14pt，加粗
  - 三级标题：黑体 (SimHei)，12pt，加粗
  - 代码块：Courier New，9pt，单倍行距，灰色底纹
    run.font.name = 'Courier New'
    run.font.size = Pt(9)
    p.paragraph_format.space_before = Pt(2)
    p.paragraph_format.space_after = Pt(2)
  - 图注：宋体，9pt，居中，斜体，灰色 RGB(100,100,100)

  【表格规范】
  - 全部使用 Table Grid 样式
  - 表头加粗居中，背景色 D9E2F3
  - 数据单元格居中，10pt
  - 表格前后各空一行

  【截图插入】
  - 宽度固定 5.5 Inches (约14cm)
  - 图片段落居中对齐
  - 图片下方紧跟图注（格式见上文）
  - 命名规则：exp{实验号}_{内容}.png（如 exp1_jps.png）

  【报告结构（每个实验）】
  1. 封面（标题 + 信息表）
  2. 一、实验目的
  3. 二、实验平台
  4. 三、实验步骤与内容（配截图，占60%篇幅）
  5. 四、核心代码展示
  6. 五、遇到的问题与解决（2-3个真实问题）
  7. 六、实验心得（200-300字）

  【代码展示规则】
  - 只展示核心方法，不要粘贴完整文件
  - 代码块加边框或底纹区分
  - 代码前后注明文件名，如【代码1-1 HDFSApi.java】

  不要使用默认样式。所有格式参数用 python-docx 的 Pt, Cm, RGBColor 显式设置。
