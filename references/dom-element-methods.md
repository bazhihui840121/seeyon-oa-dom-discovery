# 致远 OA DOM 元素提取方法详解

本文档说明如何在致远 OA / Seeyon OA 的 CAP4 页面中识别浏览器元素，并把这些元素转化为可靠的自动化定位方式。

## 1. 先从浏览器真实页面理解 DOM

Chrome DevTools 的 Inspect 模式可以通过鼠标悬停和点击，把页面上的可见元素映射到 Elements 面板里的 DOM 节点。Elements 面板用于查看和编辑 DOM、样式、属性和节点结构。人工确认元素结构时，优先用这个方式判断：

- 元素是否在 iframe 中；
- 可见文字和真实 DOM 文字是否一致；
- 点击目标是按钮本身、图标、还是外层容器；
- 控件是否有隐藏 input；
- 弹窗是否残留多个 layer。

资料来源：

[Chrome DevTools Inspect mode](https://developer.chrome.com/docs/devtools/inspect-mode)

[Chrome DevTools DOM guide](https://developer.chrome.com/docs/devtools/dom?authuser=01&hl=en)

## 2. 优先使用 Playwright 定位器，复杂 CAP4 控件再用 DOM 脚本

Playwright 推荐优先使用用户视角的定位器，例如 role、text、label、placeholder、title、test id。这些定位器会在每次操作时重新解析元素，对动态重渲染页面更稳。

但是致远 OA 的 CAP4 控件常见问题是：

- id 是动态生成的；
- 可见字段和真实 input 分离；
- 图标和文字被多层 span/div 包裹；
- 弹窗位于嵌套 iframe；
- 明细表列没有稳定字段名属性。

所以实际策略是：

1. 普通按钮、菜单、简单文本优先用 Playwright locator。
2. CAP4 表单字段、明细表、选人选部门、附件控件，用 `frame.evaluate()` 执行 DOM 探测脚本。
3. 找到目标后临时加 `data-*` 标记，再交给 Playwright 做真实点击。

资料来源：

[Playwright Locators](https://playwright.dev/docs/locators)

[Playwright Locator API](https://playwright.dev/docs/api/class-locator)

## 3. 必须先解决 iframe 上下文

致远 OA 经常把菜单、表单、附件上传、选人选部门弹窗放在 iframe 中。Playwright 文档说明，一个 page 可以包含多个 frame，与 iframe 内元素交互时需要先进入对应 frame。

实操规则：

1. 遍历 `page.frames`。
2. 在每个 frame 中读取 body 文本或执行小脚本。
3. 找到包含目标标签、表头、弹窗文字的 frame。
4. 弹窗类 iframe 要按 z-index 找最上层可见弹窗，避免操作到背后的旧弹窗。

示例：

```python
for frame in page.frames:
    try:
        body = frame.inner_text("body", timeout=500)
    except Exception:
        continue
    if "请选择" in body or "人员名称" in body:
        # 可能是 selectpeople.do / layui-layer 选择弹窗
```

弹窗 iframe 识别：

```javascript
const frames = [...document.querySelectorAll('iframe[id^="layui-layer-iframe"], iframe')]
  .filter(f => /selectpeople\.do/i.test(f.src || '') || f.closest('.layui-layer'))
  .sort((a, b) => Number(getComputedStyle(b.closest('.layui-layer')).zIndex || 0)
              - Number(getComputedStyle(a.closest('.layui-layer')).zIndex || 0));
```

资料来源：

[Playwright Frames](https://playwright.dev/docs/frames)

## 4. 明确定义“可见元素”

DOM 中经常有隐藏模板、旧弹窗、不可见 input。只用 `querySelector()` 找到元素不够，必须过滤可见性。

MDN 说明 `querySelector()` 返回匹配 CSS selector 的第一个元素；`getBoundingClientRect()` 返回元素相对于视口的位置和尺寸。结合 computed style 与矩形尺寸，可以过滤掉隐藏元素。

常用可见性函数：

```javascript
const norm = (s) => (s || '').replace(/\s+/g, '').trim();
const visible = (el) => {
  if (!el) return false;
  const st = getComputedStyle(el);
  const r = el.getBoundingClientRect();
  return st.display !== 'none' && st.visibility !== 'hidden' && r.width > 0 && r.height > 0;
};
```

资料来源：

[MDN Document.querySelector](https://developer.mozilla.org/docs/Web/API/Document/querySelector)

[MDN Element.getBoundingClientRect](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)

## 5. 明细表按“表头 + 行号”定位

不要硬编码第几列。CAP4 明细表可能多一列图标列，或者第一列为空。可靠方式是：

1. 找一个可见 table；
2. 这个 table 必须包含稳定表头，例如 `资产名称`、`资产规格型号`、`存放地点`；
3. 找到 header row；
4. 归一化表头文本，计算目标列索引；
5. 用序号列识别数据行；
6. 用 `row_index` 定位第几条资产。

示例：

```javascript
const headers = [...headerRow.children].map(c => norm(c.innerText || c.textContent || ''));
const idx = headers.findIndex(h => h === norm(label));
const dataRows = [...table.querySelectorAll('tr')].filter((tr) => {
  if (tr === headerRow) return false;
  const cells = [...tr.children];
  const first = norm(cells[0]?.innerText || cells[0]?.textContent || '');
  const rowText = norm(tr.innerText || tr.textContent || '');
  return cells.length >= headers.length - 1 && (/^\d+$/.test(first) || /^\d+/.test(rowText));
});
const cell = dataRows[rowIndex - 1] ? [...dataRows[rowIndex - 1].children][idx] : null;
```

## 6. CAP4 输入框要触发原生 setter 和事件

CAP4 控件可能由 Vue 或类似框架维护状态。只执行 `input.value = "xxx"`，页面看起来有值，但业务状态可能没更新。

推荐方式：

```javascript
const setNativeValue = (input, value) => {
  const tag = (input.tagName || '').toUpperCase();
  const proto = tag === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
  const setter = Object.getOwnPropertyDescriptor(proto, 'value')?.set;
  if (setter) setter.call(input, value);
  else input.value = value;
  input.setAttribute('value', value);
  input.dispatchEvent(new InputEvent('input', { bubbles: true, inputType: 'insertText', data: value }));
  input.dispatchEvent(new Event('change', { bubbles: true }));
  input.dispatchEvent(new Event('focusout', { bubbles: true }));
  input.dispatchEvent(new Event('blur', { bubbles: true }));
};
```

如果这种方式不生效，再点击单元格，用键盘 `Control+A`、输入、`Tab` 提交。写完必须回读单元格验证。

## 7. 选部门/选人必须点图标，不点空白区域

`使用部室` 和 `使用人` 的单元格里，空白区域通常只是焦点区域；真正打开弹窗的是单元格右侧的小图标。

定位方式：

- 部门：在目标 cell 内找 `.cap4-field-choose`、`field-choose`、picker/icon 类名。
- 人员：在目标 cell 内找 `.cap4-people`、people picker/icon 类名。
- 候选元素必须在目标单元格内，且靠右侧。

不要通过全局找第一个人形图标，因为明细表每一行都有一个。

## 8. 部门/人员弹窗的操作顺序

致远 OA 的选择弹窗通常是 layui layer iframe，页面可能是 `selectpeople.do`。

选部门流程：

1. 点击明细表目标行 `使用部室` 图标。
2. 等待弹窗 iframe 出现。
3. 只选最上层可见 iframe。
4. 在部门树中找 `a[id$="-anchor"]` 或 `a[onclick*="showList2"]`。
5. 精确匹配目标部门，例如 `樊家夭支行HL`。
6. 点击目标节点。
7. 调用弹窗自身 `contentWindow.selectOne()`，或者点击右箭头。
8. 验证右侧 `#List3` 出现目标部门。
9. 点击 `确定`。
10. 回到原表单验证 cell 回填成功。

选人流程：

1. 点击明细表目标行 `使用人` 图标。
2. 在弹窗中先点击上级搜索范围，例如 `和林格尔支行`。
3. 在 `人员名称` 输入框输入姓名。
4. 点击放大镜或回车搜索。
5. 选中搜索结果中的目标人员。
6. 调用 `selectOne()` 或点击右箭头。
7. 验证 `#List3` 出现目标人员。
8. 点击 `确定`。
9. 回到原表单验证 cell 回填成功。

## 9. CAP4 工具栏按钮要真实点击

CAP4 对纯 JS 派发的 mouse/click 事件有时不会完整响应。Playwright 的点击会做 actionability 检查，例如元素是否可见、稳定、可接收事件、是否启用。

推荐模式：

1. DOM 脚本按可见文字找到按钮，例如 `插入行`。
2. 给按钮加临时 `data-*` 标记。
3. 用 Playwright locator 点击该标记。
4. 点击后验证行数是否增加。

示例：

```python
marker = f"auto-insert-row-{int(time.time() * 1000)}"
found = frame.evaluate("""
({ marker }) => {
  const norm = s => (s || '').replace(/\\s+/g, '').trim();
  const visible = el => {
    const st = getComputedStyle(el);
    const r = el.getBoundingClientRect();
    return st.display !== 'none' && st.visibility !== 'hidden' && r.width > 0 && r.height > 0;
  };
  const btn = [...document.querySelectorAll('button,a,span,div,input[type="button"]')]
    .find(el => visible(el) && norm((el.textContent || '') + (el.value || '') + (el.title || '')).includes('插入行'));
  if (!btn) return { ok: false };
  btn.setAttribute('data-auto-insert-row-id', marker);
  return { ok: true, selector: `[data-auto-insert-row-id="${marker}"]` };
}
""", {"marker": marker})

if found.get("ok"):
    frame.locator(found["selector"]).click(timeout=3000, force=True)
```

资料来源：

[Playwright Auto-waiting and actionability](https://playwright.dev/docs/actionability)

## 10. 附件上传控件识别

附件控件通常有可见标签，例如 `发票及发票查验结果`、`工作请示单`、`其他附件`。

定位顺序：

1. 找标签文字。
2. 在标签附近找上传图标、可点击容器或 `input[type=file]`。
3. 如果触发原生 file chooser，则用 Playwright `expect_file_chooser`。
4. 如果 OA 打开上传 iframe，则在上传 iframe 内找 `input[type=file]`。
5. 上传后点击确认。
6. 回到原表单，验证文件名可见。

## 11. 每一步都要有回填校验

自动化不要只记录“我点了”。要记录“业务状态已经改变”。

常见校验：

- 文本字段：读取 visible input、active input 或 cell 文本。
- 部门/人员：读取原明细表单元格。
- 单选/复选：检查 class 是否包含选中状态，或 input 是否 checked。
- 附件：检查目标文件名是否显示。
- 插入行：检查数据行数量是否增加。

日志建议包含：

- `ok`
- `stage`
- `selector`
- `frame_url`
- `chosen text/class/id`
- `rect`
- `before`
- `after`
- `verification`
- `reason`

## 12. 调试清单

找不到元素或点击无效时，按这个顺序排查：

1. 是否在 iframe 里。
2. 是否点到了隐藏模板或旧弹窗。
3. 可见文字是否被空白、换行、全角冒号影响，需要 normalize。
4. 是否需要点击图标而不是单元格。
5. 是否需要真实 Playwright 点击，而不是 JS 事件。
6. 写值后是否触发了 `input/change/focusout/blur`。
7. 选择弹窗是否操作的是最上层 iframe。
8. 是否有危险确认框弹出，应自动取消。
9. 是否有回填校验，而不是仅凭点击结果继续。

## 13. 本次资产列支自动化的经验

- `是否经会议审定` 由 OA 资源默认值控制，脚本不再覆盖。
- `是否还借款` 仍由脚本选择 `否`。
- `使用部室` 和 `使用人` 必须点击 cell 内小图标。
- 使用人搜索要先点上级目录 `和林格尔支行`，否则登录部门焦点可能导致搜不到人。
- 明细表行数增加必须真实点击工具栏 `插入行`。
- 纯 JS click 可能导致 CAP4 没响应或只刷新不增行。
- 坐标点击行左侧工具区有风险，可能误触删除并弹出 `该操作不能恢复`。
- 批量导入最终采用“自动增行 + 逐行直接填写”的方式，比 OA 的 `导入数据` 更可控。
