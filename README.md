*This project has been created as part of the 42 curriculum by hyamaoka.*

# 42-born2beroot

**Grade: 100/100** (mandatory part)

## Description

Born2beRoot is a system administration project: installing and configuring a minimal, hardened Linux server in a virtual machine, with no graphical interface. As required by the subject, this repository only contains `signature.txt`, the SHA-1 signature of the virtual disk; the virtual machine itself is not included.

## Project description

### Choice of operating system

I chose **Debian** (stable).

- **Advantages:** very stable and well documented, a large package repository with `apt`, a big community, and it is recommended for people new to system administration.
- **Disadvantages:** packages are older than in rolling or fast-moving distributions, and it is less common than RHEL-based systems in some enterprise environments.

### Main design choices

- **Partitioning:** encrypted partitions with LVM (LUKS + LVM), with a separate `/boot` and logical volumes for the system.
- **Security policies:**
  - SSH on port 4242 only, with root login disabled
  - UFW firewall with only port 4242 open
  - AppArmor enabled at startup
  - Strong password policy: expiry every 30 days, at least 2 days between changes, warning 7 days before expiry, at least 10 characters with an uppercase letter, a lowercase letter and a digit, no more than 3 identical consecutive characters, and no username in the password
  - `sudo` limited to 3 attempts with a custom error message, `requiretty`, restricted `secure_path`, and every command logged with its input and output in `/var/log/sudo/`
- **User management:** the hostname is the login followed by `42`; a user with my login belongs to the `user42` and `sudo` groups.
- **Services installed:** OpenSSH server, UFW, `sudo`, `libpam-pwquality`, and a `monitoring.sh` script run by `cron` every 10 minutes that broadcasts system information (architecture, CPUs, memory and disk usage, CPU load, last boot, LVM status, TCP connections, logged-in users, IP and MAC address, number of `sudo` commands) with `wall`.

### Comparisons

| | Debian | Rocky Linux |
|---|---|---|
| Base | Independent community project | Rebuild of Red Hat Enterprise Linux |
| Package manager | `apt` / `.deb` | `dnf` / `.rpm` |
| Strength | Stability, huge package base, beginner-friendly | Enterprise compatibility with RHEL, long support |
| Weakness | Older packages | More complex setup (SELinux, KDump) for beginners |

| | AppArmor | SELinux |
|---|---|---|
| Model | Path-based profiles per program | Label-based (every file and process has a security context) |
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Strength | Simple to read and write profiles | Very fine-grained, system-wide control |
| Weakness | Less granular than SELinux | Steep learning curve, harder to debug |

| | UFW | firewalld |
|---|---|---|
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Model | Simple rule list (`ufw allow 4242`) | Zones and services, runtime vs permanent configuration |
| Strength | Very easy to use | Flexible, changes without restarting the firewall |
| Weakness | Less flexible for complex setups | More concepts to learn |

| | VirtualBox | UTM |
|---|---|---|
| Platforms | Windows, Linux, macOS (Intel) | macOS (Intel and Apple Silicon) |
| Engine | Its own hypervisor | QEMU, or Apple's Hypervisor framework |
| Strength | Free, cross-platform, mature | Runs on Apple Silicon Macs |
| Weakness | No official support for Apple Silicon guests on x86 | macOS only, fewer features |

## Instructions

To check the signature against the virtual disk (VirtualBox, `.vdi`):

```sh
sha1sum ~/VirtualBox\ VMs/<vm_name>/<vm_name>.vdi   # Linux
shasum ~/VirtualBox\ VMs/<vm_name>/<vm_name>.vdi    # macOS
certUtil -hashfile <vm_name>.vdi sha1               # Windows
```

The output must match `signature.txt`. Starting the virtual machine changes the signature, so a copy or a snapshot of the disk is used for each evaluation.

## Resources

- [The Debian Administrator's Handbook](https://debian-handbook.info/)
- [Debian Wiki: LVM](https://wiki.debian.org/LVM), [AppArmor](https://wiki.debian.org/AppArmor)
- [UFW (Ubuntu Community Help Wiki)](https://help.ubuntu.com/community/UFW)
- [sudoers(5)](https://www.sudo.ws/docs/man/sudoers.man/)
- [pam_pwquality(8)](https://manpages.debian.org/stable/libpam-pwquality/pam_pwquality.8.en.html)
- [crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html)

---

<details>
<summary>Japanese Translation (Click to expand)</summary>

*このプロジェクトは、42 のカリキュラムの一環として hyamaoka が作成しました。*

# 42-born2beroot

**評価：100/100**（必須パート）

## 説明

Born2beRoot は、仮想マシンにグラフィカル環境のない最小構成の Linux サーバーを入れ、セキュリティを固めて設定するシステム管理の課題です。課題の指示どおり、このリポジトリには仮想ディスクの SHA-1 署名 `signature.txt` だけを入れており、仮想マシン自体は含みません。

## プロジェクトの説明

### OS の選択

**Debian**（安定版）を選びました。

- **長所：** 非常に安定していてドキュメントが豊富。`apt` で使えるパッケージが多く、コミュニティも大きい。システム管理の初心者に推奨されている。
- **短所：** パッケージのバージョンは、更新の速いディストリビューションより古い。企業によっては RHEL 系ほど使われていない。

### 主な設計

- **パーティション：** LVM で暗号化したパーティション（LUKS + LVM）。`/boot` を分け、システムは論理ボリュームに置く。
- **セキュリティポリシー：**
  - SSH はポート4242のみ、root でのログインは禁止
  - UFW ファイアウォールで、開けるのはポート4242だけ
  - 起動時に AppArmor を有効化
  - 強いパスワードポリシー：30日で期限切れ、変更間隔は最低2日、期限の7日前に警告、10文字以上で大文字・小文字・数字を含む、同じ文字の連続は3文字まで、ユーザー名を含めない
  - `sudo` は3回までの試行とカスタムのエラーメッセージ、`requiretty`、`secure_path` の制限、すべてのコマンドの入出力を `/var/log/sudo/` に記録
- **ユーザー管理：** ホスト名はログイン名の後ろに `42`。自分のログイン名のユーザーは `user42` と `sudo` のグループに所属。
- **導入したサービス：** OpenSSH サーバー、UFW、`sudo`、`libpam-pwquality`。`cron` で10分ごとに `monitoring.sh` を実行し、システム情報（アーキテクチャ、CPU 数、メモリとディスクの使用量、CPU 負荷、最終起動日時、LVM の状態、TCP 接続数、ログイン中のユーザー数、IP と MAC アドレス、`sudo` の実行回数）を `wall` で全員に表示。

### 比較

| | Debian | Rocky Linux |
|---|---|---|
| 系統 | 独立したコミュニティプロジェクト | Red Hat Enterprise Linux の再構築版 |
| パッケージ管理 | `apt` / `.deb` | `dnf` / `.rpm` |
| 長所 | 安定性、豊富なパッケージ、初心者向け | RHEL との互換性、長期サポート |
| 短所 | パッケージが古め | 初心者には設定が複雑（SELinux、KDump） |

| | AppArmor | SELinux |
|---|---|---|
| 方式 | プログラムごとのパスに基づくプロファイル | ラベル方式（すべてのファイルとプロセスにセキュリティコンテキスト） |
| 標準採用 | Debian、Ubuntu | Rocky、RHEL、Fedora |
| 長所 | プロファイルを読み書きしやすい | 非常に細かく、システム全体を制御できる |
| 短所 | SELinux ほど細かくない | 習得が難しく、問題の調査もしにくい |

| | UFW | firewalld |
|---|---|---|
| 標準採用 | Debian、Ubuntu | Rocky、RHEL、Fedora |
| 方式 | 単純なルールの一覧（`ufw allow 4242`） | ゾーンとサービス、実行時と永続の設定 |
| 長所 | とても使いやすい | 柔軟で、ファイアウォールを再起動せずに変更できる |
| 短所 | 複雑な構成には向かない | 覚える概念が多い |

| | VirtualBox | UTM |
|---|---|---|
| 対応環境 | Windows、Linux、macOS（Intel） | macOS（Intel と Apple Silicon） |
| エンジン | 独自のハイパーバイザー | QEMU または Apple の Hypervisor フレームワーク |
| 長所 | 無料、複数 OS 対応、実績がある | Apple Silicon の Mac で動く |
| 短所 | Apple Silicon での x86 ゲストは公式非対応 | macOS 専用、機能が少なめ |

## 使い方

仮想ディスク（VirtualBox の `.vdi`）と署名を照合するには：

```sh
sha1sum ~/VirtualBox\ VMs/<vm_name>/<vm_name>.vdi   # Linux
shasum ~/VirtualBox\ VMs/<vm_name>/<vm_name>.vdi    # macOS
certUtil -hashfile <vm_name>.vdi sha1               # Windows
```

出力が `signature.txt` と一致する必要があります。仮想マシンを起動すると署名が変わるので、評価ごとにディスクのコピーかスナップショットを使います。

## 参考資料

- [Debian 管理者ハンドブック](https://debian-handbook.info/)
- [Debian Wiki: LVM](https://wiki.debian.org/LVM)、[AppArmor](https://wiki.debian.org/AppArmor)
- [UFW（Ubuntu Community Help Wiki）](https://help.ubuntu.com/community/UFW)
- [sudoers(5)](https://www.sudo.ws/docs/man/sudoers.man/)
- [pam_pwquality(8)](https://manpages.debian.org/stable/libpam-pwquality/pam_pwquality.8.en.html)
- [crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html)

</details>
