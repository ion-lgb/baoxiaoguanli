## 变更摘要

<!-- 简要说明本 PR 解决的问题或新增的功能，如有对应 Issue 请使用 Closes #xxx 关联 -->

## 变更类型

- [ ] 新功能 (`feat`)
- [ ] Bug 修复 (`fix`)
- [ ] 界面 / 交互优化 (`ui`)
- [ ] 文档更新 (`docs`)
- [ ] 代码重构 (`refactor`)
- [ ] 测试完善 (`test`)
- [ ] 构建 / CI / 仓库维护 (`build` / `ci` / `chore`)

## 验证清单

- [ ] `./gradlew assembleDebug` 编译通过
- [ ] `./gradlew test` 全部单元测试通过
- [ ] 所有金额计算严格使用 `Long`（分）及 `AmountFormatter`，未使用浮点数
- [ ] 确认未包含签名密钥、真实发票/凭证、WebDAV 凭据或本地配置文件
- [ ] 如新增第三方依赖，已更新 `THIRD_PARTY_NOTICES.md` 并确认符合 **AGPL-3.0** 协议要求
- [ ] 确认本次贡献遵循 **AGPL-3.0** 许可证
