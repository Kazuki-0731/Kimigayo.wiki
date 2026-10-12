# Kimigayo OS Wiki

> **ドキュメントの正本はリポジトリの `docs/` です。** この Wiki は案内だけを置いています
> （以前の内容は古くなっていたため、2026-10-13 に整理しました）。

Kimigayo OS は、Google の distroless と Alpine Linux の設計を組み合わせた、
パッケージマネージャーを持たないコンテナ向け OS です。成果物は rootfs だけを
詰めた Docker イメージ（[ishinokazuki/kimigayo-os](https://hub.docker.com/r/ishinokazuki/kimigayo-os)）で、
カーネルは含みません。

- はじめに: [README](https://github.com/Kazuki-0731/Kimigayo/blob/main/README.md)、[クイックスタート](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/user/QUICKSTART.md)
- 使い方: [Docker 使用ガイド](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/user/DOCKER_USAGE.md)、[examples](https://github.com/Kazuki-0731/Kimigayo/blob/main/examples)
- 仕様と設計: [SPECIFICATION.md](https://github.com/Kazuki-0731/Kimigayo/blob/main/SPECIFICATION.md)、[ARCHITECTURE.md](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/developer/ARCHITECTURE.md)
- ビルド: [ビルドガイド](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/developer/BUILD_GUIDE.md)
- セキュリティ: [SECURITY_POLICY.md](https://github.com/Kazuki-0731/Kimigayo/blob/main/docs/security/SECURITY_POLICY.md)
- リリースの記録: [CHANGELOG.md](https://github.com/Kazuki-0731/Kimigayo/blob/main/CHANGELOG.md)

## 当時の記録として残しているページ

- [[ARM64-Build-Fix]] — 2025-12 の arm64 ビルド修正の記録
- [x86_64 Build Fix](x86_64‐Build‐Fix) — カーネル 6.6 系を GCC 15 でビルドしたときの記録（6.18 で不要になった）
- [[Build-System]] — シェルと Makefile のエスケープ・変数展開の解説
