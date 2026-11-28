# AI Studio 简体中文版本

基于 Gemini-Pro 1.7.6（上游 e6c4422）。内置 AIstudio-zh 3.7.6 的界面词典（MIT，zscc.in），固定上游提交 029b96a7e7dad191527812c0305b6b1e81957ab6。词典及许可证随 APK 打包。

汉化仅注入 https://aistudio.google.com 的顶层网页；不注入 Google 登录页面，不新增 JavaScript 桥接、不访问账户凭据、不联网获取汉化脚本。不修改输入框值、代码编辑器或已知聊天消息区域。为降低误改内容的风险，仅翻译明确的界面控件、标签及提示属性，部分页面正文仍可能为英文。网页更新后需重新测试选择器。

构建：JDK 21、Android SDK 37.1；运行 `bash gradlew :app:testDebugUnitTest :app:assembleDebug`。Actions 生成调试签名 APK。与官方签名不兼容时需先卸载原版（可能丢失本地数据），或另行配置正式签名。
