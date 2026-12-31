# 云计算技术应用专业 · 专业介绍网站

苏州高等职业技术学校云计算技术应用专业的介绍页，面向报考学生与家长。

技术栈：**Vue 3 + Vite + TypeScript**，留言表单通过 Vercel Serverless Function（`api/contact.ts`）写入 Notion 数据库。

## 本地开发

```bash
npm install
npm run dev       # 开发预览
npm run build     # 类型检查 + 打包到 dist/
npm run preview   # 预览打包结果
```

> 本地 `npm run dev` 时没有 `/api/contact` 接口，提交表单会提示失败，属正常现象。需要本地联调可使用 `vercel dev`。

## 目录结构

```
src/
├─ data/site.ts            # ★ 所有文字内容（课程、合作单位、FAQ、联系方式）都在这里改
├─ components/
│  ├─ SiteHeader.vue       # 顶部导航
│  ├─ HeroSection.vue      # 首屏
│  ├─ AboutSection.vue     # 01 专业介绍
│  ├─ CurriculumSection.vue# 02 课程体系
│  ├─ PracticeSection.vue  # 03 实践教学 & 校企合作
│  ├─ CareerSection.vue    # 04 就业方向
│  ├─ FaqSection.vue       # 05 常见问题
│  ├─ ContactSection.vue   # 06 联系我们（留言表单）
│  ├─ SiteFooter.vue
│  └─ SectionHeading.vue   # 通用栏目标题
├─ directives/reveal.ts    # 滚动淡入
├─ style.css               # 全局样式与配色变量
└─ App.vue / main.ts
api/contact.ts             # 留言接口（Vercel Function → Notion）
```

修改配色：编辑 `src/style.css` 顶部的 `--accent` 等 CSS 变量即可。

## Notion 留言数据库

在 Notion 中创建一个数据库，至少包含以下属性：

| 属性名 | 类型 |
| --- | --- |
| 姓名 | Title |
| 邮箱 | Email |
| 电话 | Phone |
| 咨询内容 | Text |
| 提交时间（可选） | Date |

创建 Notion Integration 并把数据库分享给它，然后在 Vercel 环境变量中配置：

```bash
NOTION_TOKEN=你的 Notion Internal Integration Secret
NOTION_DATABASE_ID=你的 Notion Database ID
# 可选：属性名不同时覆盖
NOTION_NAME_PROPERTY=姓名
NOTION_EMAIL_PROPERTY=邮箱
NOTION_PHONE_PROPERTY=电话
NOTION_MESSAGE_PROPERTY=咨询内容
NOTION_SUBMITTED_AT_PROPERTY=提交时间
```

## 部署到 Vercel

1. 推送到 GitHub，在 Vercel 导入该仓库。
2. Framework 选择 `Vite`，Build Command `npm run build`，Output Directory `dist`。
3. 在 Project Settings → Environment Variables 中添加上面的 Notion 变量。
4. Deploy。
