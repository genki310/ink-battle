# Ink-Battle

同じキャンバスに交互に絵を描いて、インクが尽きたら端末内のAIが「どちらのお題に近いか」を判定するお絵描き対戦ゲームです。

- CPU対戦 / 1台で交互に（2人）/ 2台対戦（同じWi‑FiでQRコードを交換して直接接続）
- 判定は端末内で動くMobileCLIP-S0（onnxruntime-web）。絵は外部に送信しません。
- 2台対戦はWebRTCで端末どうしを直接つなぎます。STUN/TURNなどの外部サーバーは使いません。

同梱ライブラリ: onnxruntime-web (MIT), jsQR (Apache-2.0), qrcode-generator (MIT)。モデル: Apple MobileCLIP-S0（LICENSE-mobileclip.txt）。
