知屿 · 全科学习（GitHub Pages / Edge PWA）

部署：
1. 将本文件夹内全部文件上传到 GitHub 仓库根目录（不要只上传 index.html）。
2. 仓库 Settings -> Pages -> Deploy from a branch，选择 main 和 /(root) 保存。
3. 等待 GitHub Pages 发布完成，打开 https://你的用户名.github.io/仓库名/ 。
4. Microsoft Edge 打开网页后，点击地址栏右侧“应用可用/安装”图标，或菜单 -> 应用 -> 将此站点安装为应用。

功能说明：
- 初中/高中/高三学习阶段切换；高三模式包含九科高频考点原创变式选择题。
- 每日练习、随机组卷、即时判分、答案解析、错题重练、记忆卡、学习计划、番茄钟、学习报告和本地备份恢复。
- 数据保存在当前浏览器 localStorage。换设备前请在“我的”页面备份。
- PWA 缓存应用外壳；首次在线打开后可在部分场景离线使用，但外部真题链接需要网络。

重要：
- 当前内置的高三题目是根据近年命题方向整理的原创变式题，不是逐字复制的官方历年真题，也不代表完整高考题库。
- 真题汇总入口：
  2026 命题特点 https://www.moe.gov.cn/jyb_xwfb/xw_zt/moe_357/2026/2026_zt08/mtbd/202606/t20260608_1439853.html
  2025 https://gaokao.eol.cn/e_html/gk/gkst/2025st.shtml
  2024 https://gaokao.eol.cn/e_html/gk/gkst/2024st.shtml
- AI 助手目前未接入生成式 AI 服务；本版本以本地学习和刷题功能为主。若要接入真正 AI，需要另配安全后端与 API 密钥，不能把密钥写进公开网页。
