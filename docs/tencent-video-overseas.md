# Tencent Video (腾讯视频) Overseas

Module: [`tencent_video_overseas.sgmodule`](../tencent_video_overseas.sgmodule)

Goal: watch region-locked v.qq.com titles from overseas. The region checks, the `video.qq.com` APIs and
the video CDN go through the China proxy; pages, images and the P2P setup hosts stay direct.

Changed 2026-12-17: the video CDN and APIs moved from DIRECT to China. On the web player the stream
reached 9.4 MB/s via China (`omexts.tc.qq.com`, `*.v.smtcdns.com`) but only 317 KB/s direct
(`ltscsy.qq.com`), so playback started slowly direct.

## Region checks (tested 2026-12-15 from Canada, China exit = Vnet)

| Host | Used by | Direct | Via China |
|---|---|---|---|
| `vv`, `vv6`, `bkvv`, `h5vv`, `h5vv6` `.video.qq.com` (`/getinfo`, `/getvinfo`) | app / H5 play API | `code 80.1` 您所在区域暂无此内容版权 | `code 0.2` (OK) |
| `vd6.l.qq.com/vinfo_proxy` | web player (v.qq.com) | player error `70013080` | plays |
| `vi.l.qq.com` | app (kept from `cn-proxy.conf`) | not verified from the Mac | |

Probe for a locked vid (`k4102b5k1da`, from cover `mzc002000s9f77y`):
`https://vv.video.qq.com/getinfo?vids=k4102b5k1da&platform=11001&otype=ojson&defn=shd`
returns `em`/`code` and the `ip` that the server saw. A free vid returns `0.0` either way.

These are small JSON requests on their own hosts, so whole-host rules work without MITM.

## Video CDN (via China since 2026-12-17)

The video segments come from `apd-*.v.smtcdns.com` and `lts*.qq.com` (for example `ltsyd.qq.com`); the
URL paths include `moviets.tc.qq.com`. The web player also uses `omex*.tc.qq.com`.
These play direct too, but were slow from Canada (317 KB/s), so they now go through China.

## P2P setup (DIRECT)

The web player tries WebRTC P2P: STUN to `webrtcice.video.qq.com:3478` and `webrtcpunch.video.qq.com`,
then UDP to mainland home IPs. The peers' IPs match no rule and go DIRECT, so the STUN hosts must go
DIRECT too: via China, STUN reports the proxy's address, every peer connection fails (about 15 retries in
10 s) and the player waits before falling back to the CDN. Keep these two hosts above any
`video.qq.com` -> China rule.

## Notes

- Two ways to use this: the module (one file holding both the China and DIRECT rules), or the rule-sets
  `cn-proxy.conf` (China) + `cn-direct.conf` (DIRECT). A rule-set can't mix policies: every line uses the
  RULE-SET line's policy. List `cn-direct.conf` above `cn-proxy.conf` (it holds the two P2P hosts, which
  `DOMAIN-SUFFIX,video.qq.com` in `cn-proxy.conf` would otherwise catch), and give it `no-resolve`:
  its `IP-CIDR` line otherwise makes every domain that reaches it wait for a DNS lookup.
- Module rules come before profile rules, so the module doesn't depend on rule-set order either. It also takes precedence over `cn-proxy.conf`'s `USER-AGENT,QQ*`
  for Tencent Video hosts.
- The Mac profile uses the rule-sets (`cn-direct.conf` with `no-resolve`, then `cn-proxy.conf` -> China);
  the web only needs `vd6.l.qq.com` for the region check, the Mac app needs `*vv*.video.qq.com`.
- Mac app (`QQLive.app`, `com.tencent.tenvideo` 2.195): region check is `vv.video.qq.com` (HTTPS) plus
  `http://h5vv.video.qq.com/getlogo`; both covered by `*vv*.video.qq.com`. Its video downloader connects to
  raw IPs and ignores the system proxy (seen with `nettop`), so the stream is direct regardless of rules; with
  the check via China it still got a Singapore server (43.159.77.29, 65 ms). `fairplay.l.qq.com` (DRM) was not
  needed for the title tested.
- `cn-proxy.conf` carries the same region-check hosts for profiles that use it. Rule-set files accept
  `URL-REGEX`, `USER-AGENT` and `DOMAIN-WILDCARD` (checked live with `rule match`); a policy name on a
  rule-set line (as in `USER-AGENT,QQ*,China`) is ignored and the RULE-SET's policy applies.
- WeTV (`com.tencent.qqlivei18n`) is the international app and doesn't need this.
