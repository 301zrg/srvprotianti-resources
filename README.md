# srvprotianti 公共部署资源

本仓库通过 Git LFS 保存服务端四语言完整查询卡库与独立的在线引擎环境卡池。服务端仓库是公开 fork，GitHub 的 LFS
接口拒绝向它新增这四份文件，因此资源在这个独立仓库发布。安装、云端测试和校验工具仍归
[srvprotianti 的 ops 目录](https://github.com/301zrg/srvprotianti/tree/restructure2/ops)。

## 迁机候选

`engine/1103-v7` 和 `engine/1103-v8` 分别供旧版恢复和新版预装使用。每个目录的 base-layer.json 仅包含相对 mycard/ygopro-scripts 的 5864b6f6e 的删除项和替换文件。来源为已复核的 1103 历史基础层，v8 另取 d9b3e876 的 47 份脚本。按文件名排序后对换行归一化的内容校验，随后单独叠加 specials 的 706 目录及合成 utility.lua。真实上线时间由服务端另行登记。

## 当前资源

`catalog/` 中有 `cards.zh.cdb`、`cards.en.cdb`、`cards.ja.cdb`、`cards.ko.cdb`。
中文卡库提供权威卡片类型和异画 alias；其他语言补充名称。它们与引擎的两套在线 CDB、
Lua/scripts/禁限表以及网页裁剪卡池是独立部署输入，不替代实际对战引擎资源。

`engine/1103-706/cards.cdb` 是当前正式服实际加载的 5,267 卡环境库，
2026-10-12 用户授权后保持原字节发布；大小、SHA 与部署位置见 [引擎卡池说明](engine/1103-706/README.md)。
它与四语查询库分别固定提交、分别校验；只有这份引擎 CDB 新增到 LFS，没有公开上传引擎程序、私密配置或玩家数据。

2026-10-11 首批资源与服务端 `ops/versions.json` 记录的 SHA256 和大小完全一致，
这里只发布既有卡库，不改变卡池、对局规则或使用率统计算法。

## 自动取得与验证

使用包含 `catalog-fetch` 的服务端版本，在服务端根目录执行：

下载工具及更新后的指南见 [服务端 PR #5](https://github.com/301zrg/srvprotianti/pull/5)。
合并前使用 `codex/catalog-lfs-20261011` 分支；合并后可使用包含该改动的 `restructure2`。

```bash
sudo apt-get update
sudo apt-get install -y git git-lfs python3
python3 ops/scripts/ops.py catalog-fetch \
  --destination plugins/card-catalog/databases --versions ops/versions.json
python3 ops/scripts/ops.py catalog-check \
  --catalog plugins/card-catalog/databases --versions ops/versions.json
```

工具按服务端清单中的完整 commit SHA 下载、验证四库，再写入新的目标目录。目标已存在时
拒绝覆盖：已有资源先执行 `catalog-check`；需要更换时下载到新的目录并按服务端手册切换。
替换后需要重启游戏服务，缺库期间漏掉的统计不会随重启自动回填。

## 手工拉取备用方式

先安装 `git-lfs`。使用服务端 `ops/versions.json` 的 `catalogSource.commit` 固定版本，
不要直接把浮动 `main` 当作生产部署版本。

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/301zrg/srvprotianti-resources.git
cd srvprotianti-resources
git lfs install --local
git checkout --detach REPLACE_WITH_CATALOG_SOURCE_FULL_COMMIT_SHA
git lfs pull --include='catalog/*.cdb' --exclude=''
git lfs fsck
```

GitHub 页面、Raw 链接或源码 ZIP 可能提供的是 LFS 指针；必须执行 LFS 拉取和服务端校验，
不能把几行指针文本当作 SQLite 卡库。更新资源时提交新的 LFS 对象、完整 commit 与 SHA256
并同步服务端清单，保留旧版本用于回退。

## 查卡资源 card-search/

独立于 `catalog/`（统计）和 `engine/`（对战引擎），只供服务端 `card-search` 插件使用。每个版本一个目录，发布后不可改字节：

- `modern/<版本>/`：现代四语查询库 `cards.{zh,ja,en,ko}.cdb` 与 `manifest.json`（来源、字节、SHA-256、行数、ID 并集、再分发说明）。由服务端 `ops/scripts/card_search_resources.py import-modern` 从 KoishiPro 的 `locales/<语言>/cards.cdb` 校验后生成。
- `history/<revision>/`：1103 历史展示库（四语 `cards.cdb`、`strings.conf`、`lflist.conf`、`manifest.json`）原样复制自已审核的环境发布目录，另加 `card-search.json` 记录导入时的 manifest 哈希与勘误卡统计。池内卡文以这里为准，不随现代库变化。

固定版本、字节与哈希写在服务端 `ops/versions.json` 的 `cardSearch` 与 `cardSearchSource`。取得方式见服务端 `ops/docs/card-search-resources.md`。`history/1103-201103-v4` 是未发布候选，须与对应的 706 脚本联合发布后才能启用。
