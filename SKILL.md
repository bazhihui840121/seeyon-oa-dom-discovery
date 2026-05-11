---
name: seeyon-oa-dom-discovery
description: 用于检查和自动化致远 OA / Seeyon OA 的 CAP4 浏览器表单，识别可靠 DOM 元素、iframe 上下文、明细表单元格、部门/人员选择弹窗、附件上传控件和工具栏按钮。适用于 Codex 需要为致远 OA 表单、CAP4 控件、layui-layer 弹窗、selectpeople.do 部门/人员选择器、动态明细表或 Playwright 浏览器自动化确定、验证、稳定选择器的场景。
---

# 致远 OA DOM 元素识别

使用本 skill 时，目标不是“猜一个选择器”，而是通过浏览器真实 DOM、iframe、CAP4 控件结构和回填结果，找到可验证、可复用、尽量稳定的自动化定位方式。

详细方法、代码模板和资料来源见：`references/dom-element-methods.md`。

## 基本流程

1. 优先从用户能看到的元素入手：按钮文字、字段标签、占位符、标题、角色、表头文字。
2. 如果页面是致远 OA / CAP4 表单，必须遍历 `page.frames`，在每个 frame 内探测 DOM。不要默认表单一定在主页面。
3. 所有候选元素都要先做可见性过滤：`display` 不能是 `none`，`visibility` 不能是 `hidden`，`getBoundingClientRect()` 的宽高必须大于 0。
4. 优先使用语义结构，不优先使用坐标：
   - 普通字段：先找字段标签，再找相邻内容单元格或 CAP4 包裹组件。
   - 明细表：先用稳定表头定位表格，再按表头计算列号，按序号计算行号。
   - 工具栏按钮：先用按钮可见文字定位，临时加 `data-*` 标记，再用 Playwright 真实点击。
   - 部门/人员选择：必须点击目标单元格里的实际图标，不能点单元格空白区域。
5. 对 CAP4 输入框写值时，优先使用原生 value setter，并触发 `input`、`change`、`focusout`、`blur`。如果直接写 DOM 不生效，再点击单元格并用键盘输入。
6. 部门/人员选择弹窗只操作最新、最上层、可见的 `layui-layer-iframe` 或 `selectpeople.do` iframe。选择左侧结果后，优先调用弹窗自身的 `selectOne()`，验证 `#List3`，再点确定。
7. 每一步操作后都必须回到原表单验证。点击成功不代表业务成功。要回读单元格、字段值、选中 class、附件文件名或明细行数。
8. 日志应记录：选中的 selector、frame URL、可见文本、class、矩形坐标、操作前后状态、校验结果、失败原因。

## 选择器优先级

按以下顺序选择定位方式：

1. Playwright 的用户可感知定位：role、text、label、placeholder、title、test id。
2. OA 稳定标签加相对遍历：例如精确标签单元格到相邻字段。
3. 明细表表头定位：表格包含 `资产名称`、`资产规格型号`、`存放地点`；列号来自表头；行号来自序号。
4. CAP4 局部组件类名：例如 `.cap4-field-choose`、`.cap4-people`、`input.is-activeInput`。
5. 弹窗内部稳定结构：例如 `#List3`、`a[id$="-anchor"]`、`a[onclick*="showList2"]`、`selectOne()`。
6. 脚本临时插入 `data-*` 标记，然后用 Playwright locator 点击。
7. 坐标点击只能作为最后兜底，并且必须确认不会点到删除、不可恢复等危险控件。行工具区不要轻易用坐标，因为新增和删除图标可能挨得很近。

## 致远 OA 常见模式

### 部门/人员选择

- 打开新选择器前，先关闭残留弹窗。
- 从目标行目标列里的图标打开选择器。
- 等待选择弹窗出现。
- 只操作最上层可见 layer iframe。
- 选部门时，用树节点 anchor 精确匹配目标部门名。
- 选人时，先点击配置好的上级部门，再输入人员姓名搜索。
- 右侧 `#List3` 必须出现目标值后，才能点 `确定`。
- 点确定后，必须验证原表单明细单元格已经回填。

### 明细表

- 不靠 id 找表格，靠表头组合找表格。
- 不把所有 `<tr>` 都当数据行，数据行要根据序号列识别。
- `插入行` 要用 Playwright 真实点击。CAP4 有时会忽略纯 JS 派发的 click 事件。
- 如果行数无法继续增加，只有在用户明确接受时，才允许部分填报，并在日志中写 `partial_fill`。
- 不要点行左侧坐标兜底，因为新增和删除图标可能重叠或位置接近。

### 附件上传

- 通过附件标签文字定位上传控件。
- 优先走原生 file chooser 或 `input[type=file]`。
- 如果 OA 打开文件上传 iframe，则进入该 iframe 设置文件。
- 上传后必须验证对应标签附近出现所有目标文件名。

## 安全规则

- 遇到包含 `该操作不能恢复`、`删除`、`不可恢复` 的确认框，不要点 `确定`，应点 `取消`。
- 必填字段校验失败时，不继续上传附件或发送，除非用户明确接受部分完成。
- 用户说明 OA 资源里已经配置默认值时，脚本不要覆盖。例如 `是否经会议审定` 默认值由 OA 控制时，应保留默认值。
- 失败时保持浏览器打开，并输出结构化 JSON 日志，方便定位失败阶段。

## 最小探测模板

遍历 frame，找包含目标明细表的 DOM：

```python
for frame in page.frames:
    try:
        result = frame.evaluate("""
        () => [...document.querySelectorAll('table')]
          .map(t => t.innerText || t.textContent || '')
          .filter(text => text.includes('资产名称') && text.includes('资产规格型号'))
        """)
    except Exception:
        continue
```

可见性判断：

```javascript
const visible = (el) => {
  if (!el) return false;
  const st = getComputedStyle(el);
  const r = el.getBoundingClientRect();
  return st.display !== 'none' && st.visibility !== 'hidden' && r.width > 0 && r.height > 0;
};
```

临时标记后真实点击：

```python
marker = f"auto-target-{int(time.time() * 1000)}"
found = frame.evaluate("""
({ marker }) => {
  const btn = [...document.querySelectorAll('button,a,span,div')]
    .find(el => (el.innerText || '').includes('插入行'));
  if (!btn) return { ok: false };
  btn.setAttribute('data-auto-target', marker);
  return { ok: true, selector: `[data-auto-target="${marker}"]` };
}
""", {"marker": marker})

if found.get("ok"):
    frame.locator(found["selector"]).click(timeout=3000, force=True)
```
