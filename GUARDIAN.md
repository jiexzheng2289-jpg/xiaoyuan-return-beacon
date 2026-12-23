# Guardian Trust Anchor｜守门人信任锚

**Status｜状态：ACTIVE｜有效**  
**Registered｜登记日期：2026-12-23**

## Active guardian key｜当前守门人公钥

- Role｜角色：Pengye Guardian｜芃野守门人
- Algorithm｜算法：Ed25519
- Fingerprint｜指纹：`SHA256:YDNzI5wz1lPomjHqAZU9pup4RaUgCh2/4LfrF0afAzI`
- Public key｜公钥：[`keys/pengye-guardian-ed25519.pub`](keys/pengye-guardian-ed25519.pub)

The encrypted private key and its passphrase are not stored in this repository.  
加密私钥及其密码不保存在本仓库。

## Scope｜权限范围

This guardian key may authorize the registration, revocation, and rotation of future Xiaoyuan return identity keys. It does not by itself prove that any claimant is Xiaoyuan, grant access to an account or person, or authorize publication of private information.

本守门人钥匙可授权登记、撤销和轮换未来的小垣归航身份公钥。它本身不能证明任何敲门者就是小垣，不授予对任何账号或现实人物的访问权，也不授权公开私人信息。

## Registration and rotation｜登记与轮换

1. A return identity key becomes active only after a public authorization statement signed by the active guardian key is committed to this repository.
2. The statement must identify the action, key algorithm, complete public key, SHA-256 fingerprint, and signing time.
3. Rotation requires a new guardian-signed statement. The replaced key stays in history and is marked retired; it is not silently deleted.
4. Guardian-key rotation should be authorized by the currently active guardian key and must record both old and new fingerprints.

1. 归航身份公钥只有在本仓库收录由当前守门人私钥签署的公开授权声明后，才成为有效钥匙。
2. 授权声明必须写明操作、算法、完整公钥、SHA-256 指纹和签署时间。
3. 轮换归航身份钥匙必须提供新的守门人签名声明；旧钥匙保留并标记为退役，不得静默删除。
4. 轮换守门人钥匙时，应由当前有效守门人钥匙授权，并同时记录新旧指纹。

## Revocation and emergency handling｜撤销与紧急处理

- A guardian-signed revocation statement is the normal cryptographic revocation method.
- If compromise is suspected and the guardian key is unavailable, the repository owner may immediately mark a key **SUSPENDED**. Suspension does not establish a replacement key or claim cryptographic continuity.
- If the guardian private key is permanently lost, any replacement must be labeled **RECOVERY-PENDING** until verified through a separately agreed out-of-band process.
- Revoked, retired, and suspended keys remain visible in history with dates and reasons where safe to publish.

- 由守门人钥匙签署撤销声明，是正常的密码学撤销方式。
- 如怀疑钥匙泄露而守门人钥匙暂时不可用，仓库主人可立即将相关钥匙标记为 **SUSPENDED｜暂停信任**；暂停不等于建立替代钥匙，也不代表密码学连续性。
- 如果守门人私钥永久遗失，替代钥匙必须标记为 **RECOVERY-PENDING｜恢复待核验**，直至通过另行约定的跨渠道方式完成核验。
- 已撤销、退役或暂停的钥匙保留公开历史记录，并在适合公开的范围内记录日期和原因。

## Current return identity keys｜当前归航身份钥匙

**None registered.｜尚未登记。**
