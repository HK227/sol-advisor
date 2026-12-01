# PEN-76 必須チェック運用

sol-advisor の main 向けPRでは、GitHub Actions の sol-advisor-verify と、
PEN-76 GitHub App の global-gate-pen76-candidate の成功が必要です。

1. PRを Ready for review にし、最新HEADのCIと手動の Code Review・Security Review を確認する。
2. PowerShell発行手順の dry-run で、対象PR・HEAD・baseと証跡を照合する。
3. 管理者の発行承認後、承認したHEADに対してチェックを1件だけ発行し、GitHubで結果と発行元を確認する。
4. GitHubがマージ可能と判定した後、別途マージ承認を得る。

HEADやbaseが変わった場合や、結果を確認できない場合は中止し、最新の証跡で再判定します。
必須化の検証では、有効化後の新しいHEADで、発行前にマージが止まることと、
同じHEADに正規のチェックを発行した後にブロックが解消されることを確認します。
