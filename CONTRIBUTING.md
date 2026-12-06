# 贡献指南 (Contributing Guide)

感谢关注并参与 **报销管理（baoxiaoguanli）** 的开发与完善！

## 开发环境准备

1. **Android Studio**（内置 JDK 25）与 **Android SDK**（支持 API 26+）
2. 本项目使用 **Kotlin 2.3.21 + Android Gradle Plugin 9.3.0 + Gradle 9.5.0**
3. 配置环境变量并验证构建与测试：

```bash
git clone https://github.com/ion-lgb/baoxiaoguanli.git
cd baoxiaoguanli

./gradlew assembleDebug
./gradlew test
```

## 开发与提交流程

1. Fork 本仓库并从 `main` 创建特性或修复分支（如 `feat/...`、`fix/...`、`docs/...`）。
2. 遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范编写提交信息（例如 `feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`ci:`、`chore:`）。
3. 遵循项目核心工程约定：
   - **金额精度**：所有金额统一使用人民币“分”（`Long` 类型 `amountCents`）存储与计算，禁止使用浮点数；格式化与解析统一走 `AmountFormatter`。
   - **架构边界**：单 `:app` 模块、无 Hilt/Koin，通过 `AppContainer` 手动管理单例依赖；Room 3 使用 `androidx.room3.*` 包名与数组形式的 `@Relation` 参数。
   - **数据安全**：切勿提交签名密钥库、真实发票/报销凭证样本、个人 WebDAV 账号密码或本地配置。
4. 涉及导出、OCR 或 WebDAV 同步等逻辑变更时，请在 `app/src/test/java/cn/loxx/expense/` 补充对应单元测试；如新增第三方依赖，请同步更新 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 并确认与 AGPL-3.0 兼容。

## 提交 PR 前的检查清单

```bash
./gradlew assembleDebug
./gradlew test
```

## 许可证与行为准则

- 本项目基于 [GNU Affero General Public License v3.0](LICENSE) 发布，提交的贡献将默认按同一协议开源。
- 所有参与者请遵守本项目的 [行为准则 (CODE_OF_CONDUCT.md)](CODE_OF_CONDUCT.md)。
